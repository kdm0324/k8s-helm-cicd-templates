# 04. GitHub Actions – Next.js 프론트엔드 CI/CD 워크플로우

## 1. 이 문서의 목적

이 문서는 **Next.js 기반 프론트엔드 서비스**를  
`k8s-helm-cicd-templates`에 포함된 공통 워크플로우를 이용해

- **빌드 → Docker 이미지 생성 → 레지스트리 푸시 → Helm 배포**

까지 자동화하는 예시를 설명합니다.

Java 백엔드와 마찬가지로:

- **배포 구조 / Helm / GitHub Actions 패턴은 동일**하고
- 단지 **Dockerfile과 런타임 포트, 헬스체크 경로**만 Next.js에 맞게 다르게 설정합니다.

---

## 2. 전체 구조

Next.js 서비스 레포(또는 예시 디렉토리)는 대략 다음 구조를 가집니다.

```bash
.
├── Dockerfile
├── package.json
├── next.config.mjs (또는 next.config.js/ts)
├── src/...
├── values.yaml            # 공통 기본 설정
├── values-dev.yaml.yaml        # dev 환경 override
├── values-stage.yaml      # stage 환경 override
└── values-prod.yaml       # prod 환경 override

.github/
└── workflows/
    └── nextjs-app-ci-cd.yml  # 이 문서에서 설명하는 Next.js CI/CD 파이프라인
````

`k8s-helm-cicd-templates` 레포(또는 공통 인프라 레포)에는 다음이 포함되어 있습니다.

```bash
.github/workflows/
  reusable-build-and-push-image.yml   # 공통: Docker 빌드 & 레지스트리 푸시
  reusable-deploy-to-k8s-helm.yml     # 공통: Helm 배포

infra-charts/
  base-app/                           # 공통 Helm Chart
```

> Next.js 쪽은 **언어 특화 Job(예: SonarQube, Maven 빌드 등)이 필요 없기 때문에**
> Java 예시보다 더 단순한 구조를 사용합니다.

---

## 3. Next.js CI/CD 워크플로우 개요 (`nextjs-app-ci-cd.yml`)

### 3.1 트리거

```yaml
on:
  push:
    branches: [ prod, stage, dev ]
  workflow_dispatch:
```

* `dev / stage / prod` 브랜치에 푸시될 때 자동 실행
* `workflow_dispatch`로 수동 실행 가능

### 3.2 주요 Job

1. **prepare**

    * 레포 이름을 기반으로 `app-name`(Helm Release 이름)을 생성
    * 예: `github.repository = my-org/web-portal` → `app-web-portal`

2. **build-and-push**

    * 재사용 워크플로우 `reusable-build-and-push-image.yml` 호출
    * Next.js 앱을 빌드하는 Dockerfile을 기준으로 Docker 이미지 빌드 & 레지스트리 푸시

3. **deploy**

    * 재사용 워크플로우 `reusable-deploy-to-k8s-helm.yml` 호출
    * `infra-charts/base-app` Chart를 사용해 Helm 배포

---

## 4. 예시 전체 YAML

아래는 Next.js 프론트엔드 서비스에서 사용할 수 있는 **예시 전체 워크플로우**입니다.

```yaml
name: CI/CD (Next.js app + Helm)

on:
  push:
    branches: [ prod, stage, dev ]
  workflow_dispatch:

permissions:
  contents: read

jobs:
  prepare:
    runs-on: ubuntu-latest
    outputs:
      app-name: app-${{ steps.repo-name.outputs.name }}
    steps:
      - id: repo-name
        run: echo "name=$(echo '${{ github.repository }}' | awk -F/ '{print $2}')" >> "$GITHUB_OUTPUT"

  build-and-push:
    needs: prepare
    uses: ./.github/workflows/reusable-build-and-push-image.yml
    with:
      app-name: ${{ needs.prepare.outputs.app-name }}
      context: '.'
      dockerfile-path: './Dockerfile'
      environment: ${{ github.ref == 'refs/heads/dev' && 'dev'
                    || github.ref == 'refs/heads/stage' && 'stage'
                    || github.ref == 'refs/heads/prod' && 'prod'
                    || 'default' }}
    secrets:
      CONTAINER_REGISTRY: ${{ secrets.CONTAINER_REGISTRY }}
      CONTAINER_REGISTRY_USERNAME: ${{ secrets.CONTAINER_REGISTRY_USERNAME }}
      CONTAINER_REGISTRY_PASSWORD: ${{ secrets.CONTAINER_REGISTRY_PASSWORD }}

  deploy:
    needs: [ prepare, build-and-push ]
    uses: ./.github/workflows/reusable-deploy-to-k8s-helm.yml
    with:
      app-name: ${{ needs.prepare.outputs.app-name }}
      namespace: ${{ github.ref == 'refs/heads/dev' && 'app-dev'
                  || github.ref == 'refs/heads/stage' && 'app-stage'
                  || github.ref == 'refs/heads/prod' && 'app-prod' }}
      image-tag: ${{ needs.build-and-push.outputs.image-tag }}
      values-path: './values.yaml'
      environment: ${{ github.ref == 'refs/heads/dev' && 'dev'
                    || github.ref == 'refs/heads/stage' && 'stage'
                    || github.ref == 'refs/heads/prod' && 'prod'
                    || 'default' }}
    secrets:
      KUBE_CONFIG: ${{ secrets.KUBE_CONFIG }}
      CONTAINER_REGISTRY: ${{ secrets.CONTAINER_REGISTRY }}
```

---

## 5. 브랜치 ↔ 환경 ↔ Namespace 매핑

Java 예시와 동일하게, 브랜치에 따라 환경과 네임스페이스를 자동 결정합니다.

```yaml
environment: ${{ github.ref == 'refs/heads/dev' && 'dev'
              || github.ref == 'refs/heads/stage' && 'stage'
              || github.ref == 'refs/heads/prod' && 'prod'
              || 'default' }}

namespace: ${{ github.ref == 'refs/heads/dev' && 'app-dev'
            || github.ref == 'refs/heads/stage' && 'app-stage'
            || github.ref == 'refs/heads/prod' && 'app-prod' }}
```

* `dev` 브랜치 → dev 환경 / app-dev 네임스페이스
* `stage` 브랜치 → stage 환경 / app-stage 네임스페이스
* `prod` 브랜치 → prod 환경 / app-prod 네임스페이스

`reusable-deploy-to-k8s-helm.yml` 안에서는:

* `infra-charts/base-app/values.yaml` (공통)
* 서비스 레포 `values.yaml`
* 서비스 레포 `values-{environment}.yaml` (dev/stage/prod)

을 순서대로 merge해서 최종 Helm values로 사용합니다.

---

## 6. Next.js Dockerfile 예시

`examples/nextjs-frontend/Dockerfile`은 대략 다음과 같은 패턴을 사용할 수 있습니다.

```dockerfile
# 1) 빌드 스테이지
FROM node:20-alpine AS builder

WORKDIR /app

ENV NODE_ENV=development

COPY package.json package-lock.json* pnpm-lock.yaml* yarn.lock* ./ 2>/dev/null || true
RUN npm ci

COPY . .
RUN npm run build

# 2) 런타임 스테이지
FROM node:20-alpine AS runner

WORKDIR /app

ENV NODE_ENV=production
ENV PORT=3000

# Next.js standalone output을 사용하는 경우 (권장)
# https://nextjs.org/docs/app/building-your-application/deploying/standalone
COPY --from=builder /app/.next/standalone ./ 
COPY --from=builder /app/.next/static ./.next/static
COPY --from=builder /app/public ./public

EXPOSE 3000

CMD ["node", "server.js"]
```

> 위 Dockerfile은 **Next.js 13/14 App Router + standalone 빌드**를 기준으로 한 예시입니다.
> 실제 프로젝트에서 사용하는 빌드 방식에 맞게 적절히 수정해 사용하면 됩니다.

---

## 7. Helm values – Next.js에 맞게 설정하기

Next.js 앱의 경우 기본적으로 3000 포트에서 서비스하는 경우가 많습니다.
`values.yaml`에서 `service.targetPort`를 3000으로 설정합니다.

```yaml
# values.yaml (Next.js 서비스 예시)

service:
  type: ClusterIP
  port: 80        # 클러스터 내부/Ingress에서 접근할 포트
  targetPort: 3000

env: "dev"       # dev/stage/prod 등 환경 값

resources:
  requests:
    cpu: "100m"
    memory: "256Mi"
  limits:
    cpu: "300m"
    memory: "512Mi"

livenessProbe:
  path: /
  port: http
  initialDelaySeconds: 20
  periodSeconds: 10

readinessProbe:
  path: /
  port: http
  initialDelaySeconds: 10
  periodSeconds: 5
```

환경별 values 파일은 Java와 동일한 패턴으로 사용합니다.

```yaml
# values-dev.yaml.yaml
env: "dev"

# values-prod.yaml
env: "prod"
replicaCount: 2
autoscaling:
  enabled: true
  minReplicas: 2
  maxReplicas: 10
  targetCPUUtilizationPercentage: 70
```

---

## 8. 재사용 워크플로우와의 연계

Next.js 파이프라인은 Java 파이프라인과 동일하게
**재사용 빌드/배포 워크플로우**를 호출합니다.

* `reusable-build-and-push-image.yml`

    * Dockerfile 기반으로 이미지 빌드 & 푸시
    * 언어/프레임워크에 상관 없음
* `reusable-deploy-to-k8s-helm.yml`

    * Helm Chart(`infra-charts/base-app`)를 사용해 배포

Next.js 특유의 추가 준비 작업(예: `node_modules` 캐시, `pnpm` 설정 등)은
원한다면 `build-and-push` 앞단에 별도 Job을 추가해 확장할 수 있습니다.

---

## 9. 커스터마이징 포인트

### 9.1 Node.js 버전 변경

* Dockerfile 내 `FROM node:XX-alpine` 버전 변경
* 패키지 매니저(NPM, Yarn, pnpm)에 맞게 설치 커맨드 변경

### 9.2 헬스체크 경로 변경

* `/` 대신 `/healthz` 처럼 별도 헬스 페이지를 만드는 경우:

    * `values.yaml`에서 `livenessProbe.path`, `readinessProbe.path` 수정
    * Next.js에서 해당 경로에 간단한 응답 페이지 구현

### 9.3 SSG/SSR/ISR에 따른 설정

* 대부분의 경우 Kubernetes 관점에서 차이는 없고,

    * Docker image 안에서 `next start` 또는 `node server.js`로 실행된다는 점만 같으면 됨
* 이미지 빌드 과정에서 환경별 빌드(예: `NEXT_PUBLIC_API_URL` 등)를 주입하고 싶다면:

    * `reusable-build-and-push-image.yml` 의 `build-args` 에 원하는 값 추가
    * Dockerfile에서 `ARG`/`ENV`로 연결

예:

```yaml
with:
  ...
  environment: ${{ github.ref == 'refs/heads/dev' && 'dev' || ... }}
```

```dockerfile
ARG BUILD_ENV=dev
ENV NEXT_PUBLIC_ENV=$BUILD_ENV
```

---

## 10. 요약

* Next.js 프론트엔드는 **Java 백엔드와 동일한 CI/CD 패턴**을 따릅니다.

    * 차이는 **Dockerfile과 실행 포트/헬스체크 경로 정도**뿐입니다.
* 서비스 레포 입장에서는:

    * Next.js 전용 Dockerfile
    * `values.yaml` / `values-dev.yaml` / `values-stage.yaml` / `values-prod.yaml`
    * `.github/workflows/nextjs-app-ci-cd.yml`
      정도만 준비하면,
* 브랜치(`dev/stage/prod`)에 따라 **자동으로 dev/stage/prod 환경에 배포**할 수 있습니다.

> 이 문서를 기본 템플릿으로 삼고,
> 캐시 전략, 정적 파일 용량, CDN 연계, SEO 등의 요구사항에 맞춰
> Dockerfile과 values 설정을 점진적으로 다듬어 가면 됩니다.
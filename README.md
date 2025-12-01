# k8s-helm-cicd-templates

애플리케이션 여러 개를 **동일한 패턴으로 Kubernetes + Helm + GitHub Actions**로 배포하기 위한 템플릿 레포입니다.

이 레포는 다음 세 가지를 제공합니다.

1. 공통 Helm Chart: `infra-charts/base-app`
2. 재사용 가능한 GitHub Actions Workflow
3. Java / Next.js 예제 애플리케이션 구조

---

## 1. 레포 구조

```bash
.
├── infra-charts/
│   └── base-app/                 # 공통 Helm Chart
├── .github/
│   └── workflows/
│       ├── reusable-build-and-push-image.yml   # Docker 이미지 빌드 & 푸시
│       ├── reusable-deploy-to-k8s-helm.yml     # Helm 배포
│       ├── java-app-ci-cd.yml                  # (옵션) Java 앱 CI/CD 예시
│       └── nextjs-app-ci-cd.yml                # (옵션) Next.js 앱 CI/CD 예시
├── docs/
│   ├── 01-overview.md
│   ├── 02-helm-base-app.md
│   ├── 03-workflows-java.md
│   ├── 04-workflows-nextjs.md
│   └── 05-how-to-adopt.md
└── examples/
    ├── java-service/              # Java + Spring Boot 서비스 예시
    └── nextjs-frontend/           # Next.js 서비스 예시
````

자세한 설명은 `docs/` 하위 문서를 참고하세요.

---

## 2. 공통 Helm Chart

* 경로: `infra-charts/base-app`
* 기능:

    * Deployment / Service / HPA 기본 템플릿
    * `values.yaml` + `values-{env}.yaml` 조합으로 서비스별/환경별 설정
    * Liveness/Readiness probe 기본값
    * 리소스 requests/limits, autoscaling, extra env/volume 등 확장 가능

상세한 스펙은 `docs/02-helm-base-app.md`를 참고하세요.

---

## 3. 재사용 GitHub Actions 워크플로우

### 3.1 이미지 빌드 & 푸시

* 파일: `.github/workflows/reusable-build-and-push-image.yml`
* 역할: Docker 이미지 빌드 후 컨테이너 레지스트리에 푸시

사용 예시 (애플리케이션 레포에서):

```yaml
jobs:
  build-and-push:
    uses: your-org/k8s-helm-cicd-templates/.github/workflows/reusable-build-and-push-image.yml@v1
    with:
      app-name: ${{ needs.prepare.outputs.app-name }}
      context: '.'
      dockerfile-path: './Dockerfile'
      environment: dev
    secrets:
      CONTAINER_REGISTRY: ${{ secrets.CONTAINER_REGISTRY }}
      CONTAINER_REGISTRY_USERNAME: ${{ secrets.CONTAINER_REGISTRY_USERNAME }}
      CONTAINER_REGISTRY_PASSWORD: ${{ secrets.CONTAINER_REGISTRY_PASSWORD }}
```

### 3.2 Helm 배포

* 파일: `.github/workflows/reusable-deploy-to-k8s-helm.yml`
* 역할: `infra-charts/base-app`과 앱 레포의 values 파일을 조합해 Kubernetes에 배포

사용 예시:

```yaml
jobs:
  deploy:
    needs: build-and-push
    uses: your-org/k8s-helm-cicd-templates/.github/workflows/reusable-deploy-to-k8s-helm.yml@v1
    with:
      app-name: ${{ needs.prepare.outputs.app-name }}
      namespace: app-dev
      image-tag: ${{ needs.build-and-push.outputs.image-tag }}
      values-path: './values.yaml'
      environment: dev
    secrets:
      KUBE_CONFIG: ${{ secrets.KUBE_CONFIG }}
      CONTAINER_REGISTRY: ${{ secrets.CONTAINER_REGISTRY }}
```

Java / Next.js 환경별 예시는 `docs/03-workflows-java.md`, `docs/04-workflows-nextjs.md`를 참고하세요.

---

## 4. 예제 레포 활용 방법

이 레포에는 실제로 템플릿을 적용한 예시 프로젝트가 포함되어 있습니다.

### 4.1 Java + Spring Boot 예시 (`examples/java-service`)

구조:

```bash
examples/java-service/
  Dockerfile
  pom.xml
  src/main/java/.../DemoApplication.java
  src/main/resources/application.yml
  values.yaml
  values-dev.yaml
  values-stage.yaml
  values-prod.yaml
  .github/workflows/ci-cd-example.yml
```

사용 방법:

1. 새 GitHub 레포를 하나 만든다.
2. `examples/java-service` 디렉토리 내용을 통째로 복사한다.
3. `values*.yaml` 내용을 실제 서비스 리소스/포트/HPA 정책에 맞게 수정한다.
4. `.github/workflows/ci-cd-example.yml`을 `.github/workflows/ci-cd.yml`로 복사한다.
5. 워크플로우 안의 `your-org/k8s-helm-cicd-templates@v1` 부분을
   실제 이 템플릿 레포 경로 + 태그로 변경한다.
6. 레포 Secrets에 다음 값을 설정한다.

    * `CONTAINER_REGISTRY`
    * `CONTAINER_REGISTRY_USERNAME`
    * `CONTAINER_REGISTRY_PASSWORD`
    * `KUBE_CONFIG` (kubectl config 내용)
    * (선택) `SONAR_TOKEN`, `SONAR_HOST_URL` (SonarQube 사용 시)

이후 `dev`, `stage`, `prod` 브랜치에 푸시하면
브랜치 이름에 따라 각 환경으로 자동 빌드/배포됩니다.

---

### 4.2 Next.js 프론트엔드 예시 (`examples/nextjs-frontend`)

구조:

```bash
examples/nextjs-frontend/
  Dockerfile
  package.json
  tsconfig.json
  next.config.mjs
  app/page.tsx
  values.yaml
  values-dev.yaml
  values-stage.yaml
  values-prod.yaml
  .github/workflows/ci-cd-example.yml
```

사용 방법:

1. 새 GitHub 레포를 하나 만든다.
2. `examples/nextjs-frontend` 디렉토리 내용을 통째로 복사한다.
3. Next.js 코드(`app/page.tsx` 등)를 실제 UI에 맞게 수정한다.
4. `values*.yaml`에서 `targetPort`, 리소스, autoscaling 정책을 조정한다.
5. `.github/workflows/ci-cd-example.yml`을 `.github/workflows/ci-cd.yml`로 복사한다.
6. Java 예시와 동일하게 `your-org/k8s-helm-cicd-templates@v1`와 Secrets를 수정한다.

---

## 5. 적용 순서 요약

1. 이 레포를 **Fork** 또는 그대로 사용 (`your-org/k8s-helm-cicd-templates`)

2. 태그 생성 (예: `v1`):

   ```bash
   git tag v1
   git push origin v1
   ```

3. 새 애플리케이션 레포에서:

    * Dockerfile, `values*.yaml` 준비
    * `.github/workflows/ci-cd.yml`에서
      `uses: your-org/k8s-helm-cicd-templates/...@v1` 로 공통 워크플로우 호출

4. 클러스터용 `KUBE_CONFIG`와 레지스트리 관련 Secrets를 등록

5. `dev` / `stage` / `prod` 브랜치로 푸시하여 빌드/배포 확인

---

## 6. 라이선스

> This project is licensed under the MIT License – see the [LICENSE](./LICENSE) file for details.

이 템플릿은 **회사/개인 프로젝트 어디서나 자유롭게 재사용**할 수 있도록 설계되었습니다.
필요한 부분만 가져가서 커스터마이징해도 됩니다.
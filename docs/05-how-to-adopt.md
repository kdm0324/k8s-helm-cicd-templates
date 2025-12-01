# 05. How to Adopt – 실제 프로젝트에 적용하는 방법

## 1. 이 문서의 목적

이 문서는 `k8s-helm-cicd-templates` 레포를 **실제 팀/프로젝트에서 어떻게 도입할지**를 단계별로 정리한 가이드입니다.

상황 가정:

- 이미 Kubernetes 클러스터는 있다.
- 컨테이너 레지스트리도 있다. (예: `registry.example.com`)
- 서비스 레포(백엔드, 프론트엔드 등)는 각자 따로 존재한다.
- 지금까지는 서비스별로 CI/CD가 제각각이거나, 수동 배포 비중이 크다.

이 템플릿의 목표는:

> “**새 서비스가 생겨도, 1~2시간 안에 CI/CD까지 기본 틀을 세울 수 있게** 만드는 것”

입니다.

---

## 2. 도입 방식 두 가지

먼저, 이 템플릿을 **어디에 둘지**를 결정해야 합니다.

### 2.1 방식 A – “템플릿 레포”로 따로 둔 뒤 `uses:`로 불러 쓰기

구성:

- `k8s-helm-cicd-templates` 레포를 **별도 인프라/공통 레포**로 운영
- 각 서비스 레포의 워크플로우에서:

```yaml
uses: your-org/k8s-helm-cicd-templates/.github/workflows/reusable-build-and-push-image.yml@v1
````

처럼 참조

**장점**

* 공통 CI/CD 로직/Chart를 한 곳에서 버전 관리
* 여러 서비스가 같은 버전의 템플릿을 쓰도록 강제 가능
* 템플릿 개선 시, 각 서비스는 `@v1` → `@v2` 등 버전만 올려서 반영

**단점**

* GitHub Actions 재사용 워크플로우 + 버전 태그 관리에 익숙해야 함
* 조직/레포 구조를 한 번 설계해 두는 게 필요

### 2.2 방식 B – 서비스 레포에 템플릿을 “복사해서” 가져다 쓰기

구성:

* 이 레포 내용을 참고해서

    * `infra-charts/base-app/`
    * `.github/workflows/reusable-*.yml`
    * 예시 CI/CD 워크플로우
* 를 각 서비스 레포(또는 하나의 인프라 레포)에 그대로 옮겨 심는 방식

**장점**

* GitHub Actions `uses: ...@v1` 같은 구조를 이해하지 않아도 됨
* 작은 조직/개인 프로젝트에서 단일 레포 안에 모든 걸 넣고 시작하기 좋음

**단점**

* 복사한 곳마다 템플릿을 따로 관리해야 함 (버전/패치 분산)

---

## 3. Step-by-Step 도입 가이드 (권장 플로우)

여기서는 **방식 A – 템플릿 레포 별도 운영**을 기준으로 설명합니다.
(방식 B는 “복사해서 같은 구조를 유지”한다는 점만 다르고, 나머지 단계는 거의 같습니다.)

---

### STEP 1. 템플릿 레포 클론 & 커스터마이징

1. 이 레포를 조직 계정으로 포크하거나 새 레포로 구성합니다.
   예: `your-org/k8s-helm-cicd-templates`

2. 최소한 다음 파일들은 그대로 유지합니다.

    * `infra-charts/base-app/**`
    * `.github/workflows/reusable-build-and-push-image.yml`
    * `.github/workflows/reusable-deploy-to-k8s-helm.yml`
    * `docs/*.md` (문서)

3. 조직 공통 정책에 맞게 약간의 커스터마이징:

    * `infra-charts/base-app/values.yaml`

        * 기본 리소스 (requests/limits)
        * 기본 HPA 정책
        * 기본 liveness/readiness probe 경로
        * 공통 라벨 규칙 (예: `app.kubernetes.io/managed-by: github-actions` 등)
    * 재사용 워크플로우 파일

        * 컨테이너 레지스트리 도메인 변수명
        * 캐시 전략, 빌드 아규먼트 등

> 이 때, 회사/프로젝트 고유한 이름(클러스터 이름, 내부 도메인, 시크릿 키 등)은
> **절대 템플릿 레포에 하드코딩하지 말고**,
> 모두 입력 값(`with:`) 또는 Secrets로만 주입되도록 정리하는 게 포인트입니다.

---

### STEP 2. 인프라(클러스터/레지스트리) 정보 정리

다음 정보들을 한 곳에 정리해 두면 좋습니다. (따로 `infra.md` 같은 문서 추천)

1. **컨테이너 레지스트리**

    * 주소: `CONTAINER_REGISTRY = registry.example.com`
    * 접근용 계정/토큰: `CONTAINER_REGISTRY_USERNAME`, `CONTAINER_REGISTRY_PASSWORD`

2. **Kubernetes 클러스터**

    * kubeconfig 내용
    * 기본 네임스페이스 전략

        * 예: `app-dev`, `app-stage`, `app-prod`
    * Ingress Controller 사용 여부, 도메인 규칙 등 (선택사항)

3. **GitHub Secrets로 등록**

    * 템플릿 레포에서 직접 쓰는 Secret이 있다면, 해당 레포에도 등록
    * 각 서비스 레포에도 동일한 이름으로 Secrets 등록

        * 예:

            * `CONTAINER_REGISTRY`
            * `CONTAINER_REGISTRY_USERNAME`
            * `CONTAINER_REGISTRY_PASSWORD`
            * `KUBE_CONFIG`

---

### STEP 3. Java 서비스 한 개에 먼저 적용해 보기

처음에는 **Java 서비스 하나**를 대상으로 시범 적용하는 것을 추천합니다.

#### 3.1 Java 서비스 레포에 준비할 파일

예를 들어 `your-org/user-service` 라는 레포가 있다고 하면:

```bash
user-service/
├── Dockerfile
├── pom.xml
├── src/...
├── values.yaml
├── values-dev.yaml.yaml
├── values-stage.yaml
└── values-prod.yaml

.github/
└── workflows/
    └── java-app-ci-cd.yml
```

* `Dockerfile`
  → 기존에 있던 Dockerfile을 사용하거나, 예시를 참고해서 정리
* `values*.yaml`
  → 포트/리소스/env 설정 등, `infra-charts/base-app`에 맞는 형태로 작성
* `java-app-ci-cd.yml`
  → `docs/03-workflows-java.md`의 예시를 복사해서, 조직에 맞게 수정

#### 3.2 Java 워크플로우에서 템플릿 레포 참조

`java-app-ci-cd.yml` 안에서:

```yaml
  build-and-push:
    needs: prepare
    uses: your-org/k8s-helm-cicd-templates/.github/workflows/reusable-build-and-push-image.yml@v1
    ...
  deploy:
    needs: [ prepare, build-and-push ]
    uses: your-org/k8s-helm-cicd-templates/.github/workflows/reusable-deploy-to-k8s-helm.yml@v1
```

* `your-org/k8s-helm-cicd-templates` → 실제 템플릿 레포 경로로 변경
* `@v1` → 템플릿 레포에서 `v1` 태그를 한 번 찍어두고, 그 버전을 바라보게 하면 좋습니다.

> **처음에는 “dev 브랜치만 배포”**로 잡고 시도해 보는 것을 추천합니다.
> 배포 경로/네임스페이스/도메인 등이 안정화된 뒤, stage/prod 브랜치 매핑을 확장하세요.

---

### STEP 4. Next.js 서비스에도 확장

Java 서비스가 정상적으로:

* dev → app-dev 네임스페이스로 배포되고
* Helm Release/HPA/Service 등이 잘 뜨는 것이 확인되면,

이제 Next.js 서비스에도 동일한 패턴을 복사합니다.

1. Next.js 레포에 파일 배치:

```bash
web-portal/
├── Dockerfile
├── package.json
├── next.config.*
├── values.yaml
├── values-dev.yaml.yaml
├── values-stage.yaml
└── values-prod.yaml

.github/
└── workflows/
    └── nextjs-app-ci-cd.yml
```

2. `nextjs-app-ci-cd.yml` 내용은 `docs/04-workflows-nextjs.md` 예시를 기반으로 구성
3. `service.targetPort: 3000`, probe 경로 `/` 등 Next.js에 맞게 조정

같은 템플릿을 쓰기 때문에:

* Java/Next.js를 **동일한 방식**으로 클러스터에 배포하게 되고,
* 운영 관점에서 “어떤 서비스든 보는 법이 같다”는 장점이 생깁니다.

---

### STEP 5. 기존 배포 방식에서 점진적 전환

이미 다른 방식(예: 직접 `kubectl apply`, 다른 Helm Chart, Jenkins 파이프라인 등)으로 운영되던 서비스가 있을 수 있습니다. 이 경우에는 **한 번에 갈아엎지 말고**, 다음 순서로 점진적으로 전환하는 것을 추천합니다.

1. **새 템플릿 기반으로만 dev 환경을 추가**

    * prod/stage는 기존 방식 유지
    * dev에만 새 CI/CD + Helm Chart 적용
2. dev에서 충분히 테스트

    * 롤백/재배포, HPA 동작, 리소스 사용량, 헬스체크 등
3. stage 환경 전환

    * Helm Release 이름 + 네임스페이스 기준으로 명확히 구분
    * 기존 리소스와 충돌하지 않게 네임스페이스 설계 확인
4. prod 환경 전환

    * 전환 시점에 “기존 배포 방식으로 만든 리소스”를 정리
    * 필요한 경우 **한 번만 블루/그린처럼 두 개를 띄워두고 라우팅 스위치**

---

## 6. 팀/조직에서 같이 쓰려면 고려할 것들

### 6.1 네이밍 컨벤션 정하기

* Helm Release 이름 규칙:

    * 예: `app-{repo-name}`, `svc-{service-name}` 등
* Namespace 규칙:

    * 예: `{project}-{env}` → `sampleapp-dev`, `sampleapp-prod`
    * 또는 `env-{project}` → `dev-sampleapp`, `prod-sampleapp`
* 라벨 공통 규칙:

    * `app.kubernetes.io/name`, `app.kubernetes.io/component` 등

이걸 미리 정해두면, 템플릿 레포의 `values.yaml` / `_helpers.tpl` 수준에서 한 번만 설정하고
모든 서비스가 똑같이 따라오게 할 수 있습니다.

### 6.2 공통 리소스 정책

* 최소/최대 리소스 requests/limits
* HPA 정책 (기본 CPU 기반인지, 추가로 메모리/커스텀 메트릭을 쓸지)
* 기본 retry/backoff, readiness 기준 등

이 역시 `infra-charts/base-app/values.yaml`에 “기본값”으로 잡아두고,
서비스에서 정말 특이한 경우만 override 하도록 설계하는 게 좋습니다.

### 6.3 GitHub 권한 & Secret 관리

* 템플릿 레포의 재사용 워크플로우를 호출할 수 있게,
  각 서비스 레포에 적절한 권한이 필요합니다.
* Secret 이름을 **전사 공통 규칙**으로 맞춰두면,

    * 새 서비스 추가할 때 “Secret 이름 뭐였지…?” 고민이 줄어듭니다.
    * 예:

        * `CONTAINER_REGISTRY`
        * `CONTAINER_REGISTRY_USERNAME`
        * `CONTAINER_REGISTRY_PASSWORD`
        * `KUBE_CONFIG`

---

## 7. 작은 프로젝트/개인 프로젝트에서 쓰는 법 (요약 버전)

혼자 사용하는, 또는 소규모 개인 프로젝트라면 더 간단하게 가도 됩니다.

1. 이 레포를 그대로 내 프로젝트에 통째로 넣고,

    * `infra-charts/base-app` 유지
    * `.github/workflows/reusable-*.yml` 유지
2. 애플리케이션 코드를 `examples/java-service` / `examples/nextjs-frontend` 자리에 올리고
3. 서비스 CI/CD 워크플로우에서 `uses: ./.github/workflows/...` 로만 참조하게 구성

> 나중에 규모가 커지면, 그 때 템플릿 레포를 분리해도 늦지 않습니다.
> 처음부터 너무 복잡하게 시작하기보다는,
> “**기본 패턴을 먼저 내 손에 익힌다**”는 느낌으로 가볍게 쓰셔도 됩니다.

---

## 8. 마이그레이션/도입 체크리스트

마지막으로, 실제 도입 전에 다음 질문들을 체크해보세요.

* [ ] 우리 조직/프로젝트에서 사용할 **컨테이너 레지스트리**는 무엇이며,
  해당 정보를 GitHub Secrets로 정리해 두었는가?
* [ ] Kubernetes 클러스터에 대한 **kubeconfig**를 안전하게 관리하고 있는가?
* [ ] dev/stage/prod **네임스페이스 이름**을 어떻게 정할지 합의했는가?
* [ ] `infra-charts/base-app`의 기본 리소스/HPA 프로파일이 우리 서비스에 무리 없는가?
* [ ] 최초 도입 대상 서비스(파일럿)를 하나 선정했는가?
* [ ] 롤백 전략(Helm history/rollback, 이전 이미지 태그 재배포)을 확인했는가?

이 체크리스트에 모두 “예”라고 답할 수 있다면,
이미 절반 이상은 준비가 끝난 상태입니다.

---

## 9. 마무리

이 템플릿의 핵심은 **“공통 패턴을 만들고, 서비스별로 반복해서 재사용한다”**는 점입니다.

* YAML을 새로 쓰는 게 아니라,
* 이미 검증된 Helm Chart와 GitHub Actions를 불러다가,
* 서비스별로 `values`와 몇 가지 입력 값만 바꾸는 구조로 가져가면

새로운 서비스가 생겨도,
배포 구조를 다시 디자인할 필요 없이 **복사 + 값만 수정**으로 빠르게 onboard 할 수 있습니다.

> 템플릿은 “정답”이 아니라 “출발점”입니다.
> 이 레포를 기준으로, 팀의 환경과 문화에 맞게 조금씩 다듬어 나가면
> "**우리만의 표준 CI/CD 템플릿**"을 갖게 되는 것이 최종 목표입니다.
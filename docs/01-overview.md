# 01. Overview – Kubernetes + Helm CI/CD Templates

## 1. 이 문서의 목적

이 문서는 `k8s-helm-cicd-templates` 레포의 **전체 구조와 동작 방식**을 한 번에 이해하기 위한 개요 문서입니다.

이 템플릿은 다음과 같은 상황을 가정하고 설계되었습니다.

- 마이크로서비스가 여러 개 있고 (Java 백엔드, Next.js 프론트 등)
- **동일한 Kubernetes 클러스터**에 배포되며
- **공통 Helm Chart**를 사용해 배포 방식을 표준화하고
- **GitHub Actions**로 빌드/배포를 자동화하고 싶을 때

핵심 목표는:

1. **서비스마다 다른 CI/CD YAML을 새로 짜지 않도록** 공통 패턴을 제공하고  
2. **Helm Chart를 하나만 관리하면서**, 서비스별로는 values 파일만 바꾸도록 하고  
3. 클러스터/레지스트리/네임스페이스는 **각자 환경에 맞게 최소 수정**으로 사용할 수 있게 만드는 것.

---

## 2. 전체 아키텍처 한눈에 보기

### 2.1 구성 요소

이 템플릿은 크게 네 가지 레이어로 구성됩니다.

1. **Helm Chart 레벨**
   - `infra-charts/base-app/`
   - 모든 애플리케이션이 공통으로 사용하는 Deployment / Service / HPA 템플릿
   - 서비스별 차이는 `values.yaml`, `values-*.yaml`로 주입

2. **애플리케이션 레벨 (예시)**
   - `examples/java-service/`
   - `examples/nextjs-frontend/`
   - 각각의 Dockerfile, values 파일 구조를 보여주는 샘플

3. **재사용 워크플로우 레벨**
   - `.github/workflows/reusable-build-and-push-image.yml`
   - `.github/workflows/reusable-deploy-to-k8s-helm.yml`
   - 어떤 서비스든 “이미지 빌드 → 레지스트리 푸시 → Helm 배포”를 동일한 패턴으로 수행

4. **서비스별 파이프라인 예시 레벨**
   - `.github/workflows/java-app-ci-cd.yml`
   - `.github/workflows/nextjs-app-ci-cd.yml`
   - 실제 서비스 레포에서 복사/참고해서 사용할 수 있는 end-to-end CI/CD 예시

### 2.2 흐름 그림

개념적으로는 다음과 같은 흐름입니다.

```text
[개발자 코드 푸시]
       │
       ▼
[GitHub Actions - 서비스별 파이프라인]
       │
       ├─ (옵션) SonarQube, 테스트, 빌드
       │
       ├─ [재사용 워크플로우] Build & Push Image
       │       └─ Docker Buildx → Container Registry 푸시
       │
       └─ [재사용 워크플로우] Deploy to Kubernetes (Helm)
               └─ Helm upgrade/install → Deployment/Service/HPA 반영
````

모든 서비스는 위 구조를 그대로 재사용해서, **코드는 각 서비스 레포에 있지만, 빌드/배포 방식은 한 가지 패턴으로 통일**할 수 있습니다.

---

## 3. 브랜치 ↔ 환경 ↔ 네임스페이스

이 템플릿은 다음과 같은 기본 매핑을 예시로 제공합니다.

```text
dev   브랜치  → dev   환경  → app-dev   네임스페이스
stage 브랜치  → stage 환경  → app-stage 네임스페이스
prod  브랜치  → prod  환경  → app-prod  네임스페이스
```

각 CI/CD 예시 워크플로우(`java-app-ci-cd.yml`, `nextjs-app-ci-cd.yml`)에서:

* `github.ref`에 따라 `environment` 값이 `dev / stage / prod`로 매핑되고
* 동일한 값으로

    * 적용할 `values-{environment}.yaml` 선택
    * 배포할 Namespace 선택 (`app-dev`, `app-stage`, `app-prod`)

실제 프로젝트에서는 아래를 자유롭게 수정해서 사용할 수 있습니다.

* 브랜치 전략: `develop / main / release-*` 등
* Namespace 이름: `sampleapp-dev`, `myproject-stage` 등
* 환경 이름: `dev`, `test`, `qa`, `prod` 등

---

## 4. Helm Chart 설계 철학 (`infra-charts/base-app`)

### 4.1 단일 Chart + values 분리

이 템플릿은 다음과 같은 패턴을 따릅니다.

* **Chart는 하나** (`infra-charts/base-app`)
* 서비스별/환경별 차이는 모두 **values 파일**로 처리

장점:

* 새로운 서비스가 추가되더라도, **Chart 복붙 없이 values만 추가**하면 됨
* Deployment/Service/HPA 등의 스펙을 공통으로 관리할 수 있어,
  자원 설정/프로브/HPA 정책을 일관되게 유지 가능
* 나중에 공통 패턴을 변경할 때, Chart만 수정하면 전체 서비스에 전파 가능

### 4.2 `values.yaml` 역할

* `infra-charts/base-app/values.yaml`

    * Chart에 대한 **기본값** (replicaCount, resources, probes, autoscaling 등)
* 각 애플리케이션 레포의 `values.yaml`

    * 해당 서비스에 고정된 설정
    * 예: port, targetPort, 공통 환경 변수, 공통 secrets/config

예시:

```yaml
# 서비스 레포의 values-prod.yaml 예시
replicaCount: 2
resources:
  requests:
    cpu: "400m"
    memory: "1Gi"
  limits:
    cpu: "1"
    memory: "2Gi"
autoscaling:
  enabled: true

env: "prod"
```

### 4.3 공통으로 제공하는 기능

`base-app` Chart는 대략 다음을 공통으로 처리합니다.

* **Deployment**

    * image.repository / tag
    * replicaCount
    * `SPRING_PROFILES_ACTIVE` 또는 env 값을 `env` 필드로부터 주입
    * liveness/readiness probe 기본값 제공
* **Service**

    * ClusterIP/NodePort 등 type 설정
    * 포트 매핑(port, targetPort)
* **HPA**

    * `autoscaling.enabled=true`일 때 자동 생성
* **Volume / envFrom 확장**

    * `extraVolumes`, `extraVolumeMounts`
    * `envFromSecrets`, `envFromConfigMaps` 등

---

## 5. GitHub Actions 설계 개요

### 5.1 재사용 빌드 워크플로우

`reusable-build-and-push-image.yml`은 다음을 담당합니다.

* Docker Buildx 세팅
* 컨테이너 레지스트리 로그인
* `app-name` + Git SHA 기준으로 이미지 태그 생성
* `docker/build-push-action`을 이용한 빌드 & 푸시
* 필요 시 Docker Hub 로그인 및 캐시 활용

이 워크플로우는 실제 서비스 레포 입장에서 보면:

* **“이미지 안 만들어도 돼, 템플릿이 알아서 만들어줌”**에 해당합니다.
* 서비스 레포에서는 `app-name`, `context`, `dockerfile-path`, `environment` 정도만 넘겨주면 됨.

### 5.2 재사용 배포 워크플로우

`reusable-deploy-to-k8s-helm.yml`은:

* `KUBE_CONFIG`를 받아 클러스터에 연결하고
* Helm을 설치한 뒤
* `helm upgrade --install`로 `base-app` Chart를 배포합니다.

입력 값:

* `app-name` → Helm Release 이름
* `namespace` → 배포할 Namespace
* `image-tag` → 빌드된 이미지 태그
* `values-path` → 애플리케이션 레포의 `values.yaml`
* `environment` → dev/stage/prod
* `chart-path` → `infra-charts/base-app` (기본값)

### 5.3 서비스별 파이프라인 예시

* `java-app-ci-cd.yml`

    * 브랜치 기반 환경 매핑
    * (옵션) SonarQube 분석
    * `reusable-build-and-push-image` 호출
    * `reusable-deploy-to-k8s-helm` 호출
* `nextjs-app-ci-cd.yml`

    * Java 전용 단계 없이, 동일한 빌드/배포 패턴만 사용

실제 서비스 레포에서는:

* 이 예시 파일들을 **복사 → 서비스 이름/네임스페이스/values 경로만 수정**하면 바로 사용 가능
* 혹은, 이 템플릿 레포를 외부 레포로 두고
  `uses: owner/k8s-helm-cicd-templates/.github/workflows/reusable-*.yml@v1` 형태로 직접 참조해도 됨

---

## 6. 실제 도입 시 커스터마이징 포인트

이 템플릿은 의도적으로 **벤더/회사에 종속된 정보**를 제거한 상태입니다.
실제 환경에 적용할 때는 다음 부분을 각자 환경에 맞게 바꿔야 합니다.

1. **컨테이너 레지스트리**

    * `CONTAINER_REGISTRY`: 예) `registry.example.com`
    * 계정/토큰: `CONTAINER_REGISTRY_USERNAME`, `CONTAINER_REGISTRY_PASSWORD`

2. **Kubernetes 클러스터**

    * `KUBE_CONFIG` GitHub Secret에 kubeconfig 내용 저장
    * Namespace 이름: `app-dev`, `app-stage`, `app-prod` 대신 원하는 네임스페이스로 조정

3. **리소스 & HPA 정책**

    * `infra-charts/base-app/values.yaml` 안의 requests/limits/HPA 정책을

        * 전체적인 기준에 맞게 수정하거나
        * 서비스별 values 파일에서 override

4. **브랜치 전략**

    * `dev/stage/prod` 외에 `feat/*`, `release/*`를 추가해서

        * “PR 시 빌드만”,
        * “release 브랜치에서만 배포” 등도 쉽게 확장 가능

---

## 7. 이 템플릿으로 얻을 수 있는 것

정리하면, 이 템플릿을 사용하면:

1. 신규 서비스가 생겨도,

    * Dockerfile + values 파일 + CI/CD YAML 한 장 복사로
    * **동일한 방식으로 k8s에 배포**할 수 있습니다.

2. 운영 중에 “리소스 정책/HPA 정책/프로브 설정을 바꾸고 싶다” 같은 요구가 생기면,

    * `infra-charts/base-app`만 수정해도
    * **모든 서비스에 동일한 룰로 반영**할 수 있습니다.

3. 레포를 포트폴리오나 레퍼런스로 보여줄 때,

    * “특정 회사/클라우드에 종속된 내부 코드”가 아니라
    * **범용적인 Helm + GitHub Actions CI/CD 패턴**으로 정리된 결과물을 제시할 수 있습니다.

---

> 이 문서는 전체 구조를 설명하는 개요 문서입니다.
> 실제 구현 세부 내용이 궁금하다면 다음 문서를 함께 참고하세요:
>
> * `docs/02-helm-base-app.md` – Helm Chart 세부 구조
> * `docs/03-workflows-java.md` – Java CI/CD 파이프라인 상세
> * `docs/04-workflows-nextjs.md` – Next.js CI/CD 파이프라인 상세
> * `docs/05-how-to-adopt.md` – 실제 팀/프로젝트에 도입하는 방법
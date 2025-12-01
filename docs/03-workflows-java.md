# 03. GitHub Actions – Java 백엔드 CI/CD 워크플로우

## 1. 이 문서의 목적

이 문서는 **Java 기반 백엔드 서비스**를  
`k8s-helm-cicd-templates`에 포함된 공통 워크플로우를 이용해

- **빌드 → Docker 이미지 생성 → 레지스트리 푸시 → Helm 배포**

까지 자동화하는 예시를 설명합니다.

여기에서 설명하는 YAML들은 **템플릿/예시**이며,  
실제 프로젝트에서는 브랜치 전략, 네이밍, Secret 등만 변경해서 사용할 수 있습니다.

---

## 2. 전체 구조

Java 서비스 레포(또는 예시 디렉토리)는 대략 다음 구조를 가집니다.

```bash
.
├── Dockerfile
├── pom.xml                # Maven 기준 예시
├── src/...
├── values.yaml            # 공통 기본 설정
├── values-dev.yaml.yaml        # dev 환경 override
├── values-stage.yaml      # stage 환경 override
└── values-prod.yaml       # prod 환경 override

.github/
└── workflows/
    └── java-app-ci-cd.yml # 이 문서에서 설명하는 Java CI/CD 파이프라인
````

`k8s-helm-cicd-templates` 레포(또는 공통 인프라 레포)에는 다음이 포함되어 있습니다.

```bash
.github/workflows/
  reusable-build-and-push-image.yml   # 공통: Docker 빌드 & 레지스트리 푸시
  reusable-deploy-to-k8s-helm.yml     # 공통: Helm 배포

infra-charts/
  base-app/                           # 공통 Helm Chart
```

> 실제 구조는 팀 상황에 따라:
>
> * “서비스 레포 안에 Helm Chart + 재사용 워크플로우를 같이 두는 방식”
> * “CI/CD 템플릿 레포를 별도 두고, 서비스 레포에서 `uses: owner/repo/.github/workflows/...` 로 불러오는 방식”
    >   둘 중 편한 쪽을 선택하면 됩니다.

---

## 3. Java CI/CD 워크플로우 개요 (`java-app-ci-cd.yml`)

### 3.1 트리거

```yaml
on:
  push:
    branches: [ prod, stage, dev ]
  workflow_dispatch:
    inputs:
      run_sonar:
        description: 'SonarQube 분석 실행 여부'
        type: boolean
        required: false
        default: false
```

* `dev / stage / prod` 브랜치에 푸시될 때 자동 실행
* `workflow_dispatch`를 통해 수동 실행도 가능

    * 필요 시 SonarQube 분석 버튼(on/off) 옵션 제공

### 3.2 주요 Job

1. **prepare**

    * 레포 이름을 기반으로 `app-name`(릴리스 이름)을 생성
    * 예: `github.repository = my-org/user-service` → `app-user-service`

2. **sonarqube** (옵션)

    * `workflow_dispatch` + `run_sonar = true`일 때만 실행
    * `mvn clean compile` + SonarQube 분석

3. **build-and-push**

    * 재사용 워크플로우 `reusable-build-and-push-image.yml` 호출
    * Docker 이미지 빌드 & 레지스트리 푸시

4. **deploy**

    * 재사용 워크플로우 `reusable-deploy-to-k8s-helm.yml` 호출
    * `infra-charts/base-app` Chart를 사용해 Helm 배포

---

## 4. 예시 전체 YAML

아래는 Java 백엔드 서비스에서 사용할 수 있는 **예시 전체 워크플로우**입니다.

```yaml
name: CI/CD (Java app + Helm)

on:
  push:
    branches: [ prod, stage, dev ]
  workflow_dispatch:
    inputs:
      run_sonar:
        description: 'SonarQube 분석 실행 여부'
        type: boolean
        required: false
        default: false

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

  sonarqube:
    needs: prepare
    if: |
      github.event_name == 'workflow_dispatch' && github.event.inputs.run_sonar == 'true'
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0

      - name: Java 설정
        uses: actions/setup-java@v4
        with:
          java-version: '21'
          distribution: 'temurin'

      - name: Maven 캐시
        uses: actions/cache@v3
        with:
          path: ~/.m2
          key: ${{ runner.os }}-m2-${{ hashFiles('pom.xml') }}
          restore-keys: |
            ${{ runner.os }}-m2-

      - name: mvnw 실행 권한 부여
        run: chmod +x ./mvnw || true

      # (옵션) 분석 제외 대상 등 사전 정리 작업 예시
      - name: Pre-clean generated files (optional)
        run: |
          echo "Add cleanup logic here if needed (e.g. generated dashboards, reports)"

      - name: SonarQube 분석
        env:
          SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}
        run: |
          REPO_NAME=$(echo '${{ github.repository }}' | awk -F/ '{print $2}')
          ./mvnw clean compile -DskipTests \
            org.sonarsource.scanner.maven:sonar-maven-plugin:5.2.0.4988:sonar \
            -Dsonar.projectKey=${{ github.repository_owner }}-${REPO_NAME} \
            -Dsonar.host.url=${{ secrets.SONAR_HOST_URL }}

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

위 예시에서는 다음과 같이 매핑합니다.

```yaml
environment: ${{ github.ref == 'refs/heads/dev' && 'dev'
              || github.ref == 'refs/heads/stage' && 'stage'
              || github.ref == 'refs/heads/prod' && 'prod'
              || 'default' }}

namespace: ${{ github.ref == 'refs/heads/dev' && 'app-dev'
            || github.ref == 'refs/heads/stage' && 'app-stage'
            || github.ref == 'refs/heads/prod' && 'app-prod' }}
```

* `dev` 브랜치 → `environment: dev`, `namespace: app-dev`
* `stage` 브랜치 → `environment: stage`, `namespace: app-stage`
* `prod` 브랜치 → `environment: prod`, `namespace: app-prod`

`reusable-deploy-to-k8s-helm.yml` 안에서는:

* 모든 배포에 `infra-charts/base-app/values.yaml` 기본값을 적용하고,
* 서비스 레포의 `values.yaml` + `values-{environment}.yaml`을 추가로 merge해서 사용하도록 구현할 수 있습니다.

> 실제 프로젝트에서는 네임스페이스 이름(`app-*`)을
> 서비스/조직 환경에 맞게 `myproject-dev`, `sampleapp-dev` 등으로 변경하면 됩니다.

---

## 6. 재사용 빌드 워크플로우 (`reusable-build-and-push-image.yml`) 개요

별도 파일에 정의된 재사용 워크플로우는 대략 다음과 같은 역할을 합니다.

```yaml
name: Build and Push to Registry (Helm)

on:
  workflow_call:
    inputs:
      app-name:
        required: true
        type: string
      dockerfile-path:
        required: false
        type: string
        default: './Dockerfile'
      context:
        required: false
        type: string
        default: '.'
      environment:
        required: false
        type: string
        default: 'default'
    secrets:
      CONTAINER_REGISTRY:
        required: true
      CONTAINER_REGISTRY_USERNAME:
        required: true
      CONTAINER_REGISTRY_PASSWORD:
        required: true
    outputs:
      image-tag:
        value: ${{ jobs.build.outputs.image-tag }}

jobs:
  build:
    runs-on: ubuntu-latest
    outputs:
      image-tag: ${{ steps.set_output.outputs.tag }}

    steps:
      - uses: actions/checkout@v4

      - uses: docker/setup-buildx-action@v3

      - id: meta
        uses: docker/metadata-action@v5
        with:
          images: ${{ secrets.CONTAINER_REGISTRY }}/${{ inputs.app-name }}
          tags: |
            type=sha,prefix={{branch}}-,priority=200
            type=ref,event=branch,priority=100

      - id: set_output
        run: echo "tag=${{ steps.meta.outputs.version }}" >> "$GITHUB_OUTPUT"

      - uses: docker/login-action@v3
        with:
          registry: ${{ secrets.CONTAINER_REGISTRY }}
          username: ${{ secrets.CONTAINER_REGISTRY_USERNAME }}
          password: ${{ secrets.CONTAINER_REGISTRY_PASSWORD }}

      - name: Build and Push with cache
        uses: docker/build-push-action@v5
        with:
          context: ${{ inputs.context }}
          file: ${{ inputs.dockerfile-path }}
          push: true
          tags: ${{ steps.meta.outputs.tags }}
          labels: ${{ steps.meta.outputs.labels }}
          build-args: |
            BUILD_ENV=${{ inputs.environment }}
          cache-from: type=local,src=/buildx-cache
          cache-to: type=local,dest=/buildx-cache,mode=max
```

* Java/Next.js/기타 어떤 언어든, **Dockerfile만 있으면** 동일하게 사용 가능
* `BUILD_ENV` 빌드 arg을 사용하면, Dockerfile에서 환경별 빌드 옵션도 줄 수 있음

---

## 7. 재사용 배포 워크플로우 (`reusable-deploy-to-k8s-helm.yml`) 개요

배포는 대략 다음과 같이 구현합니다.

```yaml
name: Deploy to Kubernetes (Helm)

on:
  workflow_call:
    inputs:
      app-name:
        required: true
        type: string
      namespace:
        required: true
        type: string
      image-tag:
        required: true
        type: string
      values-path:
        required: true
        type: string
      environment:
        required: true
        type: string
      chart-path:
        required: false
        type: string
        default: './infra-charts/base-app'
    secrets:
      KUBE_CONFIG:
        required: true
      CONTAINER_REGISTRY:
        required: true

jobs:
  deploy:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Install kubectl
        uses: azure/setup-kubectl@v4

      - name: Install helm
        uses: azure/setup-helm@v4

      - name: Configure kubeconfig
        run: |
          mkdir -p "$HOME/.kube"
          echo "${{ secrets.KUBE_CONFIG }}" > "$HOME/.kube/config"
          chmod 600 "$HOME/.kube/config"

      - name: Helm Deploy
        run: |
          echo "Deploying ${{ inputs.app-name }} to namespace=${{ inputs.namespace }}, env=${{ inputs.environment }}"

          BASE_VALUES_FILE="${{ inputs.chart-path }}/values.yaml"
          APP_VALUES_FILE="${{ inputs.values-path }}"
          ENV_VALUES_FILE="./values-${{ inputs.environment }}.yaml"

          ENV_VALUES_FLAG=""
          if [ -f "$ENV_VALUES_FILE" ]; then
            ENV_VALUES_FLAG="-f $ENV_VALUES_FILE"
          else
            echo "⚠️ Environment values file not found: $ENV_VALUES_FILE"
          fi

          helm upgrade --install "${{ inputs.app-name }}" "${{ inputs.chart-path }}" \
            -n "${{ inputs.namespace }}" \
            -f "$BASE_VALUES_FILE" \
            -f "$APP_VALUES_FILE" \
            $ENV_VALUES_FLAG \
            --set image.repository="${{ secrets.CONTAINER_REGISTRY }}/${{ inputs.app-name }}" \
            --set image.tag="${{ inputs.image-tag }}"
```

* base Chart values + 서비스 values + 환경별 values 를 순서대로 merge
* 이미지 경로는 항상 `CONTAINER_REGISTRY/app-name:image-tag` 형태로 통일

---

## 8. 커스터마이징 포인트

### 8.1 빌드 도구 변경 (Maven → Gradle 등)

* `sonarqube` job 내부의 빌드/분석 명령만 바꿔주면 됩니다.

    * 예: `./gradlew clean build sonarqube`

### 8.2 테스트 단계 추가

`build-and-push` 전에 다음과 같은 Job을 하나 더 추가할 수 있습니다.

```yaml
  test:
    needs: prepare
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with:
          java-version: '21'
          distribution: 'temurin'
      - name: Run tests
        run: ./mvnw test
```

그리고 `build-and-push`의 `needs`에 `test`를 포함:

```yaml
  build-and-push:
    needs: [ prepare, test ]
    ...
```

### 8.3 멀티 모듈 레포

* 특정 모듈만 빌드하고 싶다면:

    * Dockerfile에서 해당 모듈만 패키징하거나,
    * Maven/Gradle에서 `-pl module-name -am` 옵션 사용
* SonarQube 분석 시에도 동일하게 모듈 타깃을 조정 가능

---

## 9. 요약

* Java 백엔드는 **“서비스별 워크플로우 1개 + 공통 재사용 워크플로우 2개 + 공통 Helm Chart 1개”** 구조로 CI/CD를 구성합니다.
* 서비스 레포 입장에서는:

    * Dockerfile
    * values.yaml / values-dev.yaml / values-stage.yaml / values-prod.yaml
    * `.github/workflows/java-app-ci-cd.yml`
      정도만 준비하면,
* 브랜치(`dev/stage/prod`)에 따라 **자동으로 dev/stage/prod 환경에 배포**할 수 있습니다.

> 이 문서의 예시는 기본 패턴을 보여주는 것이며,
> 실제 팀/프로젝트에서는 테스트/코드 스캔/슬랙 알림 등 필요한 Job을
> 이 구조 위에 자유롭게 덧붙이면 됩니다.
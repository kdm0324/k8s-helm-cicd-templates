# 02. Helm Chart – `infra-charts/base-app` 설명

## 1. 이 문서의 목적

이 문서는 `infra-charts/base-app` Helm Chart의 구조와 설정 방법을 설명합니다.

`base-app` Chart는:

- 여러 서비스(백엔드, 프론트엔드 등)를  
- **하나의 공통 Deployment/Service/HPA 패턴**으로 배포할 수 있게 하는  
**범용 애플리케이션용 Helm Chart**입니다.

서비스마다 Chart를 새로 만들지 않고,  
**동일한 Chart + 서비스별 values 파일만으로 배포 전략을 통일**하는 것이 목표입니다.

---

## 2. 디렉토리 구조

```bash
infra-charts/
└── base-app/
    ├── Chart.yaml        # Chart 메타데이터
    ├── values.yaml       # Chart 기본값 (공통)
    └── templates/
        ├── deployment.yaml
        ├── service.yaml
        ├── hpa.yaml
        └── _helpers.tpl  # (필요 시) 이름/라벨 헬퍼
````

### 2.1 파일 역할

* **Chart.yaml**

    * Chart 이름, 버전, 타입 등의 메타정보를 정의
* **values.yaml**

    * replicaCount, image, service, resources, autoscaling, probes 등 기본값 정의
    * 서비스 레포(또는 환경별 values)에서 override 가능
* **templates/deployment.yaml**

    * 실제 애플리케이션 Pod/Deployment 스펙
* **templates/service.yaml**

    * Service 타입/포트/셀렉터 정의
* **templates/hpa.yaml**

    * `autoscaling.enabled=true` 시 생성되는 HPA 스펙
* **templates/_helpers.tpl** (선택)

    * `fullname`, `name` 등 네이밍 규칙 공통 함수

---

## 3. values.yaml 기본 구조

`base-app/values.yaml`는 Chart의 **기본 동작**을 정의합니다.

```yaml
replicaCount: 1

image:
  repository: ""
  tag: "latest"
  pullPolicy: IfNotPresent

imagePullSecrets: []
nameOverride: ""
fullnameOverride: ""

serviceAccount:
  create: false
  annotations: {}
  name: ""

podAnnotations: {}
podLabels: {}

podSecurityContext: {}
securityContext: {}

service:
  type: ClusterIP
  port: 80
  targetPort: 8080

resources:
  requests:
    cpu: "200m"
    memory: "512Mi"
  limits:
    cpu: "500m"
    memory: "1Gi"

autoscaling:
  enabled: false
  minReplicas: 1
  maxReplicas: 5
  targetCPUUtilizationPercentage: 75

env: "default"

envFromSecrets: []      # ex) ["my-app-secret"]
envFromConfigMaps: []   # ex) ["my-app-config"]

livenessProbe:
  path: /actuator/health/liveness
  port: http
  initialDelaySeconds: 30
  periodSeconds: 10

readinessProbe:
  path: /actuator/health/readiness
  port: http
  initialDelaySeconds: 10
  periodSeconds: 5

nodeSelector: {}
tolerations: []
affinity: {}

extraVolumes: []
extraVolumeMounts: []
```

### 3.1 핵심 파라미터 정리

* **replicaCount**

    * 기본 replica 수 (HPA 미사용 시)
* **image.repository / tag / pullPolicy**

    * CI/CD에서 `--set image.repository=... --set image.tag=...`로 덮어쓰기
* **service**

    * `port`: Service가 외부에 노출하는 포트
    * `targetPort`: 컨테이너 포트 (Java: 8080, Next.js: 3000 등)
* **resources**

    * CPU/메모리 requests & limits
* **autoscaling**

    * `enabled: true` → `templates/hpa.yaml` 생성
* **env**

    * 애플리케이션 환경 값 (예: Spring Profile: `dev`, `stage`, `prod`)
* **envFromSecrets / envFromConfigMaps**

    * `envFrom`로 Secret/ConfigMap을 통째로 주입
* **probes**

    * 헬스체크 엔드포인트 경로/타이밍 설정
* **extraVolumes / extraVolumeMounts**

    * 추가 볼륨/마운트가 필요할 때 사용하는 확장 포인트

---

## 4. Deployment 템플릿 동작 방식

### 4.1 SPRING_PROFILES_ACTIVE / env 주입

`env` 값은 Deployment 내 컨테이너 환경변수로 주입됩니다.
(Spring이 아니더라도, 환경별 설정이 필요한 경우 자유롭게 활용 가능)

```yaml
env:
  - name: SPRING_PROFILES_ACTIVE
    value: {{ .Values.env | quote }}
```

* Java/Spring 기준:

    * `env: "dev"` → `SPRING_PROFILES_ACTIVE=dev`
    * 프로파일별 application-dev.yml 등과 연동해 사용
* Next.js 등 다른 프레임워크에서는:

    * 필요 시 Chart를 약간 수정하여 `NODE_ENV` 등에 매핑하거나,
    * `env` 대신 service values에서 별도의 `extraEnv` 형태로 확장해도 됨

### 4.2 envFromSecrets / envFromConfigMaps

values 예시:

```yaml
envFromSecrets:
  - my-app-secret
envFromConfigMaps:
  - my-app-config
```

템플릿에서:

```yaml
envFrom:
  {{- range .Values.envFromSecrets }}
  - secretRef:
      name: {{ . }}
  {{- end }}
  {{- range .Values.envFromConfigMaps }}
  - configMapRef:
      name: {{ . }}
  {{- end }}
```

* 여러 Secret/ConfigMap을 `envFrom`으로 붙여서
  개별 환경변수 선언 없이 한 번에 주입 가능
* Secret/ConfigMap 생성은 Chart 외부에서 수행한다고 가정
  (ex: `kubectl apply -f secret.yaml` 또는 별도 Helm Release)

### 4.3 리소스 & 프로브 설정

* **resources**

    * `base-app/values.yaml`에서 기본값 제공
    * 서비스/환경별 `values-prod.yaml` 등에서 override 추천

* **probes**

    * liveness/readiness 경로를 기본값으로 제공

        * Spring Boot: `/actuator/health/liveness`, `/actuator/health/readiness`
    * 프레임워크마다 다르면 서비스 values에서 변경

예시:

```yaml
livenessProbe:
  path: /healthz
  port: http
  initialDelaySeconds: 20
  periodSeconds: 10

readinessProbe:
  path: /readyz
  port: http
  initialDelaySeconds: 5
  periodSeconds: 5
```

---

## 5. Service 템플릿 동작 방식

`templates/service.yaml`의 기본 구조는 다음과 같습니다.

* type: `ClusterIP` (기본)
* selector: Deployment와 동일 라벨
* port/targetPort: values 기반

values 예시:

```yaml
service:
  type: ClusterIP
  port: 80
  targetPort: 8080
```

* Java 백엔드:

    * `targetPort: 8080`
* Next.js:

    * `targetPort: 3000`

외부 Exposure 방식은:

* Ingress Controller 사용 시: Service는 대부분 ClusterIP로 두고 Ingress 리소스에서 라우팅
* NodePort/LoadBalancer가 필요하다면:

    * `service.type: NodePort` 또는 `LoadBalancer`로 변경

---

## 6. HPA 템플릿 동작 방식

`templates/hpa.yaml`은 다음 조건일 때만 생성됩니다.

```yaml
autoscaling:
  enabled: true
```

기본 스펙:

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: {{ include "base-app.fullname" . }}
  minReplicas: {{ .Values.autoscaling.minReplicas }}
  maxReplicas: {{ .Values.autoscaling.maxReplicas }}
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: {{ .Values.autoscaling.targetCPUUtilizationPercentage }}
```

환경별 values 예시:

```yaml
# values-prod.yaml
autoscaling:
  enabled: true
  minReplicas: 2
  maxReplicas: 10
  targetCPUUtilizationPercentage: 70
```

* dev/stage에서는 `enabled: false` 로 두고,
  prod에서만 HPA 활성화하는 패턴을 권장

---

## 7. Volume / VolumeMount 확장

어플리케이션에 추가 볼륨이 필요한 경우:

```yaml
extraVolumes:
  - name: config-volume
    configMap:
      name: my-config

extraVolumeMounts:
  - name: config-volume
    mountPath: /app/config
    readOnly: true
```

위 값을 서비스 값에 넣으면, Deployment 템플릿이 그대로 merge됩니다.

* ConfigMap, Secret, PVC, EmptyDir 등 모든 Volume 타입 사용 가능
* 공통 Chart는 **“꽂을 자리만 제공하고, 무엇을 꽂을지는 서비스가 결정”**하는 구조

---

## 8. 서비스/환경별 values 구성 패턴

실제 서비스 레포에서는 다음과 같이 쓰는 것을 추천합니다.

```bash
# 서비스 레포
.
├── values.yaml          # 서비스 공통 설정
├── values-dev.yaml.yaml      # dev 전용 override
├── values-stage.yaml    # stage 전용 override
└── values-prod.yaml     # prod 전용 override
```

예시:

```yaml
# values.yaml
service:
  port: 80
  targetPort: 8080

envFromSecrets:
  - my-app-secret

# values-dev.yaml.yaml
env: "dev"
resources:
  requests:
    cpu: "100m"
    memory: "256Mi"
  limits:
    cpu: "300m"
    memory: "512Mi"

# values-prod.yaml
env: "prod"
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
  minReplicas: 2
  maxReplicas: 5
  targetCPUUtilizationPercentage: 70
```

그리고 CI/CD에서는:

```bash
helm upgrade --install my-app ./infra-charts/base-app \
  -n app-prod \
  -f ./infra-charts/base-app/values.yaml \
  -f ./values.yaml \
  -f ./values-prod.yaml \
  --set image.repository=REGISTRY/my-app \
  --set image.tag=IMAGE_TAG
```

> 이 호출 로직은
> `reusable-deploy-to-k8s-helm.yml` 안에서 자동으로 수행되도록 구성되어 있습니다.

---

## 9. 커스터마이징 가이드

### 9.1 프레임워크별 헬스체크가 다를 때

* Spring Boot 외의 프레임워크라서 `/actuator/health/*` 가 없다면:

    * `infra-charts/base-app/values.yaml` 기본값을 바꾸거나
    * 각 서비스 `values-*.yaml`에서 probe 경로를 override

### 9.2 NodeSelector / Tolerations / Affinity 사용

특정 노드에만 배포하고 싶거나, Taint/Toleration이 있는 경우:

```yaml
nodeSelector:
  nodepool: high-memory

tolerations:
  - key: "role"
    operator: "Equal"
    value: "backend"
    effect: "NoSchedule"

affinity:
  # 필요 시 podAntiAffinity 등 추가
```

Chart 템플릿에서는 그대로 `pod.spec`에 merge됩니다.

### 9.3 다양한 언어/런타임에 적용

* Java/Spring, Next.js 외에도:

    * Go, Node.js, Python, .NET 등 어떤 런타임이든
    * **컨테이너 이미지 + 포트 + 헬스체크 경로만 다르게** 설정하면 동일 Chart로 배포 가능

---

## 10. 요약

* `infra-charts/base-app` 은 **공통 애플리케이션 배포용 Helm Chart**입니다.
* Deployment / Service / HPA / Volumes / envFrom / Probes 등
  **대부분의 일반적인 웹 서비스 요구사항을 한 번에 커버**합니다.
* 서비스별/환경별 차이는

    * `values.yaml` + `values-{env}.yaml` 만으로 표현할 수 있고,
    * CI/CD에서 브랜치/환경에 따라 적절한 values 파일이 적용되도록 설계했습니다.

> 이 Chart는 “회사/벤더 종속이 없는, 범용 앱 배포 템플릿”을 목표로 합니다.
> 팀/조직의 공통 규칙(리소스 정책, HPA 기준, 라벨 규칙 등)에 맞게
> `values.yaml`과 템플릿을 조금씩 커스터마이징해서 사용하시면 됩니다.
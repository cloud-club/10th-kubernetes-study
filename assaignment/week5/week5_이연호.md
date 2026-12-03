# week5 이연호

## 수행 범위

| 과제 | 수행 여부 |
| --- | --- |
| 1. Helm으로 LGTM 배포, 디스크 마운트 | 수행 |
| 2. 클라이언트 데이터 전송, Grafana 대시보드, 여러 앱 트레이스 테스트 | 수행 |
| 3. 쓰기·읽기 경로와 역할 설명 | 수행 |
| 4. 로컬 디스크를 S3로 바꾸면 (고급) | 수행 (예상과 정리) |
| 5. 대시보드 지연 진단 시나리오 (고급) | 수행 (추적 계획) |

## 실습 환경

| 항목 | 버전 |
| --- | --- |
| 클러스터 | kind v0.32.0, 단일 노드 (`kind-monitoring`) |
| Kubernetes | v1.36.1 |
| Helm | v4.2.3 |
| StorageClass | `standard` (kind 기본 제공, 노드 안 폴더를 디스크로 붙여줌) |
| 네임스페이스 | `observability-client-demo` (앱, Alloy, LGTM 모두 여기) |
| 준비 YAML | 과제의 "기존 StorageClass 사용 · Alloy + SDK 앱" 블록 |

실습 파일은 개인 저장소 `k8s-cicd-lab`의 `monitoring/` 폴더에 두었습니다.

---

# 1. Helm으로 LGTM 배포하고 디스크 마운트

### 설치한 차트

| 컴포넌트 | Helm 차트 | 차트 버전 | 이미지 버전 | 저장 방식 |
| --- | --- | --- | --- | --- |
| Loki | `grafana-community/loki` | 21.6.5 | 3.7.11 | StatefulSet + PVC 2Gi |
| Tempo | `grafana-community/tempo` | 3.2.1 | 3.1.1 | StatefulSet + PVC 2Gi |
| Mimir | 직접 만든 차트 `monitoring/mimir` | 0.1.0 | 3.2.0 | StatefulSet + PVC 2Gi |
| Grafana | `grafana-community/grafana` | 14.7.1 | 13.3.2 | Deployment + PVC 1Gi |

- Loki 차트는 `grafana-community` 저장소로 옮겨져서 그쪽 차트를 사용했습니다.
- Mimir는 단일 인스턴스 차트가 없었습니다. 공식 `mimir-distributed` 차트는 여러 컴포넌트로 나뉘어 Pod가 많이 뜨고, Service 이름도 Alloy가 보내는 `mimir:8080`과 맞지 않았습니다. 그래서 공식 Get started 문서의 단일 인스턴스(monolithic) 설정을 바탕으로 작은 차트를 직접 만들었습니다.
- 데이터를 저장하는 Loki, Tempo, Mimir는 StatefulSet으로 띄웠습니다. Pod 이름이 `-0`으로 고정되고, 다시 떠도 같은 PVC(`storage-<이름>-0`)를 다시 붙여줍니다.

### Deployment와 StatefulSet ❓

| | Deployment | StatefulSet |
| --- | --- | --- |
| Pod 이름 | 랜덤 (`otel-sdk-app-5799995994-rwjv5`) | 순번으로 고정 (`loki-0`, `tempo-0`, `mimir-0`) |
| Pod가 다시 뜨면 | 이름이 바뀐 완전히 새 Pod | 같은 이름으로 다시 뜸 |
| 디스크(PVC) | 보통 쓰지 않음 | Pod마다 전용 PVC를 만들고, 다시 떠도 자기 PVC를 그대로 붙임 |
| 맞는 용도 | 데이터를 들고 있지 않은 앱 | 데이터를 저장하는 앱 |
| 이번 실습 | 샘플 앱, Alloy, Grafana | Loki, Tempo, Mimir |

Deployment의 Pod는 누가 대신해도 상관없는 일꾼이고, StatefulSet의 Pod는 각자 담당 금고(PVC)가 있는 일꾼입니다. Mimir가 재시작 후 다른 빈 디스크를 받으면 지금까지의 메트릭이 사라진 것처럼 보이기 때문에, 저장소는 StatefulSet으로 띄워 같은 PVC를 다시 붙이게 했습니다. Grafana는 PVC를 쓰지만 Pod 하나만 띄우는 구성이라 차트 기본값대로 Deployment + PVC를 사용했습니다.

### 설치 명령

```bash
helm repo add grafana-community https://grafana-community.github.io/helm-charts
helm repo update

helm install loki grafana-community/loki -n observability-client-demo -f monitoring/loki-values.yaml
helm install tempo grafana-community/tempo -n observability-client-demo -f monitoring/tempo-values.yaml
helm install mimir monitoring/mimir -n observability-client-demo
helm install grafana grafana-community/grafana -n observability-client-demo -f monitoring/grafana-values.yaml

helm list -n observability-client-demo
```

### values 파일

**loki-values.yaml**

```yaml
deploymentMode: Monolithic

loki:
  image:
    tag: 3.7.11
  auth_enabled: false            # Alloy가 테넌트 정보를 보내지 않아서 끔
  commonConfig:
    replication_factor: 1
  storage:
    type: filesystem             # 로컬 파일시스템
  schemaConfig:
    configs:
      - from: "2024-04-01"
        store: tsdb
        object_store: filesystem
        schema: v13
        index:
          prefix: loki_index_
          period: 24h
  limits_config:
    allow_structured_metadata: true

singleBinary:
  replicas: 1
  persistence:
    enabled: true
    storageClass: standard
    size: 2Gi

# 다른 배포 방식의 컴포넌트는 0
backend: { replicas: 0 }
read: { replicas: 0 }
write: { replicas: 0 }
ingester: { replicas: 0 }
querier: { replicas: 0 }
queryFrontend: { replicas: 0 }
queryScheduler: { replicas: 0 }
distributor: { replicas: 0 }
compactor: { replicas: 0 }
indexGateway: { replicas: 0 }
bloomPlanner: { replicas: 0 }
bloomBuilder: { replicas: 0 }
bloomGateway: { replicas: 0 }

# 캐시는 기본값이 메모리를 수 GB 요구해서 kind에서는 끔
chunksCache: { enabled: false }
resultsCache: { enabled: false }
gateway: { enabled: false }
lokiCanary: { enabled: false }
test: { enabled: false }
```

**tempo-values.yaml**

```yaml
replicas: 1

tempo:
  repository: grafana/tempo
  tag: "3.1.1"
  storage:
    trace:
      backend: local             # 로컬 파일시스템
      local:
        path: /var/tempo/traces
      wal:
        path: /var/tempo/wal
  receivers:
    otlp:
      protocols:
        grpc:
          endpoint: "0.0.0.0:4317"
        http:
          endpoint: "0.0.0.0:4318"

persistence:
  enabled: true                  # 기본값이 false라 직접 켬
  storageClassName: standard
  size: 2Gi
```

**mimir 차트** (`monitoring/mimir/`)

```yaml
# values.yaml
image:
  repository: grafana/mimir
  tag: "3.2.0"
outOfOrderTimeWindow: 30m        # 리뷰 반영: 늦게 도착한 샘플 허용 범위
service:
  port: 8080
persistence:
  storageClassName: standard
  size: 2Gi
  mountPath: /data
```

```yaml
# templates/configmap.yaml 안의 Mimir 설정 (렌더링 결과)
multitenancy_enabled: false
limits:
  out_of_order_time_window: 30m  # 리뷰 반영 (기본값 0)
server:
  http_listen_port: 8080
blocks_storage:
  backend: filesystem
  filesystem:
    dir: /data/mimir/blocks
  bucket_store:
    sync_dir: /data/mimir/tsdb-sync
  tsdb:
    dir: /data/mimir/tsdb
compactor:
  data_dir: /data/mimir/compactor
  sharding_ring:
    kvstore:
      store: memberlist
distributor:
  ring:
    instance_addr: 127.0.0.1
    kvstore:
      store: memberlist
ingester:
  ring:
    instance_addr: 127.0.0.1
    kvstore:
      store: memberlist
    replication_factor: 1
ruler_storage:
  backend: filesystem
  filesystem:
    dir: /data/mimir/rules
store_gateway:
  sharding_ring:
    replication_factor: 1
```

`templates/`에는 이 설정을 담은 ConfigMap, `-target=all`로 Mimir 하나를 띄우는 StatefulSet(PVC는 `volumeClaimTemplates`로 자동 생성), 이름이 `mimir`이고 포트가 8080인 Service를 두었습니다. release 이름을 `mimir`로 설치해야 Service 이름도 `mimir`가 됩니다.

**grafana-values.yaml**

```yaml
replicas: 1
image:
  tag: "13.3.2"
persistence:
  enabled: true                  # /var/lib/grafana
  storageClassName: standard
  size: 1Gi
datasources:
  datasources.yaml:
    apiVersion: 1
    datasources:
      - name: Mimir
        type: prometheus
        uid: mimir
        url: http://mimir:8080/prometheus
        access: proxy
        isDefault: true
      - name: Loki
        type: loki
        uid: loki
        url: http://loki:3100
        access: proxy
      - name: Tempo
        type: tempo
        uid: tempo
        url: http://tempo:3200
        access: proxy
```

### PVC와 마운트 경로 확인

```bash
kubectl get pvc -n observability-client-demo
kubectl -n observability-client-demo get pod <pod> \
  -o jsonpath='{range .spec.containers[0].volumeMounts[*]}{.name}{" → "}{.mountPath}{"\n"}{end}'
docker exec monitoring-control-plane sh -c 'ls /var/local-path-provisioner/*<이름>*'
```

| 컴포넌트 | PVC | 상태 | Pod 마운트 경로 | 설정상 저장 경로 | 노드 디스크에서 확인한 폴더 |
| --- | --- | --- | --- | --- | --- |
| Loki | `storage-loki-0` | Bound | `/var/loki` | `path_prefix: /var/loki`, `chunks_directory: /var/loki/chunks` | `chunks`, `wal`, `tsdb-shipper-active` 등 |
| Tempo | `storage-tempo-0` | Bound | `/var/tempo` | `/var/tempo/traces`, `/var/tempo/wal` | `traces`, `wal`, `live-store` |
| Mimir | `storage-mimir-0` | Bound | `/data` | `/data/mimir/tsdb` 등 | `mimir/tsdb`, `mimir/tsdb-sync` |
| Grafana | `grafana` | Bound | `/var/lib/grafana` | Grafana 기본 데이터 경로 | - |

설정상 저장 경로가 모두 PVC 마운트 경로 아래에 있고, 노드의 실제 디스크 폴더에 데이터가 쌓인 것까지 확인했습니다. 저장 경로가 마운트 경로와 다르면 Pod가 재시작될 때 데이터가 사라지기 때문에 이 부분을 따로 확인했습니다.

Loki 이미지에는 `cat`, `ls` 같은 명령이 없어서 Pod 안에서 직접 볼 수 없었습니다. 그래서 설정은 ConfigMap에서, 실제 데이터는 kind 노드의 디스크 폴더에서 확인했습니다.

### Alloy 목적지와 Service 맞추기

| 신호 | Alloy가 보내는 곳 | 프로토콜 | 맞춘 Service |
| --- | --- | --- | --- |
| Trace | `tempo:4317` | OTLP/gRPC | `tempo` (4317 포함) |
| Metric | `http://mimir:8080/otlp` | OTLP/HTTP | `mimir` (8080) |
| Log | `http://loki:3100/otlp` | OTLP/HTTP | `loki` (3100) |

---

# 2. 데이터 전송과 Grafana 대시보드

샘플 앱과 Alloy는 Ready 상태였고, 샘플 앱은 10초마다 `/work`를 호출하며 메트릭·로그·트레이스를 `alloy:4318`로 보냈습니다.

### 대시보드

- 이름: `kind-otel-sdk`
- 조회 시간 범위: **Last 30 minutes** (Loki를 00:23쯤 설치해서, 그 뒤 데이터가 모두 포함되게 설정)
- 패널: 위부터 메트릭, 로그, 트레이스

![대시보드](../../img/week5/이연호/dashboard.png)

| 패널 | 데이터 소스 | 쿼리 | 결과 |
| --- | --- | --- | --- |
| 메트릭 | Mimir (PromQL) | `demo_http_requests{job="kind-otel-sdk"}` | 요청 누적 수가 10초마다 1씩 올라가는 선 |
| 로그 | Loki (LogQL) | `{service_name="kind-otel-sdk"} \|= "Handled GET /work"` | `Handled GET /work`가 10초 간격으로 표시 |
| 트레이스 | Tempo (TraceQL) | `{resource.service.name="kind-otel-sdk"}` | Trace ID 목록 (`GET /work`) |

`demo_http_requests`는 카운터라서 값이 계속 올라가기만 합니다. 초당 요청 수로 보려면 `rate()`를 씌우면 됩니다.

### 트레이스 상세

![트레이스 상세](../../img/week5/이연호/trace_detail.png)

`kind-otel-sdk-payment`의 트레이스 `78f3d32ccec1c27a0824b8bd8d71ba4b`입니다. 서비스 1개 안에 스팬 2개(`GET /work` 1.11ms → `calculate_total` 40.58µs)가 있고, 실제 계산보다 요청을 받고 응답하는 데 대부분의 시간이 걸린 것을 볼 수 있습니다.

### 여러 앱 트레이스 테스트

```bash
kubectl -n observability-client-demo wait --for=condition=complete job/otel-multi-app-test --timeout=240s
kubectl -n observability-client-demo logs job/otel-multi-app-test
```

결과 마지막 줄에 `PASS 6 traces from 3 apps`가 나왔습니다. `catalog`, `checkout`, `payment` 앱이 각각 독립된 트레이스 2개씩을 만들었고(앱끼리 서로 호출하는 구조는 아님), 각 트레이스의 스팬은 `GET /work`, `calculate_total`이었습니다. Grafana에서 `{resource.service.name="kind-otel-sdk-checkout"}`로 조회하면 checkout 트레이스만 걸러져, Tempo가 서비스 이름별로 구분해 저장하는 것을 확인했습니다.

---

# 3. 수집부터 저장, 화면까지

### 쓰기 경로

```text
샘플 앱 (OTel SDK로 메트릭·로그·트레이스 생성)
   │  OTLP/HTTP → alloy:4318
   ▼
Alloy (받아서 종류별로 나눔)
   ├─ 트레이스 → tempo:4317        (OTLP/gRPC) → Tempo  → /var/tempo   (PVC)
   ├─ 메트릭   → mimir:8080/otlp   (OTLP/HTTP) → Mimir  → /data/mimir  (PVC)
   └─ 로그     → loki:3100/otlp    (OTLP/HTTP) → Loki   → /var/loki    (PVC)
```

### 읽기 경로

```text
사용자 → Grafana 대시보드 열기
   │  패널마다 데이터 소스에 쿼리 전송
   ├─ 메트릭 패널   → mimir:8080/prometheus  (PromQL)
   ├─ 로그 패널     → loki:3100              (LogQL)
   └─ 트레이스 패널 → tempo:3200             (TraceQL)
   ▼
각 저장소가 결과를 돌려주면 Grafana가 선 그래프, 로그 목록, 표로 그려서 보여줌
```

Tempo는 받을 때(4317)와 꺼내줄 때(3200) 쓰는 포트가 달라서, 쓰기 경로와 읽기 경로가 다른 길이라는 것이 보입니다.

### 역할

| 구성 요소 | 하는 일 |
| --- | --- |
| OpenTelemetry (SDK) | 앱 안에서 메트릭·로그·트레이스를 만드는 표준 도구 |
| OTLP | 그 데이터를 주고받는 표준 프로토콜 (gRPC 또는 HTTP로 전송) |
| Alloy | 앱이 보낸 세 신호를 한곳에서 받아 종류별로 각 저장소에 나눠 보내는 수집기 |
| Loki | 로그 저장소 ("무슨 일이 있었나") |
| Tempo | 트레이스 저장소 ("요청이 어떤 단계를 얼마나 걸려 지나갔나") |
| Mimir | 메트릭(시계열) 저장소 ("얼마나 많이, 얼마나 자주") |
| Grafana | 저장소에 쿼리를 보내 결과를 화면에 보여주는 조회 도구. 데이터를 직접 저장하지 않음 |

### Trace ID 하나로 따라가기

트레이스 `1d4b07fb6b6c04e3152c08a4383afdbc`를 예로 들면,

1. 샘플 앱이 `/work`를 처리하면서 OTel SDK가 이 Trace ID를 만들고 `GET /work`, `calculate_total` 스팬을 기록했습니다.
2. OTLP로 `alloy:4318`에 보냈습니다.
3. Alloy가 트레이스라서 `tempo:4317`로 넘겼습니다.
4. Tempo가 `/var/tempo`(PVC)에 저장했습니다.
5. Grafana에서 TraceQL로 검색하자 Grafana가 `tempo:3200`에 요청했고, 목록에 이 ID가 나와 클릭하니 스팬 2개가 보였습니다.

같은 요청의 로그에도 `trace_id` 필드가 붙어 있어서, 로그 한 줄에서 해당 트레이스를 찾아갈 수도 있습니다.

---

# 4. 로컬 디스크를 S3로 바꾸면 무엇이 달라질까

지금 구성은 Pod 바로 옆에 PVC(로컬 디스크)가 붙어 있어서 네트워크를 타지 않습니다. S3로 바꾸면 Loki, Tempo, Mimir가 클러스터 밖의 저장소와 통신해야 합니다.

### 연결 방식

| 새로 필요한 것 | 내용 |
| --- | --- |
| 인증 | S3 접근 키를 Secret으로 넣거나, 클라우드라면 Pod에 IAM 역할을 붙여야 한다 |
| 네트워크 경로 | Pod → (NAT나 VPC 엔드포인트) → S3. 클러스터 밖으로 나가는 경로가 생긴다 |
| 새로운 장애 지점 | 네트워크 장애나 인증 만료가 생기면 저장과 조회가 모두 실패할 수 있다 |
| 비용 | 저장 용량뿐 아니라 요청 횟수, 외부 전송량에도 비용이 든다 |


### 성능과 리소스

| | 로컬 디스크 | S3 |
| --- | --- | --- |
| 쓰기 | 바로 디스크에 저장 | 크게 느려지지 않음. 들어온 데이터는 로컬 WAL과 메모리에 모았다가 덩어리로 묶어 올림 |
| 읽기 (최근 데이터) | 빠름 | 아직 로컬에 있는 데이터라 비슷함 |
| 읽기 (오래된 데이터, 넓은 범위) | 빠름 | 파일을 네트워크로 여러 번 가져와야 해서 느려짐 |
| 메모리 | 캐시 없이도 충분 | 느린 조회를 보완하려고 캐시가 필요해 메모리를 더 씀 |
| 디스크(PVC) | 전체 데이터를 담을 만큼 필요 | WAL 같은 임시 보관용으로만 작게 써도 됨 |
| 용량·안정성 | PVC 크기가 한계, 노드 장애에 취약 | 사실상 무제한, 복제되어 안전 |
| 확장 | PVC는 Pod 하나에만 붙음 | 여러 Pod가 같은 저장소를 공유할 수 있어 늘리기 쉬움 |

실습에서 Loki 차트의 `chunksCache`, `resultsCache`가 기본으로 메모리를 수 GB 요구해서 꺼야 했는데, 차트가 원래 S3 같은 원격 저장소와 캐시를 함께 쓰는 구성을 기본으로 가정하고 있기 때문이라고 이해했습니다.

정리하면, S3로 바꾸면 용량·안정성·확장성은 좋아지지만 외부 연결과 인증을 관리해야 하고, 넓은 범위 조회가 느려지며 이를 보완하기 위한 캐시 메모리가 더 듭니다.

---

# 5. 대시보드 지연 진단

> 평일 오전 10시, 운영팀에 Grafana의 서비스 상태 대시보드가 느리다는 제보가 들어왔습니다.

> 조회 범위를 최근 15분으로 설정하면 약 2초 안에 열립니다. 최근 24시간으로 바꾸면 일부 패널이 20초 넘게 걸립니다.
한 사용자는 요청을 보낸 뒤 해당 로그가 Grafana에 표시되기까지 약 1분이 걸렸다고 제보했습니다.
앱, Alloy, LGTM의 Pod는 모두 Ready 상태입니다.

> 제출 제보를 받은 뒤 원인 후보를 좁히기까지 어떻게 문제를 추적해 나갈지 적으세요. 두 증상 각각의 확인 순서와 확인할 지표·로그·쿼리를 적고, 관찰 결과에 따라 다음에 어느 컴포넌트를 확인할지 설명하세요.


먼저 두 증상이 서로 다른 경로의 문제일 수 있다고 봤습니다. Pod가 모두 Ready인 것은 "살아 있다"는 뜻일 뿐 "빠르다"는 뜻은 아니라서, 지표와 로그를 직접 봐야 합니다.

| 증상 | 의심하는 경로 | 이유 |
| --- | --- | --- |
| 24시간 조회 시 20초 이상 | 읽기 경로 | 15분은 2초로 빠르므로 저장 자체는 문제없고, 많이 꺼낼 때 느림 |
| 로그가 1분 늦게 보임 | 쓰기 경로 또는 화면 갱신 | 요청 처리 자체는 빠르고(트레이스상 1ms 수준), 저장되어 화면에 보이기까지가 느림 |

### 증상 1. 넓은 범위 조회가 느림

24시간은 15분보다 약 96배 많은 데이터를 읽어야 하므로 조회하는 데이터 양이 가장 유력한 원인 후보입니다. 느린 것이 일부 패널이므로, 전체 디스크보다 느린 패널부터 찾아 좁혀갑니다.

| 순서 | 확인할 곳 | 볼 것 | 결과에 따라 다음 단계 |
| --- | --- | --- | --- |
| 1 | Grafana 느린 패널의 Query inspector | 어느 데이터 소스의 어떤 쿼리가 몇 초 걸렸는지 | 느린 저장소(Mimir, Loki, Tempo)를 특정 |
| 2 | 해당 쿼리 | Loki에서 라벨 필터 없이 문자열 검색만 하는지, Mimir에서 시계열이 너무 많은 쿼리인지 | 쿼리 문제면 라벨 조건을 추가하거나 쿼리를 수정 |
| 3 | 해당 저장소의 조회 지표·로그 | Mimir 조회 요청 처리 시간(`cortex_request_duration_seconds`의 query_range), Loki 조회 로그의 처리 시간과 처리한 데이터 양 | 읽는 데이터가 과하면 조회 범위·캐시 검토 |
| 4 | 저장소 Pod의 CPU·메모리 | 조회 시 한계까지 차는지 | 리소스 부족이면 늘리거나 결과 캐시 추가 |
| 5 | 디스크 사용량, 파일 수 (S3라면 원격 저장소 응답 시간) | 데이터가 얼마나 쌓였는지, 작은 파일이 지나치게 많은지 | 보관 기간, 압축(compactor) 설정 검토 |

### 증상 2. 로그가 1분 늦게 보임

요청을 처리하는 데 걸린 시간과, 처리 후 Alloy → Loki → Grafana 화면까지 오는 시간을 구분해서 봅니다. 쓰기 경로가 막혔을 수도 있지만, 화면 갱신처럼 단순한 원인일 수도 있으므로 확인이 쉽고 흔한 것부터 봅니다.

| 순서 | 확인할 곳 | 볼 것 | 결과에 따라 다음 단계 |
| --- | --- | --- | --- |
| 1 | Grafana 대시보드 설정 | 자동 새로고침 주기가 1분인지 | 그렇다면 데이터는 정상이고 화면 갱신 주기 문제 |
| 2 | Explore에서 Loki 직접 조회 | 로그의 기록 시각과 실제로 조회된 시각 비교 | 바로 보이면 대시보드 쪽 문제, 여전히 늦으면 쓰기 경로로 |
| 3 | Alloy | 내보내기 대기열(`otelcol_exporter_queue_size`), 전송 실패(`otelcol_exporter_send_failed_*`), 로그의 재시도·429 응답 | 대기열이 쌓이면 Loki가 제때 받지 못하는 것 → Loki 확인 |
| 4 | Loki | 수신 제한(rate limit)으로 429를 돌려주는지, 수신 처리 지연 | 제한에 걸리면 limits 설정 조정 |
| 5 | 앱(OTel SDK) | 로그를 묶어 보내는 주기(샘플 앱은 1초) | 앱 쪽 배치 설정이 길면 앱 설정 수정 |

실습 중에도 저장소가 없거나 늦게 생겼을 때 Alloy가 데이터를 쌓아두고 재시도하면서 데이터가 늦게 도착하는 것을 봤습니다. 저장소가 느리거나 요청을 거절하면 Alloy 대기열이 쌓이고, 그만큼 로그가 늦게 보일 수 있습니다.

---

## 해결하지 못한 문제와 참고

- **Mimir의 out-of-order 경고 (리뷰 반영)**
  - 현상: 저장소를 설치하기 전부터 앱과 Alloy가 떠 있어서, Alloy가 못 보낸 데이터를 쌓아두었다가 다시 보냈습니다. Mimir 설치 직후 이 옛날 데이터가 늦게 도착하면서 `out-of-order samples are not allowed` 경고가 났습니다. `Partial success`로 최신 데이터는 정상 저장됐고, 거절된 것은 Mimir가 없던 시간대의 재시도분이었습니다.
  - 원인: 리뷰에서 저장소의 기본 설정 때문이라는 의견을 받아 확인해 보니, Mimir의 `out_of_order_time_window` 기본값이 `0`이라 이미 더 최근 값이 들어온 시계열에 과거 값이 오면 전부 거절하고 있었습니다. Mimir는 직접 만든 차트라 Helm 값이 아니라 Mimir 자체 기본값이 적용된 것이며, Loki와 Tempo에서는 같은 경고가 없었습니다.
  - 해결: Mimir 설정의 `limits`에 `out_of_order_time_window: 30m`을 추가해, 30분 이내로 늦게 도착한 샘플은 받도록 바꿨습니다. 허용 범위를 넓힐수록 늦은 데이터를 더 받아주지만, 그만큼 메모리를 더 쓰기 때문에 실제 재시도 지연보다 조금 넉넉한 정도로만 잡았습니다.

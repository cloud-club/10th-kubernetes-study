# 4주차 과제: LGTM으로 Kubernetes 모니터링

## 수행 범위

| 항목 | 수행 여부 |
|---|---|
| 1. Helm으로 LGTM 배포, PVC 마운트 | 수행 |
| 2. 클라이언트 데이터 전송, Grafana 대시보드 | 수행 |
| 여러 앱 트레이스 테스트 (catalog·checkout·payment) | 미수행 |
| 3. 쓰기·읽기 경로와 역할 설명 | 수행 |
| 4. 로컬 디스크 → S3 (고급) | 수행 (예상 분석) |
| 5. 대시보드 지연 진단 (고급) | 수행 (진단 계획) |

## 실습 환경

| 항목 | 버전 |
|---|---|
| 호스트 | MacBook Air M5 (arm64), Docker 런타임은 colima 0.10.3 |
| kind | v0.33.0 (노드 이미지 `kindest/node:v1.37.0`, 단일 노드 `obs`) |
| kubectl / Helm / Docker CLI | v1.37.3 / v4.3.2 / 29.10.1 |
| StorageClass | kind 기본 `standard` (local-path) |
| 네임스페이스 | `observability-client-demo` |

과제 페이지의 클라이언트 설치 블록(접힌 영역)을 가져오지 못해서, Alloy와 SDK 앱은 과제에 적힌 조건과 똑같이 맞춰 직접 작성했습니다. 조건은 `alloy:4318`로 OTLP 전송, 10초마다 `/work` 요청, 메트릭 `demo_http_requests`, 로그 `Handled GET /work`, `service.name=kind-otel-sdk`입니다. 매니페스트는 [`week4_lgtm/client.yaml`](./week4_lgtm/client.yaml)에 있습니다.

# 1. Helm으로 LGTM 배포와 디스크 마운트

## 차트 구성

과제가 요구하는 서비스 이름(`loki`, `tempo`, `mimir`)과 포트를 정확히 맞추고, 네 컴포넌트를 모두 단일 인스턴스와 로컬 파일시스템으로 두기 위해 로컬 Helm 차트를 하나 만들었습니다. 각 컴포넌트는 replicas 1인 StatefulSet이고, `volumeClaimTemplates`로 PVC를 하나씩 받습니다.

```
week4_lgtm/chart/
├── Chart.yaml
├── values.yaml              이미지 버전, 저장 경로, PVC 크기
├── dashboards/kind-otel-sdk.json
└── templates/
    ├── loki.yaml            ConfigMap + Service(3100) + StatefulSet
    ├── tempo.yaml           ConfigMap + Service(3200, 4317, 4318) + StatefulSet
    ├── mimir.yaml           ConfigMap + Service(8080) + StatefulSet (-target=all)
    └── grafana.yaml         데이터 소스·대시보드 프로비저닝 + Service(80) + StatefulSet
```

## values.yaml

```yaml
# 이미지 버전과 스토리지 설정을 한곳에 기록한다.
# storageClass: "" 이면 클러스터 기본 StorageClass(kind는 standard)를 쓴다.
storageClass: ""

# 실습 편의상 hostPath 기반 PV 권한 문제를 피하려고 root로 실행
runAsRoot: true

loki:
  image: grafana/loki:3.5.0
  port: 3100
  dataPath: /var/loki          # chunks, tsdb index, wal 이 이 아래에 저장됨
  storage: 5Gi

tempo:
  image: grafana/tempo:2.8.0
  httpPort: 3200
  otlpGrpcPort: 4317
  otlpHttpPort: 4318
  dataPath: /var/tempo         # traces(블록), wal
  storage: 5Gi

mimir:
  image: grafana/mimir:2.16.0
  port: 8080
  dataPath: /data              # blocks, tsdb, compactor, rules
  storage: 5Gi

grafana:
  image: grafana/grafana:12.0.0
  port: 3000
  dataPath: /var/lib/grafana   # grafana.db, plugins
  storage: 2Gi
  adminUser: admin
  adminPassword: admin
```

`runAsRoot: true`는 kind의 local-path(hostPath) 볼륨에서 컨테이너 기본 사용자(10001, 472)의 쓰기 권한 문제를 피하려는 실습용 설정입니다. 운영 환경이라면 `fsGroup`이나 initContainer로 권한을 맞춰야 합니다.

## 설치

```bash
kind create cluster --name obs
kubectl create ns observability-client-demo
helm upgrade --install lgtm ./chart -n observability-client-demo --wait --timeout 10m
```

```
NAME: lgtm
NAMESPACE: observability-client-demo
STATUS: deployed
REVISION: 1
```

## PVC와 마운트 경로

```
NAME                                   STATUS   CAPACITY   ACCESS MODES   STORAGECLASS
persistentvolumeclaim/data-grafana-0   Bound    2Gi        RWO            standard
persistentvolumeclaim/data-loki-0      Bound    5Gi        RWO            standard
persistentvolumeclaim/data-mimir-0     Bound    5Gi        RWO            standard
persistentvolumeclaim/data-tempo-0     Bound    5Gi        RWO            standard
```

| 컴포넌트 | 설정상 저장 경로 | PVC | Pod 마운트 경로 |
|---|---|---|---|
| Loki | `common.path_prefix: /var/loki`, chunks `/var/loki/chunks`, rules `/var/loki/rules` (TSDB 인덱스, WAL도 이 아래) | `data-loki-0` | `/var/loki` |
| Tempo | `storage.trace.local.path: /var/tempo/traces`, `wal.path: /var/tempo/wal` | `data-tempo-0` | `/var/tempo` |
| Mimir | `blocks_storage.filesystem.dir: /data/blocks`, `tsdb.dir: /data/tsdb`, compactor `/data/compactor`, rules `/data/rules` | `data-mimir-0` | `/data` |
| Grafana | `GF_PATHS_DATA=/var/lib/grafana` (grafana.db, plugins) | `data-grafana-0` | `/var/lib/grafana` |

모든 저장 경로가 PVC 마운트 경로 아래에 있으므로, Pod가 다시 떠도 데이터가 남습니다. 저장 경로는 values의 `dataPath` 하나에서 설정 파일과 `volumeMounts`에 함께 들어가게 해서 어긋나지 않게 했습니다.

## Alloy가 쓰는 Service와 포트

| 신호 | 목적지 | 프로토콜 | 차트의 Service |
|---|---|---|---|
| Trace | `tempo:4317` | OTLP/gRPC | `tempo` 포트 4317 → Tempo distributor OTLP gRPC 수신기 |
| Metric | `http://mimir:8080/otlp` | OTLP/HTTP | `mimir` 포트 8080 → `/otlp/v1/metrics` |
| Log | `http://loki:3100/otlp` | OTLP/HTTP | `loki` 포트 3100 → `/otlp/v1/logs` |

# 2. 클라이언트 데이터 전송과 Grafana 대시보드

## Alloy 설정

```alloy
// 앱 → Alloy(OTLP gRPC 4317 / HTTP 4318) → 배치 → 신호별 백엔드
otelcol.receiver.otlp "default" {
  grpc { endpoint = "0.0.0.0:4317" }
  http { endpoint = "0.0.0.0:4318" }
  output {
    metrics = [otelcol.processor.batch.default.input]
    logs    = [otelcol.processor.batch.default.input]
    traces  = [otelcol.processor.batch.default.input]
  }
}

otelcol.processor.batch "default" {
  output {
    metrics = [otelcol.exporter.otlphttp.mimir.input]
    logs    = [otelcol.exporter.otlphttp.loki.input]
    traces  = [otelcol.exporter.otlp.tempo.input]
  }
}

// Trace → tempo:4317 (OTLP/gRPC)
otelcol.exporter.otlp "tempo" {
  client {
    endpoint = "tempo:4317"
    tls { insecure = true }
  }
}

// Metric → http://mimir:8080/otlp (+ /v1/metrics)
otelcol.exporter.otlphttp "mimir" {
  client { endpoint = "http://mimir:8080/otlp" }
}

// Log → http://loki:3100/otlp (+ /v1/logs)
otelcol.exporter.otlphttp "loki" {
  client { endpoint = "http://loki:3100/otlp" }
}
```

앱은 OpenTelemetry Python SDK 1.27.0으로 세 신호를 만들고 `OTEL_EXPORTER_OTLP_ENDPOINT=http://alloy:4318`로 보냅니다. SDK의 HTTP exporter가 `/v1/traces`, `/v1/metrics`, `/v1/logs`를 붙입니다.

```
pod/alloy-64d68cb678-mrg87           condition met
pod/kind-otel-sdk-5dccf749d5-jrmvx   condition met
pod/grafana-0 / loki-0 / mimir-0 / tempo-0   condition met
```

## 대시보드

데이터 소스 3개(uid `mimir`, `loki`, `tempo`)와 대시보드는 Grafana 프로비저닝으로 차트에 넣었습니다. 대시보드 JSON은 [`week4_lgtm/chart/dashboards/kind-otel-sdk.json`](./week4_lgtm/chart/dashboards/kind-otel-sdk.json)입니다.

| 패널 | 데이터 소스 | 쿼리 |
|---|---|---|
| Metric | Mimir (Prometheus, `http://mimir:8080/prometheus`) | `demo_http_requests{job="kind-otel-sdk"}` |
| Log | Loki (`http://loki:3100`) | `{service_name="kind-otel-sdk"} \|= "Handled GET /work"` |
| Trace | Tempo (`http://tempo:3200`) | TraceQL `{resource.service.name="kind-otel-sdk"}` |

조회 범위는 Last 1 hour(2026-12-03 13:31~14:31 KST)입니다. LGTM은 13:57에 설치했고, 앱은 14:24부터 데이터를 보내서 범위 안에 들어갑니다.

![메트릭과 로그 패널](../../img/week4/이민영/dashboard_metric_log.png)

![트레이스 패널](../../img/week4/이민영/dashboard_trace.png)

- 메트릭: `demo_http_requests{job="kind-otel-sdk", method="GET", route="/work"}`가 14:24부터 10초마다 1씩 올라 14:31에 약 42가 됐습니다. OTLP의 `service.name`이 Mimir에서 `job` 라벨이 됐습니다.
- 로그: `Handled GET /work`가 10초 간격으로 찍혔습니다. OTLP 리소스 속성 `service.name`이 Loki에서 `service_name` 라벨이 됐습니다.
- 트레이스: 서비스 이름으로 검색해 Trace ID 목록이 나왔습니다.

## 트레이스 상세

Trace `a692ffa4fa8e8a7d68c8b67d1a161000`을 열었습니다. 루트 스팬은 `kind-otel-sdk: GET /work`(56.72ms, 14:25:12.670)이고 자식 스팬은 `do-work`(56.1ms)이며, 스팬은 2개입니다. 요청 처리 시간의 대부분이 `do-work`에서 쓰였다는 걸 알 수 있습니다.

![트레이스 상세](../../img/week4/이민영/trace_detail.png)

트레이스 목록에서 `client GET /work`와 `GET /work`가 서로 다른 Trace ID로 나뉜 것을 확인했습니다. 원래는 클라이언트 스팬 아래에 서버 스팬이 붙어 하나의 트레이스가 되어야 합니다. 앱이 `traceparent` 헤더를 꺼낼 때 `dict(self.headers)`를 그대로 넘겼는데, 요청 헤더 이름이 `Traceparent`로 바뀌어 대소문자가 맞지 않아 컨텍스트 전파가 끊긴 것으로 보입니다. 헤더 키를 소문자로 맞춰 꺼내면 해결될 것으로 예상하지만, 고쳐서 다시 확인하지는 않았습니다.

# 3. 수집부터 저장, 사용자 화면까지

## 쓰기 경로

```
[kind-otel-sdk Pod]  OpenTelemetry Python SDK, Resource service.name=kind-otel-sdk
  ├ Trace : TracerProvider → BatchSpanProcessor → OTLPSpanExporter   ┐
  ├ Metric: MeterProvider(Counter demo_http_requests) → 10초 주기 Reader → OTLPMetricExporter ├ POST http://alloy:4318/v1/{traces,metrics,logs}
  └ Log   : logging + LoggingHandler → BatchLogRecordProcessor → OTLPLogExporter            ┘  (OTLP/HTTP, protobuf)
                                   │
                                   ▼
[alloy Pod]  otelcol.receiver.otlp (4317 gRPC / 4318 HTTP) → otelcol.processor.batch
  ├ traces  → otelcol.exporter.otlp      → tempo:4317            (OTLP/gRPC)
  ├ metrics → otelcol.exporter.otlphttp  → http://mimir:8080/otlp/v1/metrics (OTLP/HTTP)
  └ logs    → otelcol.exporter.otlphttp  → http://loki:3100/otlp/v1/logs     (OTLP/HTTP)
                                   │
                                   ▼
[tempo-0]  distributor → ingester(메모리·WAL /var/tempo/wal) → 블록 flush /var/tempo/traces     ┐
[mimir-0]  distributor → ingester(TSDB head·WAL /data/tsdb) → 2시간 블록 업로드 /data/blocks    ├ 각자 PVC
[loki-0]   distributor → ingester(WAL) → chunks /var/loki/chunks + TSDB 인덱스 /var/loki/...  ┘
```

## 읽기 경로

```
브라우저 ─ kubectl port-forward svc/grafana 3000:80 ─► [grafana-0]
  대시보드 JSON(프로비저닝)을 읽고 시간 범위·패널별 쿼리를 만듦
  ├ Metric 패널 ─ PromQL  ─► http://mimir:8080/prometheus/api/v1/query_range
  │                           querier: ingester(최근 데이터) + store-gateway(/data/blocks) 결과 병합
  ├ Log 패널    ─ LogQL   ─► http://loki:3100/loki/api/v1/query_range
  │                           querier: 라벨 인덱스로 스트림 찾고 chunks에서 "Handled GET /work" 필터
  └ Trace 패널  ─ TraceQL ─► http://tempo:3200/api/search  → 행 클릭 시 /api/traces/<traceID>
                              querier: ingester + /var/tempo/traces 블록 검색
  ◄─ JSON 응답 → Grafana 백엔드가 data frame으로 변환 → 패널(그래프·로그·표·워터폴)로 렌더링
```

Grafana는 데이터를 저장하지 않고 쿼리를 대신 보내 주는 프록시입니다(`access: proxy`). Grafana의 PVC에는 사용자, 설정, 대시보드 같은 메타데이터만 저장됩니다.

## 컴포넌트별 역할 (Trace `a692ffa4...` 기준)

| 구성 요소 | 역할 | 이번 Trace에서 한 일 |
|---|---|---|
| OpenTelemetry SDK | 앱 안에서 트레이스·메트릭·로그를 만드는 라이브러리. 데이터 모델과 API를 표준화 | `/work` 요청에 대해 Trace ID `a692ffa4...`를 만들고 `GET /work`, `do-work` 스팬을 기록. 같은 요청에서 카운터를 1 올리고 로그를 남김 |
| OTLP | 세 신호를 공통으로 실어 나르는 전송 프로토콜(gRPC/HTTP + protobuf) | 스팬 2개를 묶어 `alloy:4318/v1/traces`로 전송 |
| Alloy | 수집기. 받고, 묶고(batch), 신호 종류별로 백엔드에 라우팅. 앱은 백엔드 주소를 몰라도 됨 | traces 파이프라인으로 받아 `tempo:4317`에 gRPC로 전달 |
| Tempo | 트레이스 저장소. Trace ID로 조회하고 TraceQL로 검색 | 스팬을 WAL에 쓰고 블록으로 `/var/tempo/traces`에 저장. Grafana 검색과 ID 조회에 응답 |
| Mimir | 메트릭(시계열) 저장소. PromQL 조회 | 같은 시간의 `demo_http_requests` 값 저장 |
| Loki | 로그 저장소. 라벨로 인덱싱하고 본문은 압축 chunk로 저장 | 같은 요청의 `Handled GET /work` 로그 저장. 로그에 trace_id가 구조화 메타데이터로 붙음 |
| Grafana | 조회와 시각화. 데이터 소스별 쿼리 언어로 질의 | 트레이스 패널에서 ID를 눌러 Tempo에 `/api/traces/a692ffa4...`를 요청하고 워터폴로 표시 |

# 4. 로컬 디스크를 S3로 바꾸면 (고급)

아래는 실습하지 않고 구조를 바탕으로 예상한 내용입니다.

| 관점 | 로컬 디스크(PVC) | S3(오브젝트 스토리지) |
|---|---|---|
| 쓰기 | 블록·chunk flush가 로컬 쓰기라 빠름 | 최근 데이터는 여전히 ingester 메모리와 로컬 WAL에 쓰고, 완성된 블록과 chunk만 S3에 업로드. 앱 기준 수집 지연은 거의 그대로지만 업로드 대역폭과 PUT 요청 비용이 생김 |
| 최근 데이터 조회 | ingester에서 응답 | 같음 (ingester 메모리) |
| 오래된 데이터 조회 | 로컬 파일 읽기라 지연이 작음 | 객체 GET마다 수십 ms 지연. 긴 시간 범위일수록 객체를 많이 읽어 느려짐. 그래서 캐시가 중요해짐 (Mimir store-gateway 인덱스 헤더·chunk 캐시, Loki chunk·결과 캐시, Tempo 블룸 필터·캐시) |
| 리소스 | 디스크 용량이 데이터 양만큼 필요. CPU·메모리는 작음 | 영구 디스크는 WAL과 캐시 정도로 줄어듦. 대신 캐시(memcached 등) 메모리와 네트워크 사용, 다운로드한 인덱스를 위한 store-gateway·compactor 로컬 디스크가 늘어남 |
| 확장성·내구성 | PVC가 노드 하나에 묶임(RWO). 단일 인스턴스라 Pod·노드가 죽으면 그동안 읽기·쓰기 불가 | 저장소가 공유되어 querier·ingester를 여러 개로 늘리기 쉬움. 내구성과 용량 걱정이 거의 없고 보존 기간을 길게 잡기 쉬움 |
| 비용 | 용량을 미리 잡아야 함 | 저장 비용이 싸고 쓴 만큼만. 요청 수(GET/PUT) 비용이 추가됨 |

정리하면, 최근 15분 같은 짧은 조회는 차이가 거의 없고, 긴 범위 조회는 캐시가 없으면 느려집니다. 대신 용량과 확장의 제약이 사라집니다.

# 5. 대시보드 지연 진단 (고급)

이것도 실제로 재현하지는 않았고 진단 순서를 정리했습니다. 두 증상은 원인 위치가 다릅니다. 24시간 조회가 느린 건 **읽기 경로**, 로그가 1분 늦게 보이는 건 **쓰기 경로**의 문제로 보고 나눠서 추적합니다.

## 증상 A: 15분은 2초, 24시간은 20초 이상

1. **어느 패널이 느린지 찾기.** 패널별 Query inspector(Stats 탭)에서 쿼리 시간, 응답 크기, 시리즈·로그 줄 수를 봅니다. 느린 패널의 데이터 소스가 Mimir인지 Loki인지 Tempo인지로 다음 단계를 고릅니다.
2. **Grafana 문제인지 백엔드 문제인지 가르기.** 같은 쿼리를 백엔드 API에 직접 보내(`curl .../query_range`) 시간을 잽니다. 직접 호출도 느리면 백엔드, 빠르면 Grafana 쪽(동시 패널 수, 데이터 소스 타임아웃, 브라우저 렌더링)입니다.
3. **쿼리 자체 보기.** 24시간인데 step이 너무 작거나(포인트 수 폭증), 라벨 필터 없이 넓은 범위를 긁는 `{service_name=~".+"}` 같은 쿼리, 카디널리티가 큰 `by (...)`가 있는지 봅니다. Loki는 라인 필터만 있는 쿼리가 24시간 chunk를 전부 읽게 만듭니다.
4. **백엔드 지표.** Mimir는 `cortex_request_duration_seconds{route=~".*query_range"}`, `cortex_querier_storegateway_*`, store-gateway가 읽는 블록 수. Loki는 querier 로그의 `metrics.go` 줄(`duration`, `total_bytes`, `queue_time`), `loki_request_duration_seconds`. Tempo는 `tempo_request_duration_seconds`, 검색한 블록 수.
5. **판단.** 처리 바이트·블록 수가 큰데 CPU가 놀면 디스크 I/O(PVC 성능) 쪽, CPU·메모리가 꽉 차면 querier 자원 부족, `queue_time`이 길면 동시 쿼리 제한입니다. 대응은 순서대로 쿼리 개선(라벨 좁히기, step 키우기), 결과·chunk 캐시 추가, 쿼리 분할(Loki `split_queries_by_interval`, Mimir query-frontend), querier 수평 확장입니다.

## 증상 B: 요청 후 로그가 Grafana에 보이기까지 약 1분

1. **어디서 늦는지 시간 비교.** 같은 요청의 앱 stdout 시간(`kubectl logs`), 로그의 타임스탬프, Loki에서 처음 조회되는 시각을 비교합니다. 로그가 보이긴 하는데 타임스탬프가 맞으면 수집 지연이고, 타임스탬프 자체가 1분 밀려 있으면 시계나 타임스탬프 처리 문제입니다.
2. **앱(SDK) 쪽.** `BatchLogRecordProcessor`의 `schedule_delay_millis`(기본 5초), export 실패와 재시도 로그를 봅니다.
3. **Alloy 쪽.** Alloy UI(12345)나 `/metrics`에서 `otelcol_receiver_accepted_log_records`, `otelcol_exporter_sent_log_records`, `otelcol_exporter_send_failed_log_records`, `otelcol_exporter_queue_size`를 봅니다. 큐가 쌓이거나 실패·재시도가 있으면 Loki로의 전송이 막힌 것이고, batch processor의 `timeout`이 길게 잡혀 있지 않은지도 확인합니다.
4. **Loki 쓰기 쪽.** distributor·ingester 로그에서 `429`(rate limit), `entry too far behind`/`out of order`, 지연을 봅니다. `loki_distributor_bytes_received_total`, ingester 메모리와 WAL 디스크 사용량을 봅니다.
5. **조회 쪽.** 쓰기에 문제가 없는데 늦게 보이면 Grafana 대시보드 `refresh` 주기(예: 1m)나 Loki 쿼리 결과 캐시가 최근 구간을 캐시하고 있는지(`max_cache_freshness_per_query`)를 확인합니다. 1분이라는 숫자는 대시보드 자동 새로고침 주기와 맞아떨어질 가능성이 커서 가장 먼저 의심할 만합니다.

정리하면, 패널·쿼리 → 백엔드 직접 호출 → 백엔드 지표 순서로 좁히고, 로그 지연은 앱 → Alloy → Loki → 조회 순으로 시간을 대조해서 막힌 구간을 찾습니다.

# 하지 못한 것

- 과제가 제공한 클라이언트 YAML을 가져오지 못해, 같은 조건으로 직접 만든 Alloy·SDK 앱을 썼습니다.
- 여러 앱 트레이스 테스트(catalog·checkout·payment, `PASS 6 traces from 3 apps`)는 제공 블록이 없어 하지 못했습니다.
- 클라이언트 스팬과 서버 스팬이 다른 Trace ID로 나뉘는 컨텍스트 전파 문제를 찾았지만 고치지는 않았습니다.
- 4·5번은 실습 없이 예상과 진단 계획만 정리했습니다.

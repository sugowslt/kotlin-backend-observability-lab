# Observability Lab

Spring Actuator·Prometheus·Grafana로 요청을 추적하고, 경보가 언제 울리고 언제 해제되는지 확인한 로컬 관측 실습입니다.

[로컬 실행](#실행-방법) · [테스트](#테스트) · [프로젝트 둘러보기](viewer.html)

| 보고 싶은 것 | 확인하는 곳 |
| --- | --- |
| 실패한 요청의 경로 | `X-Trace-Id`와 구조화 로그 |
| 응답 지연과 오류 추이 | Prometheus 지표와 Grafana 대시보드 |
| 경보가 평상시에도 울리는지 | 드릴과 정상 요청을 `traffic_type`으로 분리해 비교 |

> 로컬 드릴에서는 지연을 발생시켜 경보를 확인하고, 트래픽을 정상으로 돌린 뒤 기준선으로 복귀하는지 확인합니다.

## 무엇을 해결했나

- `X-Trace-Id` 기반 요청 추적
- 구조화 로그 + 표준 에러 응답
- Prometheus 수집 + Grafana 대시보드 자동 프로비저닝
- alert rule 설정 및 반복 드릴
- `X-Traffic-Type` 기반 `traffic_type` 라벨 분리
- 정상 구간 false positive 점검: 0건

드릴 트래픽이 운영 지표를 오염시키면 알림 튜닝 자체가 의미가 없어진다고 생각해서, traffic 분리부터 먼저 적용했어요.

## 기술 스택

- Kotlin + Spring Boot
- Spring Actuator, Micrometer
- Prometheus, Grafana
- Docker Compose
- GitHub Actions(CI)

## 실행 방법

### 앱 실행

```bash
cd app
./gradlew bootRun
```

확인:
- Health: `http://localhost:8080/actuator/health`
- Metrics: `http://localhost:8080/actuator/prometheus`

### 관측 스택 실행

```bash
docker compose up -d
```

확인:
- Prometheus: `http://localhost:19090`
- Grafana: `http://localhost:13000` (`admin/admin`)

Grafana에는 Prometheus 데이터소스와 `Backend Observability` 대시보드가 자동으로 등록됩니다.

### 테스트

```bash
cd app
./gradlew test
```

## clone만 해도 바로 보기

루트에 `viewer.html`을 넣어뒀어요. clone만 해도 브라우저로 바로 열 수 있습니다.

```bash
git clone git@github.com:sugowslt/kotlin-backend-observability-lab.git
open kotlin-backend-observability-lab/viewer.html
```

## 트러블슈팅

- Prometheus rules 미노출: compose 볼륨 마운트가 누락되어서 추가했어요.
- histogram 미노출로 p95 query 실패: `http.server.requests` 히스토그램을 활성화하고 `histogram_quantile` 기반 p95로 변경했습니다.
- 반복 드릴에서 TTD 0초 왜곡: 이전 run 윈도우 잔존 문제로, cooldown + baseline recovery 체크를 추가했어요.
- drill 트래픽이 운영 경보 오염: `X-Traffic-Type`, `traffic_type` 라벨을 도입해서 해결했습니다.

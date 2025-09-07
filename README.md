# Prometheus + Grafana Monitoring Stack

Docker Compose 기반의 모니터링 스택으로 Prometheus와 Grafana를 사용하여 Spring Boot 애플리케이션을 모니터링합니다.

## 🚀 구성 요소

- **Prometheus**: 메트릭 수집 및 저장
- **Grafana**: 메트릭 시각화 대시보드
- **Target**: Spring Boot 애플리케이션 (localhost:8080)

## 📋 사전 준비

- Docker 및 Docker Compose 설치
- Spring Boot 애플리케이션이 8080 포트에서 실행 중
- Spring Boot Actuator가 활성화되어 `/actuator/metrics` 엔드포인트 제공

### Spring Boot 설정

Spring Boot 프로젝트에 다음 의존성을 추가하세요:

```gradle
dependencies {
    implementation 'org.springframework.boot:spring-boot-starter-actuator'
    implementation 'io.micrometer:micrometer-registry-prometheus'
}
```

`application.yml` 설정:

```yaml
management:
  endpoints:
    web:
      exposure:
        include: health,info,metrics,prometheus
  endpoint:
    metrics:
      enabled: true
    prometheus:
      enabled: true
```

## 🏃‍♂️ 실행 방법

### 1. 모니터링 스택 시작

```bash
docker-compose up -d
```

### 2. 서비스 확인

- **Prometheus**: http://localhost:9090
- **Grafana**: http://localhost:3000

### 3. Grafana 초기 설정

1. Grafana에 로그인 (기본 계정: admin/admin)
2. 데이터 소스 추가:
   - Type: Prometheus
   - URL: http://prometheus:9090
3. 대시보드 생성 또는 템플릿 import

## 📁 프로젝트 구조

```
prometheus-grafana/
├── docker-compose.yaml          # Docker Compose 설정
├── prometheus/
│   └── prometheus.yaml         # Prometheus 설정
├── .gitignore
└── README.md
```

## ⚙️ 설정 설명

### Prometheus 설정 (`prometheus/prometheus.yaml`)

```yaml
global:
  scrape_interval: 10s          # 10초마다 메트릭 수집
  evaluation_interval: 10s

scrape_configs:
  - job_name: 'spring-server'
    metrics_path: /actuator/metrics
    static_configs:
      - targets: ['host.docker.internal:8080']
```

- `scrape_interval`: 메트릭 수집 주기
- `job_name`: 모니터링 대상 이름
- `targets`: 모니터링할 애플리케이션 주소

### Docker Compose 설정

- **Prometheus**: 9090 포트로 노출
- **Grafana**: 3000 포트로 노출
- 볼륨 마운트를 통해 Prometheus 설정 파일 연결

## 📊 모니터링 메트릭

Spring Boot Actuator를 통해 수집할 수 있는 주요 메트릭:

- **시스템 메트릭**: CPU 사용률, 메모리 사용량
- **JVM 메트릭**: 힙 메모리, GC 횟수
- **HTTP 메트릭**: 요청 수, 응답 시간
- **커스텀 메트릭**: 애플리케이션별 비즈니스 메트릭

## 🛠️ 유용한 명령어

### Docker Compose 관리

```bash
# 서비스 시작
docker-compose up -d

# 서비스 중지
docker-compose down

# 로그 확인
docker-compose logs -f [service-name]

# 서비스 재시작
docker-compose restart [service-name]
```

### 상태 확인

```bash
# 컨테이너 상태 확인
docker-compose ps

# Prometheus 타겟 상태 확인
curl http://localhost:9090/api/v1/targets
```

## 🔧 트러블슈팅

### 일반적인 문제들

1. **Spring Boot 애플리케이션 연결 실패**
   - Spring Boot가 8080 포트에서 실행 중인지 확인
   - `/actuator/metrics` 엔드포인트가 활성화되어 있는지 확인

2. **Docker 컨테이너 네트워크 문제**
   - `host.docker.internal`이 정상 작동하는지 확인 (Windows/macOS)
   - Linux 환경에서는 `host.docker.internal` 대신 `localhost` 또는 호스트 IP 사용

3. **Grafana 데이터 소스 연결 실패**
   - Prometheus URL을 `http://prometheus:9090`으로 설정했는지 확인
   - Docker 네트워크 내에서의 서비스 이름 사용

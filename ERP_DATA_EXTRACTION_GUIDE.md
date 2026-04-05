# ERP 데이터 추출 및 분석 웹앱 구축 가이드

## 1. 아키텍처 개요

```
┌─────────────────────────────────────────────────────────────────┐
│  사내 네트워크 (보안 IP 대역)                                       │
│                                                                 │
│  ┌───────────┐     ┌──────────────────┐     ┌───────────────┐  │
│  │   ERP     │────▶│  데이터 수집 Agent │────▶│  내부 DB/저장소 │  │
│  │  시스템    │     │  (사내 서버 상주)   │     │  (Staging)    │  │
│  └───────────┘     └──────────────────┘     └──────┬────────┘  │
│                                                     │           │
└─────────────────────────────────────────────────────┼───────────┘
                                                      │ 보안 터널/API
                                                      ▼
                                              ┌───────────────┐
                                              │  분석 웹앱     │
                                              │  (Dashboard)  │
                                              └───────────────┘
```

핵심 원칙: **ERP 접근은 사내 네트워크에서만**, 분석/시각화는 분리된 계층에서 수행

---

## 2. 전략별 비교

| 전략 | 설명 | 적합한 경우 |
|------|------|------------|
| **A. 사내 서버 올인원** | 수집 + DB + 웹앱 모두 사내 서버 | 소규모, 빠른 구축, 외부 접근 불필요 |
| **B. 수집 Agent + 외부 웹앱** | 수집만 사내, 웹앱은 클라우드 | 외부/모바일 접근 필요, 확장성 중요 |
| **C. 수집 Agent + 데이터 동기화** | 사내 수집 후 클라우드 DB로 동기화 | 대용량 데이터, 복잡한 분석 |

---

## 3. 권장 아키텍처 (전략 B 기준 상세)

### 3-1. 데이터 수집 Agent (사내 서버 상주)

사내 보안 IP 대역의 서버에 상주하며 ERP 데이터를 주기적으로 추출합니다.

```
사내 서버에 배포
├── collector/
│   ├── erp_client.py         # ERP 연동 (API, DB 직접 연결, 또는 스크래핑)
│   ├── scheduler.py          # 주기적 실행 (APScheduler / cron)
│   ├── transformer.py        # 데이터 정제/변환
│   └── uploader.py           # 외부 DB/API로 전송
├── config.yaml               # ERP 접속 정보, 스케줄 설정
└── Dockerfile
```

**ERP 연동 방식 (우선순위):**

| 순위 | 방식 | 장점 | 주의점 |
|------|------|------|--------|
| 1 | ERP 제공 API (REST/SOAP) | 안정적, 공식 지원 | API 키/인증 관리 |
| 2 | DB 직접 연결 (ODBC/JDBC) | 유연한 쿼리 | DBA 협조 필요, 읽기 전용 계정 사용 |
| 3 | 파일 내보내기 (CSV/Excel) | ERP 수정 불필요 | 자동화 어려움, FTP/공유폴더 모니터링 |
| 4 | 화면 스크래핑 (RPA) | 최후의 수단 | 불안정, ERP UI 변경 시 깨짐 |

**스케줄러 예시:**

```python
# scheduler.py
from apscheduler.schedulers.blocking import BlockingScheduler
from collector.erp_client import extract_data
from collector.transformer import transform
from collector.uploader import upload

scheduler = BlockingScheduler()

@scheduler.scheduled_job('cron', hour='6,12,18')  # 하루 3회
def collect_and_sync():
    raw_data = extract_data(query="SELECT * FROM sales WHERE date = TODAY()")
    cleaned = transform(raw_data)
    upload(cleaned, target="staging_db")

scheduler.start()
```

### 3-2. 데이터 저장소 (Staging DB)

```yaml
# 소규모 (월 수만 건 이하)
option_1: SQLite / PostgreSQL (사내 서버)

# 중규모 (월 수십만 건)
option_2: PostgreSQL (클라우드) + 보안 터널

# 대규모 (월 수백만 건 이상)
option_3: BigQuery / Snowflake + 배치 업로드
```

**사내 → 외부 DB 전송 시 보안:**
- VPN 또는 SSH 터널을 통한 암호화 전송
- IP 화이트리스트 설정
- 민감 데이터는 마스킹/익명화 후 전송
- 전송 데이터 범위를 최소한으로 제한

### 3-3. 분석 웹앱 (Dashboard)

```
webapp/
├── backend/
│   ├── app.py                # FastAPI / Flask
│   ├── api/
│   │   ├── sales.py          # 매출 분석 API
│   │   ├── inventory.py      # 재고 분석 API
│   │   └── reports.py        # 리포트 생성
│   ├── services/
│   │   ├── analytics.py      # 분석 로직 (pandas, numpy)
│   │   └── alerts.py         # 이상치 탐지, 알림
│   └── models/
│       └── schemas.py        # 데이터 모델
├── frontend/
│   ├── src/
│   │   ├── pages/
│   │   │   ├── Dashboard.tsx  # 메인 대시보드
│   │   │   ├── Reports.tsx    # 리포트 페이지
│   │   │   └── Settings.tsx   # 설정
│   │   └── components/
│   │       ├── Chart.tsx      # 차트 컴포넌트
│   │       └── DataTable.tsx  # 데이터 테이블
│   └── package.json
└── docker-compose.yaml
```

**기술 스택 권장:**

| 계층 | 권장 기술 | 이유 |
|------|----------|------|
| Backend | FastAPI (Python) | ERP 연동/데이터 처리와 언어 통일, 비동기 지원 |
| Frontend | React + Recharts 또는 Streamlit | Streamlit은 빠른 프로토타이핑, React는 커스텀 UI |
| DB | PostgreSQL | 범용적, 분석 쿼리 성능 우수 |
| 스케줄러 | APScheduler 또는 Airflow | 소규모는 APScheduler, 복잡한 파이프라인은 Airflow |
| 배포 | Docker Compose | 재현 가능한 환경 |

---

## 4. 보안 체크리스트

```
[ ] ERP 접속 계정은 읽기 전용(Read-Only) 권한만 부여
[ ] ERP 접속 정보는 환경변수 또는 시크릿 매니저에 저장 (코드에 하드코딩 금지)
[ ] 사내 → 외부 전송 시 TLS/SSH 터널 사용
[ ] 민감 데이터(개인정보, 급여 등)는 마스킹 후 전송
[ ] 웹앱 접근 시 인증/인가 적용 (SSO 연동 권장)
[ ] 수집 로그 기록 및 감사 추적(audit trail) 구현
[ ] 데이터 보관 주기 정책 수립 (예: 원본 90일 보관 후 삭제)
[ ] 사내 보안팀 사전 검토 및 승인
```

---

## 5. 단계별 구현 로드맵

### Phase 1: PoC (1~2주)
```
목표: ERP에서 데이터 1개 테이블 추출 → 간단한 시각화 확인

1. ERP 연동 방식 확정 (API? DB? 파일?)
2. 사내 서버에 Python 수집 스크립트 작성
3. 수동 실행으로 데이터 추출 테스트
4. Streamlit으로 간단한 대시보드 프로토타입
```

### Phase 2: 자동화 (1~2주)
```
목표: 주기적 자동 수집 + 안정적 저장

1. 스케줄러 적용 (cron 또는 APScheduler)
2. PostgreSQL에 정제된 데이터 적재
3. 에러 처리 및 재시도 로직 추가
4. 수집 실패 시 슬랙/이메일 알림
```

### Phase 3: 웹앱 구축 (2~4주)
```
목표: 실사용 가능한 분석 대시보드

1. FastAPI 백엔드 API 구현
2. React 프론트엔드 (또는 Streamlit 고도화)
3. 인증/인가 적용
4. Docker Compose로 패키징
```

### Phase 4: 운영 안정화 (지속)
```
목표: 모니터링, 확장, 유지보수

1. 헬스체크 및 모니터링 (Prometheus + Grafana)
2. 데이터 파이프라인 모니터링
3. 사용자 피드백 반영하여 분석 항목 추가
4. 데이터 보관/삭제 정책 자동화
```

---

## 6. 빠른 시작: 최소 구성 예시

가장 빠르게 동작하는 최소 구성(사내 서버 올인원):

```yaml
# docker-compose.yaml
services:
  db:
    image: postgres:16
    environment:
      POSTGRES_DB: erp_analytics
      POSTGRES_USER: app
      POSTGRES_PASSWORD: ${DB_PASSWORD}
    volumes:
      - pgdata:/var/lib/postgresql/data

  collector:
    build: ./collector
    environment:
      ERP_HOST: ${ERP_HOST}
      ERP_USER: ${ERP_USER}
      ERP_PASSWORD: ${ERP_PASSWORD}
      DATABASE_URL: postgresql://app:${DB_PASSWORD}@db:5432/erp_analytics
    depends_on:
      - db

  webapp:
    build: ./webapp
    ports:
      - "8501:8501"
    environment:
      DATABASE_URL: postgresql://app:${DB_PASSWORD}@db:5432/erp_analytics
    depends_on:
      - db

volumes:
  pgdata:
```

```bash
# .env (git에 포함하지 않음)
ERP_HOST=10.0.1.100
ERP_USER=readonly_user
ERP_PASSWORD=secure_password
DB_PASSWORD=another_secure_password
```

---

## 7. 의사결정 플로우차트

```
ERP에 API가 있는가?
├── Yes → API 클라이언트 구현
└── No
    ├── DB 직접 접근 가능한가?
    │   ├── Yes → ODBC/JDBC 연결 (읽기 전용 계정)
    │   └── No
    │       ├── 파일 내보내기 가능한가?
    │       │   ├── Yes → 공유폴더 모니터링 + 파싱
    │       │   └── No → RPA 스크래핑 (최후의 수단)

외부 접근이 필요한가?
├── Yes → 전략 B (수집 Agent + 클라우드 웹앱)
└── No → 전략 A (사내 올인원)

데이터 규모는?
├── 소규모 → SQLite 또는 단일 PostgreSQL
├── 중규모 → PostgreSQL (복제 또는 클라우드)
└── 대규모 → 데이터 웨어하우스 (BigQuery, Snowflake)
```

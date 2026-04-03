# 프로젝트 분석 문서

## 1. 프로젝트 개요

Udemy 무료/할인 강의 쿠폰을 8개의 쿠폰 사이트에서 자동으로 수집하여 하나의 웹 인터페이스에서 탐색할 수 있게 해주는 풀스택 웹 애플리케이션이다.
Python 스크래퍼가 15분마다 쿠폰 사이트를 크롤링하고 Udemy 강의 메타데이터(평점, 썸네일, 카테고리 등)를 보강하여 PostgreSQL에 저장하며, Next.js 프론트엔드에서 검색·필터·즐겨찾기 기능과 함께 강의 목록을 제공한다.

---

## 2. 디렉토리 구조와 각 폴더 역할

```
Discounted-Udemy-Course-Enroller/
│
├── base.py                        # 핵심 스크래핑 엔진 (Scraper, Course 클래스)
├── docker-compose.yml             # 4개 서비스 오케스트레이션 (db, redis, backend, frontend)
├── verify_cors.sh                 # CORS 설정 검증 스크립트
│
├── web_backend/                   # FastAPI 백엔드
│   ├── main.py                    # FastAPI 앱, REST 엔드포인트, 스케줄러 등록
│   ├── scraper_wrapper.py         # base.py와 FastAPI 사이의 파이프라인 브릿지
│   ├── models.py                  # SQLAlchemy ORM 모델 (courses 테이블)
│   ├── database.py                # DB 연결 설정, 세션 팩토리
│   ├── schemas.py                 # Pydantic 요청/응답 스키마
│   ├── requirements.txt           # Python 의존성
│   └── Dockerfile                 # 백엔드 컨테이너 빌드
│
└── web_frontend/                  # Next.js 16 프론트엔드
    ├── app/                       # Next.js App Router
    │   ├── page.tsx               # 홈(/) — SSR로 강의 목록 렌더링
    │   ├── admin/page.tsx         # 어드민(/admin) — 실시간 로그 뷰어
    │   ├── layout.tsx             # 루트 레이아웃
    │   └── loading.tsx            # 로딩 스켈레톤
    ├── components/                # React 컴포넌트
    │   ├── CourseCard.tsx         # 개별 강의 카드 (썸네일, 평점, 쿠폰 등)
    │   ├── CourseGrid.tsx         # 강의 그리드 (검색, 필터, 페이지네이션)
    │   └── ScrapeButton.tsx       # 수동 스크래핑 트리거 버튼
    ├── lib/
    │   ├── api.ts                 # 백엔드 API 클라이언트 함수
    │   └── logger.ts              # JSON 로깅 유틸리티
    ├── types/index.ts             # TypeScript 타입 정의
    ├── next.config.ts             # Next.js 설정 (API 프록시 리라이트)
    └── Dockerfile                 # 프론트엔드 컨테이너 빌드 (멀티스테이지)
```

---

## 3. 핵심 파일 5개와 역할

| 순위 | 파일 | 역할 |
|------|------|------|
| 1 | `base.py` | 8개 쿠폰 사이트 멀티스레드 스크래핑 + Udemy 메타데이터 파싱 + Redis 락/로깅 |
| 2 | `web_backend/main.py` | FastAPI 앱 진입점, 모든 REST 엔드포인트 정의, APScheduler로 15분 주기 스크래핑 등록 |
| 3 | `web_backend/scraper_wrapper.py` | `Scraper` 실행 → cloudscraper로 Udemy 보강 → dict 변환, base.py와 FastAPI 사이 파이프라인 조율 |
| 4 | `web_backend/models.py` | `courses` 테이블 ORM 모델 (15개 컬럼, URL 유니크 제약, 주요 컬럼 인덱스) |
| 5 | `web_frontend/components/CourseGrid.tsx` | 검색(디바운스 500ms), 카테고리·무료·즐겨찾기 필터, 페이지네이션, URL 파라미터 동기화 등 사용자 인터랙션 전체 처리 |

---

## 4. 주요 코드 흐름

### 4-1. 스크래핑 파이프라인 (자동 15분 / 수동 POST /scrape)

```
[APScheduler 15분] 또는 [POST /scrape]
        │
        ▼
main.py: scrape_job(db)
        │
        ▼
scraper_wrapper.py: get_all_courses()
    │
    ├─ 1단계: Scraper 초기화
    │       Scraper(site_to_scrape=[8개 사이트])
    │       └─ 사이트별 동적 속성 40개 초기화
    │           (rd_data, rd_done, rd_progress ...)
    │
    ├─ 2단계: get_scraped_courses(target=thread_starter)
    │       ├─ Thread × 8개 병렬 시작 (0.2초 간격)
    │       │   ├─ scraper.rd()   → Real Discount API (JSON, 500개)
    │       │   ├─ scraper.cxyz() → Courson POST API (30개씩 10페이지)
    │       │   ├─ scraper.du()   → Discudemy HTML 2단계 스크래핑
    │       │   ├─ scraper.uf()   → Udemy Freebies HTML 스크래핑
    │       │   ├─ scraper.idc()  → IDownloadCoupons WP REST API
    │       │   ├─ scraper.en()   → E-next HTML 스크래핑
    │       │   ├─ scraper.cj()   → Course Joiner WP REST API
    │       │   └─ scraper.cv()   → Course Vania AJAX (nonce 기반)
    │       │
    │       │   [각 메서드 내부]
    │       │   fetch_page() → parse_html() → 링크 추출
    │       │   cleanup_link() → Udemy URL 정규화
    │       │   append_to_list() → Course 객체 생성
    │       │       └─ normalize_link() → set_slug() → extract_coupon_code()
    │       │
    │       ├─ 모든 Thread join (완료 대기)
    │       ├─ Redis Lock 획득 ("scraper_lock", 600초)
    │       ├─ 8개 사이트 데이터 set 병합 (URL 기준 중복 제거)
    │       └─ Redis Lock 해제
    │
    ├─ 3단계: Udemy 메타데이터 보강
    │       ThreadPoolExecutor(max_workers=3)
    │       └─ 각 Course URL에 cloudscraper GET (1초 간격)
    │           └─ set_udemy_metadata(soup)
    │               ├─ og:image         → thumbnail_url
    │               ├─ og:description   → description
    │               └─ ld+json (Course) → rating, total_reviews, category
    │
    └─ 4단계: Course 객체 → dict 변환 후 반환
            (is_free: 쿠폰 있으면 True로 간주)

        │
        ▼
main.py: scrape_job() — DB Upsert
    ├─ URL 또는 title 기준으로 기존 레코드 조회
    ├─ 존재 시: UPDATE (전 필드 갱신)
    └─ 없을 시: INSERT (new_course)
    ▼
db.commit()
```

### 4-2. 강의 조회 파이프라인

```
사용자 브라우저 → localhost:3000
        │
        ▼ (SSR)
app/page.tsx: fetchCourses(params)
        │  (Docker 내부: INTERNAL_API_URL=http://backend:8000)
        ▼
GET /courses?page=1&search=...&category=...&show_free_only=true
        │
        ▼
main.py: read_courses()
    ├─ title ILIKE %search%
    ├─ category == category
    ├─ is_free == True (옵션)
    ├─ is_subscribed == True (옵션)
    ├─ ORDER BY created_at DESC, id DESC
    └─ OFFSET / LIMIT 페이지네이션
        │
        ▼
CourseList { count, page, limit, courses[] }
        │
        ▼
CourseGrid → CourseCard × N 렌더링
```

### 4-3. get_scraped_courses() 호출 체인

```
경로 1 (자동)
  APScheduler (15분 interval)
    └─ scheduled_scrape()          main.py:93
         └─ scrape_job(db)         main.py:96
              └─ get_all_courses() scraper_wrapper.py:49
                   └─ scraper.get_scraped_courses()  base.py:327

경로 2 (수동)
  POST /scrape
    └─ trigger_scrape()            main.py:251
         └─ background_tasks.add_task(scrape_job, db)
              └─ get_all_courses() scraper_wrapper.py:49
                   └─ scraper.get_scraped_courses()  base.py:327

경로 3 (직접 실행)
  python scraper_wrapper.py
    └─ __main__                    scraper_wrapper.py:118
         └─ get_all_courses()
              └─ scraper.get_scraped_courses()  base.py:327
```

---

## 5. 개발 시작하기

### 사전 요구사항

- Docker Desktop
- Docker Compose v2
- (로컬 개발 시) Python 3.12+, Node.js 20+

---

### 설치 및 실행 (Docker — 권장)

```bash
# 1. 저장소 클론
git clone https://github.com/techtanic/Discounted-Udemy-Course-Enroller.git
cd Discounted-Udemy-Course-Enroller

# 2. 전체 서비스 빌드 및 실행
docker-compose up --build -d

# 3. 서비스 상태 확인
docker-compose ps

# 4. 로그 확인
docker-compose logs -f backend
docker-compose logs -f frontend
```

| 서비스 | 주소 |
|--------|------|
| 웹 프론트엔드 | http://localhost:3000 |
| API 문서 (Swagger) | http://localhost:8000/docs |
| 어드민 대시보드 | http://localhost:3000/admin |
| PostgreSQL | localhost:5432 |
| Redis | localhost:6379 |

---

### 로컬 개발 (백엔드)

```bash
cd web_backend

# 가상환경 생성 및 활성화
python -m venv .venv
source .venv/bin/activate       # Windows: .venv\Scripts\activate

# 의존성 설치
pip install -r requirements.txt

# 환경변수 설정
export DATABASE_URL=postgresql://user:password@localhost:5432/duce_db
export REDIS_URL=redis://localhost:6379/0

# 서버 실행
uvicorn web_backend.main:app --reload --host 0.0.0.0 --port 8000
```

---

### 로컬 개발 (프론트엔드)

```bash
cd web_frontend

# 의존성 설치
npm install

# 환경변수 설정 (.env.local)
echo "NEXT_PUBLIC_API_URL=http://localhost:8000" > .env.local

# 개발 서버 실행
npm run dev
```

---

### 주요 API 테스트

```bash
# 헬스 체크
curl http://localhost:8000/

# 강의 목록 조회
curl "http://localhost:8000/courses?page=1&limit=5"

# 검색 + 필터
curl "http://localhost:8000/courses?search=python&category=Development&show_free_only=true"

# 수동 스크래핑 트리거
curl -X POST http://localhost:8000/scrape

# 스크래퍼 실행 상태 확인
curl http://localhost:8000/admin/status

# 최근 로그 조회
curl "http://localhost:8000/admin/logs?limit=50"

# 즐겨찾기 토글
curl -X PUT http://localhost:8000/courses/1/subscribe
```

---

### 스크래퍼 단독 테스트

```bash
# scraper_wrapper.py를 직접 실행해 스크래핑 결과 확인
cd /path/to/project
python web_backend/scraper_wrapper.py
# → Found N courses 출력
```

---

### 서비스 종료

```bash
docker-compose down          # 컨테이너만 종료 (데이터 유지)
docker-compose down -v       # 컨테이너 + 볼륨 삭제 (DB 초기화)
```

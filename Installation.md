# 설치 및 실행

## 준비 사항

| 구성 | 준비 |
| --- | --- |
| Backend | JDK 21, Gradle Wrapper |
| DB | MySQL; 운영 기록은 8.4, CI는 8.0 |
| 실제 분석 | FastAPI 서버, 도로망·POI 자료 |
| 전체 화면 | Frontend, NAVER 지도·위치·주소 및 TMAP 설정 |

백엔드는 로컬 워크스페이스의 `goldenstep/` 폴더에 있습니다. GitHub 저장소를 새로 받으면 기본 폴더 이름은 `goldenstep-backend`입니다.

```powershell
git clone https://github.com/Hop-Radar/goldenstep-backend.git
cd goldenstep-backend
java -version
.\gradlew.bat --version
```

## DB 준비

MySQL에서 로컬 개발용 DB를 생성하고 접속할 계정을 준비합니다. 아래는 DB 생성 예시이며 기존 운영 DB에는 실행하지 않습니다.

```sql
CREATE DATABASE IF NOT EXISTS goldenstep
  CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci;
```

`local` 프로필은 `spring.sql.init.mode=always`로 `src/main/resources/schema.sql`을 적용하고, JPA는 `ddl-auto=validate`로 스키마를 검증합니다. 새 DB는 초기 스키마를 적용할 수 있지만 기존 테이블의 새 컬럼은 `CREATE TABLE IF NOT EXISTS`로 추가되지 않습니다. 기존 DB 변경은 필요한 마이그레이션 적용 여부를 확인합니다.

## 환경변수

PowerShell에서는 백엔드를 실행할 터미널에 설정합니다. 실제 값으로 바꾸고 자격증명을 커밋하지 않습니다.

```powershell
$env:DB_URL = 'jdbc:mysql://localhost:3306/goldenstep?connectionTimeZone=Asia/Seoul'
$env:DB_USERNAME = '<로컬 DB 사용자>'
$env:DB_PASSWORD = '<로컬 DB 비밀번호>'
$env:NAVER_API_HUB_CLIENT_ID = '<위치 검색 API ID>'
$env:NAVER_API_HUB_CLIENT_SECRET = '<위치 검색 API Secret>'
$env:NAVER_MAPS_CLIENT_ID = '<지도·주소 API ID>'
$env:NAVER_MAPS_CLIENT_SECRET = '<지도·주소 API Secret>'
$env:FRONTEND_BASE_URL = 'http://localhost:5500'
$env:CORS_ALLOWED_ORIGINS = 'http://localhost:5500,http://127.0.0.1:5500'
$env:AI_BASE_URL = 'http://localhost:8000'
```

`.env` 파일을 두는 것만으로 Spring Boot가 읽지는 않습니다. 셸 환경변수 또는 명시적인 실행 환경 설정을 사용합니다. [infra/backend.env.example](https://github.com/Hop-Radar/goldenstep-backend/blob/develop/infra/backend.env.example)은 운영 환경의 키 이름을 확인하는 예제입니다.

## 백엔드 실행

실제 FastAPI 서버와 연결합니다.

```powershell
.\gradlew.bat bootRun --args='--spring.profiles.active=local,fastapi'
```

분석 결과만 모의 응답으로 대체하려면 다음과 같이 실행합니다.

```powershell
.\gradlew.bat bootRun --args='--spring.profiles.active=local,mock'
```

`mock`은 분석 호출을 대체합니다. DB가 필요하며 위치 검색·주소 보완의 외부 API가 모두 모의 동작으로 바뀌는 것은 아닙니다. 기본 활성 프로필은 `local,mock`이지만 실행 명령에 명시하는 것을 권장합니다. Unix에서는 `./gradlew`를 사용합니다.

## FastAPI 및 Frontend 연결

분석 저장소에서 Python 3.11 가상 환경과 의존성을 준비합니다.

```powershell
git clone https://github.com/Hop-Radar/goldenstep-algorithm.git
cd goldenstep-algorithm
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
uvicorn main:app --port 8000
```

실행 전에 다음 원천 자료를 실제로 준비하고 `core/config.py`의 경로 설정에 맞춥니다. 원천 자료는 Git 저장소에 포함되지 않을 수 있으므로 저장소 복제만으로 분석 준비가 끝나지 않습니다.

```text
data/networks/seoul_walk_network.graphml
data/pois/seoul_building_pois_3.parquet
data/pois/seoul_public_pois.geojson
```

Frontend 저장소에서 NAVER·TMAP 실행 환경을 구성하고 정적 웹을 제공합니다.

```powershell
git clone https://github.com/Hop-Radar/goldenstep-frontend.git
cd goldenstep-frontend
python -m http.server 5500
```

실제 지도 키 주입 방법은 Frontend의 시작 스크립트와 환경 설정을 따릅니다. 정적 HTTP 서버를 실행하는 것만으로 `.env`가 브라우저 설정에 주입되지는 않습니다. API 공급자의 허용 URL을 실제 주소와 일치시킵니다. 복원 쿠키는 호스트를 기준으로 하므로 `localhost`와 `127.0.0.1`을 일관되게 사용합니다.

## 연결 확인

```powershell
curl.exe http://localhost:8000/health
curl.exe http://localhost:8080/api/health
```

FastAPI는 엔진 준비 상태를 확인하고 백엔드는 Spring·FastAPI 준비 상태를 확인합니다. 백엔드 상태 API는 DB 연결이나 분석 대기열의 여유를 검사하지 않습니다. mock 실행 중에도 상태 API는 FastAPI를 확인하므로 분석 서버가 없으면 준비 실패가 표시될 수 있습니다.

## Docker 실행

백엔드 Dockerfile은 빌드된 JAR을 복사합니다. 먼저 JAR을 생성합니다.

```powershell
.\gradlew.bat bootJar
docker build -t goldenstep-backend:local .
```

Docker용 환경 파일을 별도로 만들고 환경변수를 전달합니다. Docker Desktop에서 PC의 MySQL·FastAPI에 연결할 때는 URL의 `localhost` 대신 `host.docker.internal`을 사용합니다.

```powershell
docker run --rm -p 8080:8080 --env-file .env.docker `
  -e SPRING_PROFILES_ACTIVE=local,fastapi goldenstep-backend:local
```

`.env.docker`에는 위 DB·NAVER·CORS·프론트 주소와 `AI_BASE_URL`을 포함합니다. 실제 비밀 값이 들어간 환경 파일은 버전 관리에서 제외합니다.

# API 사용 흐름

로컬 백엔드 주소는 `http://localhost:8080`입니다. 브라우저 요청은 복원 쿠키를 포함해야 하며 별도 origin이면 `credentials: "include"`를 사용합니다.

## 기본 흐름

1. `POST /api/search/input`으로 위치·시각·대상 정보를 보냅니다. 시각은 과거이고 5분 간격이어야 합니다.
2. 응답의 `runId`를 저장하고 `GET /api/search/analysis/{runId}`로 상태를 조회합니다.
3. `COMPLETED`이면 `GET /api/search/analysis/{runId}/results/NOW`를 요청합니다.
4. 미래 결과가 필요하면 해당 시간점 POST로 생성·재사용합니다.
5. 현장 확인 후 장소 확인 POST를 보내거나 공유 스냅샷을 발급합니다.

| Method | 경로 | 기능 |
| --- | --- | --- |
| POST | `/api/search/input` | 수색 정보 저장 및 초기 분석 등록 |
| GET | `/api/search/current` | 현재 세션 복원 |
| GET | `/api/search/analysis/{runId}` | 분석 상태 |
| GET | `/api/search/analysis/{runId}/results/{timePoint}` | 저장 결과 |
| POST | `/api/search/analysis/{runId}/results/{timePoint}` | 시간점 결과 생성·재사용 |
| POST | `/api/search/places/{placeId}/check` | 장소 확인 완료 |
| GET | `/api/maps/places?query=검색어` | 위치 검색 |
| POST | `/api/search/snapshots` | 공유 스냅샷 발급 |
| GET | `/api/snapshots/{shareToken}` | 공유 조회 |
| DELETE | `/api/search/snapshots/{snapshotId}` | 공유 폐기 |
| GET | `/api/health` | Spring·FastAPI 준비 상태 |

시간점 값은 `NOW`, `AFTER_30M`, `AFTER_1H`, `AFTER_3H`, `AFTER_6H`입니다. 없는 결과를 GET으로 조회한다고 분석이 시작되지는 않습니다.

## 상태와 오류

| 상태·조건 | 의미 |
| --- | --- |
| PROCESSING | 초기 분석 진행 또는 실행 대기 |
| COMPLETED | 초기 결과 저장까지 완료 |
| FAILED | 초기 분석 등록·호출·가공·저장 실패 |
| 공유 404 | 없는 토큰 또는 잘못된 토큰 |
| 공유 410 | 만료 또는 폐기 |

세부 요청 필드·검증·오류 코드는 Controller의 OpenAPI 설명과 DTO가 기준입니다. 실행 중인 백엔드의 `/swagger-ui/index.html`과 `/v3/api-docs`에서 문서를 확인할 수 있습니다.

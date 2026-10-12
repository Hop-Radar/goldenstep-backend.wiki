# 동작 방식

## 초기 분석

```mermaid
sequenceDiagram
    participant F as Frontend
    participant B as Backend
    participant DB as MySQL
    participant A as FastAPI
    F->>B: POST /api/search/input
    B->>DB: SearchSession·AnalysisRun 저장 및 커밋
    B-->>F: 201 / sessionId·runId·PROCESSING / 복원 쿠키
    B->>B: 커밋 이후 별도 스레드에서 실행
    B->>A: POST /api/v1/simulation/search
    A-->>B: 영역·추천 장소
    B->>B: 응답 검증·주소·장소명 보완
    B->>DB: 결과·장소 저장 및 COMPLETED
    F->>B: 상태 조회
    B-->>F: COMPLETED
    F->>B: NOW 저장 결과 조회
    B-->>F: 영역·장소·확인 상태
```

| 코드 | 책임 |
| --- | --- |
| `SearchSessionService.create()` | 입력 검증, 세션·분석 저장, 이벤트 발행 |
| `AnalysisRequestedEventListener` | `AFTER_COMMIT`에서 실행기에 분석 등록 |
| `AnalysisRunService` | 저장 정보로 요청 구성, 분석 호출·결과 가공 |
| `FastApiSearchRequestMapper` | 유형·시각·경과 시간·좌표 변환 |
| `FastApiAnalysisClient` | HTTP POST, JSON 변환, 응답 검증 |
| `TimeResultService.saveResult()` | 결과·장소 저장, 초기 완료 상태 변경 |

FastAPI 호출은 작업 스레드에서 응답을 기다립니다. 프론트의 입력 요청과는 분리되어 있습니다. 결과 저장과 완료 상태 변경은 하나의 트랜잭션입니다. 작업 등록·분석·저장에 실패하면 초기 분석은 별도 트랜잭션으로 `FAILED`를 기록합니다.

## 분석 서버에 전달하는 정보

```json
{
  "request_id": "요청마다 생성한 UUID",
  "missing_person": {
    "person_type": "DEMENTIA",
    "last_seen_location": { "lat": 37.5665, "lon": 126.978 },
    "last_seen_time": "2026-10-12T09:00:00+09:00",
    "elapsed_hours": 2.0
  }
}
```

예시 값이며 실제 요청은 저장된 세션으로 구성합니다. `request_id`는 DB의 `runId`와 다릅니다. `elapsed_hours`는 예측 기준 시각과 마지막 확인 시각의 차이입니다. `OLDER_ADULT`이며 질환 여부가 `YES`이면 `DEMENTIA`로 변환합니다. 저장된 나이·신체 특징·장애 여부를 모두 그대로 전달하는 계약은 아닙니다.

응답에서 성공 여부·영역·신뢰도·추천 장소를 검증합니다. 백엔드는 장소 주소와 이름을 보완하고 저장합니다. FastAPI의 추가 확률·추천 사유 필드가 현재 백엔드 응답에 모두 보존되지는 않습니다.

## 시간점별 결과

`NOW`는 초기 분석 요청 시각입니다. 미래 시간점은 해당 시각에 30분·1시간·3시간·6시간을 더합니다. 조회 버튼을 누른 현재 시각으로 매번 기준이 바뀌지 않습니다.

초기 입력에서는 NOW만 분석합니다. 미래 시간점 POST는 소유 세션·초기 완료 상태를 확인하고, JVM 내부 잠금 후 저장 결과를 재조회합니다. 결과가 있으면 재사용하고 없으면 분석합니다. GET은 저장 결과만 조회합니다.

## 세션과 장소 확인

`SearchSession`은 생성 후 24시간 유효합니다. 복원 토큰은 `GOLDENSTEP_RECOVERY` 쿠키로 전달하고 DB에는 SHA-256 해시를 저장합니다. 쿠키는 HttpOnly·SameSite=Lax이며 운영 프로필은 Secure를 사용합니다.

상태·결과·확인·공유 발급은 세션 소유권을 확인합니다. 만료 세션은 스케줄러가 배치로 정리합니다. 장소 확인 기록은 최초 확인 시각을 보관하고 중복 요청은 기존 기록을 재사용합니다.

## 공유 스냅샷

`SnapshotService.create()`는 선택한 결과와 추천 장소·확인 시각을 `snapshot`, `snapshot_place`로 복제합니다. 링크는 `share-map.html#token=…` 형식이며 유효기간은 발급 후 12시간입니다.

수신자는 복원 쿠키 없이 공유 토큰으로 조회하지만 원본 세션 수정 권한은 없습니다. 원본 세션 변경이 공유 화면에 실시간 반영되지 않습니다. 발급자는 링크를 폐기할 수 있고, 만료·폐기된 링크는 접근을 거부합니다.

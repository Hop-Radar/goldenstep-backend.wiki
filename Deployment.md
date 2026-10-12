# 배포 및 검증

## 로컬 검증

통합 테스트에는 MySQL이 필요합니다. 운영 DB 대신 전용 테스트 DB를 준비합니다.

```powershell
$env:SPRING_PROFILES_ACTIVE = 'ci,mock'
$env:CI_DB_URL = 'jdbc:mysql://localhost:3306/goldenstep_ci?useSSL=false&allowPublicKeyRetrieval=true&connectionTimeZone=Asia/Seoul'
$env:CI_DB_USERNAME = '<테스트 DB 사용자>'
$env:CI_DB_PASSWORD = '<테스트 DB 비밀번호>'
.\gradlew.bat clean test bootJar
```

`ci` 프로필은 테스트용 NAVER 설정과 세션 정리 비활성화를 제공합니다. 빌드 결과는 `build/libs/goldenstep.jar`, 시험 보고서는 `build/reports/tests/test/index.html`에 생성됩니다.

테스트 클래스는 분석 상태, 요청·응답 변환, 결과 저장·조회, 주소·장소명 처리, 스냅샷 서비스·HTTP·DB, 준비 상태를 검증합니다. 문서에 테스트 코드가 존재하는 것과 최신 전체 시험이 통과한 것은 구분합니다.

## AWS 운영 구성

단일 EC2·Docker Compose가 프론트엔드와 백엔드·분석 서버를 실행합니다. 비공개 RDS는 EC2에서만 접근합니다. S3 분석 자료는 호스트 볼륨으로 준비하고 FastAPI에 읽기 전용으로 마운트합니다.

세부 설정과 공개 배포 절차는 [infra/README.md](https://github.com/Hop-Radar/goldenstep-backend/blob/develop/infra/README.md)를 확인합니다. 실제 자격증명·서버 식별자·내부 실행 기록은 공개 Wiki에 복사하지 않습니다.

운영 프로필은 `infra,fastapi`를 사용합니다. `infra`는 SQL 자동 초기화를 하지 않으므로 스키마와 마이그레이션을 먼저 준비해야 합니다.

## CI/CD와 문서 변경

- CI: `develop` push 및 `develop`·`main` 대상 PR에서 검사·시험·JAR 빌드.
- CD: `main` push에서 이미지 빌드·ECR 업로드·SSM 배포.
- 문서 전용 변경: `README.md`, `docs/wiki/**`, `docs/assets/**`, `docs/wiki-publishing.md`만 변경되면 경로 필터로 실행을 제외.
- 코드·설정 변경이 함께 있으면 기존 이벤트 조건에 따라 실행.

이번 경로 필터 설정 자체의 변경은 문서 전용 변경으로 취급되지 않습니다. PR 필수 검사에 CI가 지정되어 있다면 경로 필터로 생략된 검사가 Pending 상태로 병합을 막을 수 있으므로 브랜치 보호 정책과 함께 확인합니다. [GitHub의 워크플로 생략 안내](https://docs.github.com/en/actions/how-tos/manage-workflow-runs/skip-workflow-runs)를 참고합니다.

## 배포 후 확인

1. 이미지 태그와 컨테이너 실행 상태를 확인합니다.
2. FastAPI의 자료 적재 완료와 준비 상태를 확인합니다.
3. 외부 HTTPS와 `/api/health`를 확인합니다. 이 API만으로 DB·분석 처리 여유가 검증되지는 않습니다.
4. 실제 입력·분석·시간점·장소 확인·공유 수신자 조회를 검증합니다.
5. 인증서 갱신, 백업·복구, 메모리·디스크, 실패 로그를 점검합니다.

초기 배포·공유 로컬 조회의 확인 기록은 있으나 이 문서 작성에서는 최신 CI/CD 실행이나 현재 운영 상태를 새로 검증하지 않았습니다. 단일 EC2의 Compose 교체를 무중단 배포로 보장하지 않습니다.

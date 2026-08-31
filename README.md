![MiriYum](https://raw.githubusercontent.com/116lv-miriyum/.github/main/profile/assets/header.svg)

# MiriYum · Backend

식당 탐색부터 예약·픽업·웨이팅까지 연결하는 다이닝 플랫폼의 **backend 포트폴리오 분리본**입니다.

[Project Overview](https://github.com/116lv-miriyum) · [Backend](https://github.com/116lv-miriyum/backend) · [Frontend](https://github.com/116lv-miriyum/frontend) · [Original Project](https://github.com/sparta-spring4/Commerce-Final-Project-MiriYum)

## 프로젝트와 내 역할

매장·메뉴·운영시간·검색·추천·웨이팅 도메인을 담당했습니다. 공개 API와 DTO 계약을 기준으로 다른 도메인 담당자와 협업했습니다.

[팀 역할](https://github.com/sparta-spring4/Commerce-Final-Project-MiriYum#팀-역할)

## 기술 구성

`Java 21` `Spring Boot` `JPA` `QueryDSL` `MySQL` `Valkey` `React` `TypeScript`

위 기술은 프로젝트 전체 구성입니다. 이 저장소에는 backend 부분을 담았습니다.

## 로컬 실행

JDK 21가 필요합니다. 데이터베이스·캐시·외부 서비스 설정은 [원본 실행 안내](https://github.com/sparta-spring4/Commerce-Final-Project-MiriYum#readme)를 참고하세요.

Windows:

```powershell
.\gradlew.bat bootRun
```

macOS / Linux:

```bash
./gradlew bootRun
```

분리본에는 기존 운영 비밀정보나 자동 배포 설정을 연결하지 않았습니다. `deploy/` 또는 Compose 자료가 있는 경우 원본 환경의 참고 자료이며, 분리 후 경로에 맞는 검토 없이 운영 배포에 사용하지 마세요.

## 원본과 변경 범위

- [원본·저작자·분리 이력](provenance/README.md)
- [기준 커밋과 경로 정보](provenance/source.json)
- [원본 → 분리 커밋 대응표](provenance/commit-map.txt)
- [원본 기여자](https://github.com/sparta-spring4/Commerce-Final-Project-MiriYum/graphs/contributors) · [116Lv의 PR](https://github.com/sparta-spring4/Commerce-Final-Project-MiriYum/pulls?q=is%3Apr+author%3A116Lv)

팀 개발 당시 이슈·PR·리뷰는 원본에 남아 있습니다. 종료 후 진행한 경로 분리와 문서 정비는 당시 팀 성과와 구분합니다. 기존 팀의 배포 Actions는 이 저장소에서 실행되지 않습니다.

검증 범위와 결과는 [VALIDATION.md](VALIDATION.md)에 기록합니다.

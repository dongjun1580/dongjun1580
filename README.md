# 이동준 | 백엔드 개발자

Java와 Spring Boot로 REST API를 개발합니다. 데이터가 여러 기능에 걸쳐 바뀌는 흐름을 설계하고, 변경 전후의 응답과 테스트 결과를 비교해 검증합니다.

## 프로젝트

### REMAKE · 영수증 기반 식재료 관리

7인 팀에서 영수증 OCR·등록과 식비 백엔드를 맡았습니다. 영수증에서 읽은 구매 품목을 사용자가 확인한 뒤 냉장고와 식비에 반영하는 서비스입니다.

- **월별 식비 조회 최적화.** PostgreSQL에서 집계하도록 변경해 6개월·6만 품목의 로컬 합성 부하에서 p95를 147.60ms에서 62.10ms로 줄였습니다. 기존과 변경 후의 응답 18건을 비교했습니다. [PR #599](https://github.com/likelion-backendschool-9th/REMAKE/pull/599)
- **영수증 재등록 중복 반영 방지.** 최초 구매 반영 이력을 별도로 저장해 영수증과 식비를 복구하면서 재고와 장바구니 차감이 중복되지 않도록 했습니다. [PR #310](https://github.com/likelion-backendschool-9th/REMAKE/pull/310)
- **OCR 묶음 수량 처리.** 구매한 묶음 수와 묶음당 개수를 구분했습니다. 실제 영수증 2장에서 맥주 6캔을 판독했고, 그중 1장을 등록해 냉장고 반영을 확인했습니다. [PR #506](https://github.com/likelion-backendschool-9th/REMAKE/pull/506)

[REMAKE 저장소](https://github.com/likelion-backendschool-9th/REMAKE)

### manhattaN cafe · 카페 쿠폰 플랫폼

5인 팀에서 회원 관리 API, 본사·지점 관리자 권한 구분, 프런트엔드 연동을 맡았습니다. [프로젝트 저장소](https://github.com/likelion-backendschool-9th/7th_1team_ncafe)

### Resuit · 이력서 공유 및 피드백

데이터베이스 설계와 Spring Boot 백엔드 개발에 참여했습니다. [프로젝트 저장소](https://github.com/likelion-backendschool-9th/Resuit_Prj)

## 기술

Java · Spring Boot · Spring Data JPA · Spring Security · PostgreSQL · Flyway · JUnit 5 · Git

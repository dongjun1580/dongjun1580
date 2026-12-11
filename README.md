# 이동준 | 백엔드 개발자

Java와 Spring Boot로 REST API를 개발합니다. 데이터가 여러 기능에 걸쳐 바뀌는 흐름을 설계하고, 변경 전후의 응답과 테스트 결과를 비교해 검증합니다.

## 프로젝트

### REMAKE · 영수증 기반 식재료 관리

7인 팀에서 영수증 OCR·등록과 식비 백엔드를 맡았습니다. 영수증에서 읽은 구매 품목을 사용자가 확인한 뒤 냉장고와 식비에 반영하는 서비스입니다.

- **월별 식비 조회 최적화.** PostgreSQL에서 집계하도록 변경해 6개월·6만 품목의 로컬 합성 부하에서 p95를 147.60ms에서 62.10ms로 줄였습니다. 기존과 변경 후의 응답 18건을 비교했습니다. [PR #599](https://github.com/likelion-backendschool-9th/REMAKE/pull/599)
- **영수증 재등록 중복 반영 방지.** 최초 구매 반영 이력을 별도로 저장해 영수증과 식비를 복구하면서 재고와 장바구니 차감이 중복되지 않도록 했습니다. [PR #310](https://github.com/likelion-backendschool-9th/REMAKE/pull/310)
- **OCR 묶음 수량 처리.** 구매한 묶음 수와 묶음당 개수를 구분했습니다. 실제 영수증 2장에서 맥주 6캔을 판독했고, 그중 1장을 등록해 냉장고 반영을 확인했습니다. [PR #506](https://github.com/likelion-backendschool-9th/REMAKE/pull/506)

[REMAKE 저장소](https://github.com/likelion-backendschool-9th/REMAKE)

#### 구현과 검증 자료

| 작업 | 구현 흐름 | 검증 자료 |
| --- | --- | --- |
| 월별 식비 | 영수증 품목과 직접 등록 지출을 조회해 PostgreSQL에서 일자·카테고리별로 집계합니다. [집계 SQL](https://github.com/likelion-backendschool-9th/REMAKE/blob/74cbf3c0c08252370670a014f9456fbd7620554c/backend/src/main/java/com/remake/receipt/adapter/out/persistence/ExpenseHistoryPersistenceAdapter.java) | [식비 API 테스트](https://github.com/likelion-backendschool-9th/REMAKE/blob/74cbf3c0c08252370670a014f9456fbd7620554c/backend/src/test/java/com/remake/receipt/ExpenseHistoryApiTest.java) · [응답 비교 및 성능 측정 PR](https://github.com/likelion-backendschool-9th/REMAKE/pull/599) |
| 재등록 | 영수증 번호가 있는 구매의 최초 반영을 기록합니다. 같은 구매를 다시 등록하면 영수증과 식비를 복구하고 재고와 장바구니 반영을 건너뜁니다. [등록 서비스](https://github.com/likelion-backendschool-9th/REMAKE/blob/74cbf3c0c08252370670a014f9456fbd7620554c/backend/src/main/java/com/remake/receipt/application/service/ReceiptRegistrationService.java) | [등록 API 테스트](https://github.com/likelion-backendschool-9th/REMAKE/blob/74cbf3c0c08252370670a014f9456fbd7620554c/backend/src/test/java/com/remake/receipt/ReceiptRegistrationApiTest.java) · [변경 코드와 리뷰](https://github.com/likelion-backendschool-9th/REMAKE/pull/310/files) |
| OCR 묶음 수량 | 상품명에 적힌 묶음당 개수와 영수증의 구매 묶음 수를 분리합니다. 개수를 확정하기 어려운 입력은 사용자 확인으로 넘깁니다. [포장 수량 파서](https://github.com/likelion-backendschool-9th/REMAKE/blob/74cbf3c0c08252370670a014f9456fbd7620554c/backend/src/main/java/com/remake/receipt/domain/ReceiptPackaging.java) | [스캔 API 테스트](https://github.com/likelion-backendschool-9th/REMAKE/blob/74cbf3c0c08252370670a014f9456fbd7620554c/backend/src/test/java/com/remake/receipt/ReceiptScanApiTest.java) · [실제 영수증 검증 기록](https://github.com/likelion-backendschool-9th/REMAKE/pull/506#issuecomment-7339189652) |

직접 실행할 때는 [로컬 실행 안내](https://github.com/likelion-backendschool-9th/REMAKE/tree/dev#11-실행-방법-및-관련-문서)를 따라 백엔드와 프런트엔드를 실행합니다. 실제 로그인과 Gemini OCR 호출에는 환경변수 설정이 필요합니다. 시나리오별 입력과 기대 결과는 [영수증·소비 QA](https://github.com/likelion-backendschool-9th/REMAKE/blob/74cbf3c0c08252370670a014f9456fbd7620554c/docs/developer/qa/03_receipt-exp.md), 서버 검증 환경과 테스트 명령은 [백엔드 테스트 가이드](https://github.com/likelion-backendschool-9th/REMAKE/blob/74cbf3c0c08252370670a014f9456fbd7620554c/docs/developer/backend-testing.md)에서 확인할 수 있습니다.

### manhattaN cafe · 카페 쿠폰 플랫폼

5인 팀에서 회원 관리 API, 본사·지점 관리자 권한 구분, 프런트엔드 연동을 맡았습니다. [프로젝트 저장소](https://github.com/likelion-backendschool-9th/7th_1team_ncafe)

### Resuit · 이력서 공유 및 피드백

데이터베이스 설계와 Spring Boot 백엔드 개발에 참여했습니다. [프로젝트 저장소](https://github.com/likelion-backendschool-9th/Resuit_Prj)

## 기술

Java · Spring Boot · Spring Data JPA · Spring Security · PostgreSQL · Flyway · JUnit 5 · Git

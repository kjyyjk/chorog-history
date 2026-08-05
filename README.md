# chorog-history

성균관대 SCG 초록스터디에서 백엔드 미션 코드 리뷰어로 활동한 기록입니다.
리뷰이가 스스로 개선 방향을 찾도록 질문 중심으로 피드백했습니다.

| 미션 명 | 미션 내용 | 리뷰 내용 | 링크 |
|--------|-----------|-----------|------|
| 계산기 | 문자열 계산기, JUnit/AssertJ 테스트 | 테스트 케이스 보강, 테스트 분리, 요구사항 명확화 | [PR](https://github.com/next-step/java-calculator-unit-playground/pull/116) |
| 자동차경주 | 자동차 경주, 예외 처리, MVC 설계 | 책임 분리, 캡슐화, 과한 추상화 점검 | [PR](https://github.com/next-step/java-racingcar-simple-playground/pull/193) |
| 로또 1-2단계 | 로또 구매/당첨 통계, 클린코드 | 도메인 책임 위임, 원시값 포장, 불변성 보장 | [PR](https://github.com/next-step/java-lotto-clean-playground/pull/164) |
| 로또 3-4단계 | 보너스 번호, 수동 구매, 함수형 프로그래밍 | View/도메인 책임 분리, 통계 계산 위치, 설계 트레이드오프 | [PR](https://github.com/next-step/java-lotto-clean-playground/pull/185) |
| 방탈출 1-3단계 | Spring MVC, HTTP, 예약 CRUD API | HTTP 요청/응답 흐름, Spring MVC 기초, API 응답 설계 | [PR](https://github.com/next-step/spring-roomescape-playground/pull/544) |
| 방탈출 5-7단계 | Spring JDBC, JdbcTemplate, 트랜잭션 | DB Lock, 트랜잭션, 동시성 제어, JDBC 사용성 | [PR](https://github.com/next-step/spring-roomescape-playground/pull/579) |
| 방탈출 8-10단계 | 예약 시간 관리, DB 관계, Spring Bean | DB 스키마 설계, FK 관계, DI/Bean, 계층 책임 분리 | [PR](https://github.com/next-step/spring-roomescape-playground/pull/597) |
| 방탈출 예약 1-3단계 | JWT 로그인, 인증/인가, 인터셉터 | 인증/인가 구분(401·403), JWT 서명 원리와 secretKey 유출 위험, 인터셉터 vs 필터, 계층 책임 분리 | [PR](https://github.com/next-step/spring-basic-roomescape-playground/pull/235) |
| 방탈출 예약 4-6단계 | Spring Data JPA, 엔티티 매핑, soft delete | 기본키 생성 전략과 쓰기 지연, EnumType 트레이드오프, FetchType과 N+1 해결 전략(EntityGraph·join fetch·BatchSize) | [PR](https://github.com/next-step/spring-basic-roomescape-playground/pull/250) |

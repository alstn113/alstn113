## Introduction

- 안녕하세요! 개발자 김민수입니다. ⛅️
- 프레임워크나 라이브러리의 내부 동작 원리와 설계에 관심이 많습니다.
- 깃허브나 블로그, 오픈소스 등을 탐험하며 코드를 분석하는 것을 좋아합니다.

## Education

- AI·SW Maestro 17th (2026.05 ~ 2026.12)
- Woowa Tech Course 6th, Backend (2024.02 ~ 2024.11)
- Pukyong National University (PKNU), Computer Engineering (2019.03 ~ 2026.02)

## Open Source Contributions

- [apache/kafka][kafka]
  - [#24679][kafka-24679], [#24707][kafka-24707] Flush older segments before the newest segment's offset can reach disk (Streams)
  - [#24633][kafka-24633] Reset the poll timer when reusing a completed AsyncPollEvent (Consumer)
  - [#24632][kafka-24632] Fix listTransactions failing for a broker missing from the cached metadata (Admin)
  - [#24619][kafka-24619] Close opened segments when opening a later segment fails (Streams)
  - [#24617][kafka-24617] Resume a drained partition that blocks its task above input.buffer.max.bytes (Streams)
- [spring-projects/spring-kafka][spring-kafka]
  - [#5063][spring-kafka-5063] Fix ConsumerAwareRebalanceListener offset example that skipped a record
  - [#5052][spring-kafka-5052] Fix IMPLICIT share listener failing when factory sets explicit ack mode
  - [#5026][spring-kafka-5026] Fix BatchListenerFailedException index after records are filtered
- [spring-projects/spring-data-redis][spring-data-redis]
  - [#3531][spring-data-redis-3531] Document asynchronous cache writes in reference docs

## Framework & Library Implementation Practice

프레임워크와 라이브러리의 내부 동작 원리와 설계를 이해해보기 위해 직접 구현해본 프로젝트 목록입니다.

- [Resilience4j CircuitBreaker][resilience4j]
- [Distributed Lock (Redisson Spin, Pub/Sub)][distributed-lock]
- [Spring Security (FilterChainProxy, Lambda DSL)][spring-security]
- [Tomcat][tomcat] / [JDBC][jdbc] / [Spring MVC][spring-mvc]
- [React Design System][react-design-system] / [React Router][react-router] / [React State Management][react-state]

[![Solved.ac 프로필][solvedac-badge]][solvedac] [![npm][npm-badge]][npm]

<!-- Open Source: apache/kafka -->

[kafka]: https://github.com/apache/kafka/pulls?q=is%3Apr+author%3Aalstn113
[kafka-24679]: https://github.com/apache/kafka/pull/24679
[kafka-24633]: https://github.com/apache/kafka/pull/24633
[kafka-24619]: https://github.com/apache/kafka/pull/24619
[kafka-24617]: https://github.com/apache/kafka/pull/24617
[kafka-24707]: https://github.com/apache/kafka/pull/24707
[kafka-24632]: https://github.com/apache/kafka/pull/24632

<!-- Open Source: spring-kafka -->

[spring-kafka]: https://github.com/spring-projects/spring-kafka/pulls?q=is%3Apr+author%3Aalstn113
[spring-kafka-5063]: https://github.com/spring-projects/spring-kafka/pull/5063
[spring-kafka-5052]: https://github.com/spring-projects/spring-kafka/pull/5052
[spring-kafka-5026]: https://github.com/spring-projects/spring-kafka/pull/5026

<!-- Open Source: spring-data-redis -->

[spring-data-redis]: https://github.com/spring-projects/spring-data-redis/pulls?q=is%3Apr+author%3Aalstn113
[spring-data-redis-3531]: https://github.com/spring-projects/spring-data-redis/pull/3531

<!-- Framework & Library Implementation Practice -->

[resilience4j]: https://github.com/alstn113/spring-lab/tree/main/resilience4j-circuitbreaker
[distributed-lock]: https://github.com/alstn113/spring-lab/tree/main/distributed-lock-impl
[spring-security]: https://github.com/alstn113/spring-security-impl
[tomcat]: https://github.com/alstn113/java-http
[jdbc]: https://github.com/alstn113/java-jdbc
[spring-mvc]: https://github.com/alstn113/java-mvc
[react-design-system]: https://github.com/pknu-wap/wap-ui
[react-router]: https://github.com/pknu-wap/wap-router
[react-state]: https://github.com/pknu-wap/wap-state

<!-- Badges -->

[solvedac]: https://solved.ac/profile/alstn113
[solvedac-badge]: http://mazassumnida.wtf/api/mini/generate_badge?boj=alstn113
[npm]: https://www.npmjs.com/~alstn113
[npm-badge]: https://img.shields.io/static/v1?label=npm&message=packages&color=%23CB3837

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
  - [#24619][kafka-24619] [KAFKA-21795][jira-21795]: Close opened segments when opening a later segment fails (Streams)
  - [#24617][kafka-24617] [KAFKA-21793][jira-21793]: Resume a drained partition that blocks its task above input.buffer.max.bytes (Streams)
- [spring-projects/spring-kafka][spring-kafka]
  - [#5063][spring-kafka-5063] Fix ConsumerAwareRebalanceListener offset example that skipped a record
  - [#5052][spring-kafka-5052] Fix IMPLICIT share listener failing when factory sets explicit ack mode
  - [#5026][spring-kafka-5026] Fix BatchListenerFailedException index after records are filtered
- [spring-projects/spring-data-redis][spring-data-redis]
  - [#3531][spring-data-redis-3531] Document asynchronous cache writes in reference docs
- [lablup/mlxcel][mlxcel]
  - [#3803][mlxcel-3803] Fix A/B script hanging on options without values
  - [#3802][mlxcel-3802] Fix date gap across month ends in benchmark comparison

## Framework & Library Implementation Practice

프레임워크와 라이브러리의 내부 동작 원리와 설계를 이해해보기 위해 직접 구현해본 프로젝트 목록입니다.

- [Resilience4j CircuitBreaker][resilience4j]
- [Distributed Lock (Redisson Spin, Pub/Sub)][distributed-lock]
- [Spring Security (FilterChainProxy, Lambda DSL)][spring-security]
- [Tomcat][tomcat] / [JDBC][jdbc] / [Spring MVC][spring-mvc]
- [React Design System][react-design-system] / [React Router][react-router] / [React State Management][react-state]

[![Solved.ac 프로필][solvedac-badge]][solvedac] [![npm][npm-badge]][npm]

<!-- Open Source: apache/kafka -->
[kafka]: https://github.com/apache/kafka
[kafka-24619]: https://github.com/apache/kafka/pull/24619
[kafka-24617]: https://github.com/apache/kafka/pull/24617
[jira-21795]: https://issues.apache.org/jira/browse/KAFKA-21795
[jira-21793]: https://issues.apache.org/jira/browse/KAFKA-21793

<!-- Open Source: spring-kafka -->
[spring-kafka]: https://github.com/spring-projects/spring-kafka
[spring-kafka-5063]: https://github.com/spring-projects/spring-kafka/pull/5063
[spring-kafka-5052]: https://github.com/spring-projects/spring-kafka/pull/5052
[spring-kafka-5026]: https://github.com/spring-projects/spring-kafka/pull/5026

<!-- Open Source: spring-data-redis -->
[spring-data-redis]: https://github.com/spring-projects/spring-data-redis
[spring-data-redis-3531]: https://github.com/spring-projects/spring-data-redis/pull/3531

<!-- Open Source: lablup/mlxcel -->
[mlxcel]: https://github.com/lablup/mlxcel
[mlxcel-3803]: https://github.com/lablup/mlxcel/pull/3803
[mlxcel-3802]: https://github.com/lablup/mlxcel/pull/3802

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

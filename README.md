<h1 align="center">Paramesh N</h1>
<p align="center"><i>Backend engineer · Java, distributed systems, real-time and concurrent systems</i></p>

<p align="center">
  <a href="mailto:parameshdarshan1234@gmail.com">Email</a> ·
  <a href="https://github.com/parameshn">GitHub</a> ·
  Bengaluru, India
</p>

## About

I'm a B.Tech Computer Science graduate from JSS Science and Technology University, Mysuru. I build backend services in Java and Spring Boot, with a growing focus on deterministic, replicated and low-latency systems. I also work with Python, PostgreSQL, Docker and Solidity, and contribute to open source.

**Currently:** extending the Aeron matching engine and learning Rust.

## Skills

| Area | Tools |
|---|---|
| Languages | Java, Python, SQL, Solidity, C, JavaScript |
| Distributed systems | Aeron Cluster, state machine replication, replicated logs, snapshots and replay, deterministic execution, SBE |
| Backend | Spring Boot, WebFlux, Project Reactor, FastAPI, REST, WebSocket, JPA, Hibernate, JWT and role-based access control |
| Concurrency and performance | Thread-safe design, non-blocking I/O, HdrHistogram, Agrona |
| Data | PostgreSQL, MySQL, Redis, Oracle (JDBC) |
| Blockchain | Solidity, Hardhat, Ethers.js |
| Tooling | Docker, Kubernetes, GitHub Actions, Git, Maven, Gradle, JUnit, Postman |

## Featured projects

### Trading and distributed systems

**[aeron-matching-engine](https://github.com/parameshn/aeron-matching-engine)**: a limit-order matching engine in Java 21 running as a replicated state machine on a three-node Aeron Cluster.
- Price-time priority, integer prices, no clock or randomness, so identical input gives identical output
- Binary protocol defined in SBE; the matching core has no Aeron or SBE imports
- Saved logs show identical log positions and book hashes on all three nodes
- A restarted node loaded a snapshot, replayed 3 later entries instead of the full 9, and ended at the same hash
- Randomized replay tests (20 seeds × 3,000 orders) compare a live book with one restored mid-run
- Latency benchmark with HdrHistogram; run logs in [`docs/evidence`](https://github.com/parameshn/aeron-matching-engine/tree/main/docs/evidence)

**[hybrid-exchange](https://github.com/parameshn/hybrid-exchange)**: an order book and a constant-product AMM pool with a deterministic router that fills each order from the cheaper source. Integer-only math; property tests check that no fill breaks its limit and the pool's `k` never decreases.

### Backend and cloud

- **[Stock-Broker-CLient-Web-Dashboard](https://github.com/parameshn/Stock-Broker-CLient-Web-Dashboard)**: multiple users subscribe to stocks and get live prices without refreshing. Spring WebFlux, WebSocket, React, PostgreSQL.
- **[Cloud-Native-Microservice](https://github.com/parameshn/Cloud-Native-Microservice)**: containerized Spring Boot service with multiple API versions, deployed on Kubernetes with GitHub Actions CI/CD.
- **[concurrent-E-commerce-app](https://github.com/parameshn/concurrent-E-commerce-app)**: thread-safe orders and inventory under concurrent load. Spring Boot, PostgreSQL.
- **[Concurrency-spring-boot](https://github.com/parameshn/Concurrency-spring-boot)**: examples of concurrent operations, async processing and multi-threaded design in Spring Boot.
- **[BOOKSTORE-SPRING-BOOT](https://github.com/parameshn/BOOKSTORE-SPRING-BOOT)**: bookstore REST API with JWT authentication and role-based access control.
- **[moonrider-contact-service](https://github.com/parameshn/moonrider-contact-service)**: identity reconciliation service that consolidates customer contact details.

### Blockchain and AI

- **[Govichain](https://github.com/parameshn/Govichain)**: role-based project monitoring with a Solidity escrow contract for milestone payouts, a FastAPI backend and AI-assisted compliance (Gemini).
- **[CORPORATE-CLIMBER](https://github.com/parameshn/CORPORATE-CLIMBER)**: career development platform using Monte Carlo simulation and Google Gemini, built with Spring Boot.

### Learning and patterns

- **[accounting-pattern](https://github.com/parameshn/accounting-pattern)**: Martin Fowler's accounting patterns (transactions, entries, ledger) in Java.
- **[Java-Microservices](https://github.com/parameshn/Java-Microservices)** and **[Java-performance](https://github.com/parameshn/Java-performance)**: notes and code from studying microservice patterns and Java performance tuning.
- **[Checker-Framework-Case-Studies](https://github.com/parameshn/Checker-Framework-Case-Studies)**: Checker Framework type checkers applied to open-source Java projects.

## Open source

**Checker Framework, Resource Leak Checker:** added `@InheritableMustCall("close")` annotations to resource-owning JDBC, audio and MIDI JDK interfaces so the checker can analyze them. See [typetools/jdk#254](https://github.com/typetools/jdk/pull/254) and [checker-framework#6354](https://github.com/typetools/checker-framework/issues/6354).

## Experience and certifications

- **Java Developer Internship**, BroskiesHub: 45-day remote internship ([repo](https://github.com/parameshn/BroskiesHub-JAVA-DEVELOPER-INTERNSHIP))
- **Smart Contracts**, University at Buffalo (Coursera), Dec 2022

## Contact

[parameshdarshan1234@gmail.com](mailto:parameshdarshan1234@gmail.com) · [github.com/parameshn](https://github.com/parameshn)

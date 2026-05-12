<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,11,20&height=220&section=header&text=LEEJUNMO&fontSize=70&fontAlignY=38&fontColor=ffffff&desc=%ED%92%80%EC%8A%A4%ED%83%9D%20%EA%B0%9C%EB%B0%9C%EC%9E%90&descAlignY=58&descSize=18&animation=twinkling" alt="header"/>

<a href="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=22&duration=3200&pause=800&color=6DB33F&center=true&vCenter=true&width=720&lines=%EB%8F%84%EB%A9%94%EC%9D%B8%EC%9D%84+%EC%9D%BD%EA%B3%A0+API%EC%99%80+%ED%99%94%EB%A9%B4%EC%9C%BC%EB%A1%9C+%ED%92%80%EC%96%B4%EB%83%85%EB%8B%88%EB%8B%A4;Spring+Boot%EC%99%80+React%EB%A1%9C+%EC%84%9C%EB%B9%84%EC%8A%A4%EB%A5%BC+%EB%A7%8C%EB%93%AD%EB%8B%88%EB%8B%A4;Kotlin+%C2%B7+Java+%C2%B7+Spring+%C2%B7+MSA+%C2%B7+AI">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=22&duration=3200&pause=800&color=6DB33F&center=true&vCenter=true&width=720&lines=%EB%8F%84%EB%A9%94%EC%9D%B8%EC%9D%84+%EC%9D%BD%EA%B3%A0+API%EC%99%80+%ED%99%94%EB%A9%B4%EC%9C%BC%EB%A1%9C+%ED%92%80%EC%96%B4%EB%83%85%EB%8B%88%EB%8B%A4;Spring+Boot%EC%99%80+React%EB%A1%9C+%EC%84%9C%EB%B9%84%EC%8A%A4%EB%A5%BC+%EB%A7%8C%EB%93%AD%EB%8B%88%EB%8B%A4;Kotlin+%C2%B7+Java+%C2%B7+Spring+%C2%B7+MSA+%C2%B7+AI" alt="tagline"/>
</a>

</div>

---

## About

> 도메인을 이해하고, 안정적인 API와 서비스 구조로 풀어내는 풀스택 개발자입니다.  
> Spring Boot, Kotlin/Java, JPA, Redis, Kafka, PostgreSQL을 중심으로 인증, 결제, 렌탈, AI 연동 기능을 구현해왔습니다.

| 관심 영역 | 내용 |
| --- | --- |
| 풀스택 개발 | Spring Boot 기반 REST API, 인증/인가, 도메인 모델링, 화면과 API 흐름 설계 |
| 데이터 처리 | JPA, QueryDSL, PostgreSQL, Redis 캐싱/세션 |
| 서비스 아키텍처 | MSA, Gateway, Eureka, Config Server, 내부 API 인증 |
| 이벤트 기반 처리 | Kafka, Outbox 패턴, 비동기 도메인 이벤트 |
| AI 기능 연동 | Spring AI, OpenRouter/OpenAI 호환 API, 추천/요약/챗봇 |

---

## 주요 프로젝트

### 1. Korea for Visitors - 외국인 관광객을 위한 한국 여행 가이드 API

![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![Spring AI](https://img.shields.io/badge/Spring_AI-6DB33F?style=flat-square&logo=spring&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)

외국인 관광객이 한국 여행 정보를 찾고, AI 여행 도우미와 대화하며, 현지 가이드와 연결될 수 있도록 만든 백엔드 API입니다.

- Google, Kakao, Naver OAuth2 소셜 로그인과 JWT 인증 구현
- Spring AI 기반 AI 여행 상담 기능 구현
- 관광지/날씨 데이터 조회를 AI Tool로 연결
- 게스트-가이드 매칭과 WebSocket 기반 채팅 구조 구현
- Redis, RabbitMQ, PostgreSQL, Swagger/OpenAPI 적용

[GitHub](https://github.com/beekeeper24/korea-for-visitors) · [서비스](https://korea-travel-guide.vercel.app/ko)

---

### 2. MODI Rental Backend - 상품 대여 플랫폼 MSA 백엔드

![Java](https://img.shields.io/badge/Java_17-007396?style=flat-square&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot_3.5-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![Spring Cloud](https://img.shields.io/badge/Spring_Cloud-6DB33F?style=flat-square&logo=spring&logoColor=white)
![Kafka](https://img.shields.io/badge/Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)

회원, 판매자, 상품, 렌탈, 지갑/결제, 배송/고객지원, AI 기능을 분리한 마이크로서비스 기반 렌탈 플랫폼 백엔드입니다.

- Spring Cloud Gateway, Eureka, Config Server 기반 MSA 구성
- 렌탈 생성, 승인, 결제, 취소, 반납, 환불, 연장 흐름 구현
- 지갑/예치금/렌탈 결제 트랜잭션 처리
- Kafka와 Outbox 스타일 이벤트 처리 구조 적용
- AI 상품 추천, 상품 설명 생성, 리뷰 요약, 검수, 임베딩 기능 구성
- Docker Compose, Kubernetes, Kustomize 배포 리소스 작성

[GitHub](https://github.com/beekeeper24/COC-rental)

---

## 기술 스택

### Backend

![Java](https://img.shields.io/badge/Java-007396?style=for-the-badge&logo=openjdk&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![Spring Security](https://img.shields.io/badge/Spring_Security-6DB33F?style=for-the-badge&logo=springsecurity&logoColor=white)
![Spring Cloud](https://img.shields.io/badge/Spring_Cloud-6DB33F?style=for-the-badge&logo=spring&logoColor=white)

### Database & Messaging

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)
![Kafka](https://img.shields.io/badge/Kafka-231F20?style=for-the-badge&logo=apachekafka&logoColor=white)
![RabbitMQ](https://img.shields.io/badge/RabbitMQ-FF6600?style=for-the-badge&logo=rabbitmq&logoColor=white)

### DevOps & Tools

![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)
![Gradle](https://img.shields.io/badge/Gradle-02303A?style=for-the-badge&logo=gradle&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)

| 구분 | 사용 기술 |
| --- | --- |
| Backend | Java, Kotlin, Spring Boot, Spring Security, Spring Data JPA, QueryDSL |
| Architecture | MSA, Spring Cloud Gateway, Eureka, Config Server |
| Database | PostgreSQL, Redis, H2, pgvector |
| Messaging | Kafka, RabbitMQ, Outbox Event Flow |
| AI | Spring AI, OpenRouter/OpenAI 호환 API, Chat/Embedding |
| DevOps | Docker, Docker Compose, Kubernetes, Kustomize, Gradle |
| Docs / Test | Swagger/OpenAPI, JUnit5, MockK, ktlint |

---

## GitHub Stats

<div align="center">

![GitHub Stats](https://github-readme-stats.vercel.app/api?username=beekeeper24&show_icons=true&theme=tokyonight&hide_border=true)
![Top Langs](https://github-readme-stats.vercel.app/api/top-langs/?username=beekeeper24&layout=compact&theme=tokyonight&hide_border=true)

</div>

---

## Contact

<div align="center">

[![GitHub](https://img.shields.io/badge/GitHub-beekeeper24-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/beekeeper24)

</div>

![footer](https://capsule-render.vercel.app/api?type=waving&color=0:06B6D4,100:4F46E5&height=120&section=footer)

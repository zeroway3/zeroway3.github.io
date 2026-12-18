---
title: "About"
permalink: /about/
author_profile: true
---

## 소개

설치형 B2B 시설관리 및 관제 솔루션에서 백엔드를 주로 맡는 김영식입니다. 웹 프론트엔드 PR 리뷰 및 머지, 사이트 배포, 현장 운영도 함께 하고, 보안과 AI(LLM 연동 및 평가)는 사이드 프로젝트에서 꾸준히 개발하며 공부하고 있습니다.

## 경력

### (주)엑센솔루션, 지능형인프라사업본부 DX사업팀 (2025.02 ~ 현재, 1년 10개월)

정규직 사원으로 설치형 B2B 시설관리 및 관제 솔루션의 백엔드와 프론트엔드를 담당합니다. 3인 개발팀에서 NestJS 설비관리 API를 주로 맡고, Next.js 웹의 PR 리뷰 및 머지, 사이트 배포, 현장 관리, PM, 운영 대응을 함께 합니다. 설비관리 시스템과 관제 시스템은 폐쇄망을 포함한 고객 현장에 배포해 운영 중입니다.

- **레거시 유지와 리뉴얼** (2025.02 – 2025.05)
  입사 초기에는 레거시 C#(.NET) 패키지와 관제 DB를 유지하며 운영 한계를 확인했고, 이후 리뉴얼에서 백엔드를 주로 맡았습니다.
- **설비관리 API** (2025.05 – 현재)
  비용 분석 화면에서 루트 설비 약 4,700건 조회 시 쿼리가 약 18,800개 나가고, int와 bigint 불일치로 하위 설비 비용이 빠지던 문제를 CTE 단일 집계 SQL(화면당 2개)로 고쳐 로컬 재현 113초에서 1.03초로 단축했습니다. 운영 반영 후 재발하지 않았습니다.
- **실시간 구독과 메모리 상한** (2026)
  Grafana에서 본 실시간 구독 풀(50개) 고갈은 인메모리 캐시(30초)와 1.5초 bulk UPSERT로 해소했습니다. 로컬 재현 초당 25,000건에서 연결 timeout이 293,743건에서 0건으로 줄었습니다. 상한 없는 작업 큐로 개발 서버가 8.4GB에서 종료되던 경우는 큐 상한과 드롭 정책, 저장 작업 직렬화로 최대 650MB에서 안정됐습니다. 월초 대량 등록이 ORM 비교로 약 4시간 45분 멈추던 장애는 ID 참조와 500행 배치 INSERT로, 일회용 DB 재현 기준 설비 600개 160초에서 3,303개 0.85초로 줄었습니다.
- **시계열 이력**
  이력 테이블을 TimescaleDB hypertable로 전환하고, 압축 시점과 보관 기간을 현장별 환경 변수로 제어합니다. PK를 text로 캐스팅해 인덱스를 타지 못하던 조회는 bigint 비교로 고쳐 로컬 재현 100만 행 기준 2,399.9ms에서 0.619ms로 단축했습니다.
- **레거시 MSSQL 연동**
  운영 중인 레거시 관제 DB를 1분 주기로 연동하고, 멱등 등록과 Redis Streams Dead-Letter 처리를 넣었습니다. 키 형식 차이로 가동시간이 0으로 쌓이던 실패를 수정했습니다.
- **폐쇄망 배포** (2026.08 – 2026.10)
  현장별 설정과 이미지 버전을 고정한 오프라인 번들 배포를 30회 이상 운영했습니다. SSH 호스트 키 조회가 IPv6에서 간헐적으로 실패하던 문제는 IPv4 고정으로 해결했습니다.

로컬 재현 수치는 운영 서버가 아니라 로컬 환경(DB 프로세스 2코어 고정)의 합성 데이터로 측정한 전후 비교값입니다.

## 개인 프로젝트

### 런덤메이트, 러닝 크루 서비스 (2026.05 출시)
**2025.12 ~ 2026.05, 4인 팀, 웹 프론트엔드 전담**

Next.js, React, TypeScript 웹 프론트엔드를 전담하고 STOMP 실시간 채팅을 구현했습니다. Docker 및 AWS ECS 배포를 담당했습니다.

- [App Store](https://apps.apple.com/kr/app/id6761368135), [Web](https://www.rundommate.com/running)

### VibeShield, AI 생성 코드 보안 정적 분석
**2026.04 ~ 2026.08, 3인 팀, 모두의 창업 1기 선정 (2026.06)**

관제 시스템, 보안 아키텍처, 결정론적 YAML 룰 엔진 설계를 맡았습니다. Tree-sitter와 YAML 룰 매칭은 로컬에서 실행하고, npm 및 PyPI 공식 목록으로 환각 API를 대조합니다. 현업 개발자 9인 PoC에서, 진짜 문제는 탐지보다 고쳤다는 사실과 누가 확인했는지를 증명하지 못하는 것이라는 점을 확인했습니다.

### VibeSupervisor, AI 생성 코드 감독 원장 CLI
**2026.10 ~ 현재, 2인 팀 코드 전담, 모두의 창업 2기 1라운드 선정**

git post-commit 훅이 변경 파일 SHA-256을 해시 체인에 남기고 Semgrep 증분 검사와 연결합니다. AI 출처는 확정, 추정, 미상으로 기록합니다. 조치 완료, 위험 수용, 예외 승인에는 SSH 서명을 적용하고, 서명이 실패하면 기록하지 않습니다. RFC 3161 타임스탬프와 5단계 verify(체인, 원본 대조, 외부 앵커, 완전성, 서명)를 구현했습니다. fast-check으로 원장과 발견 사항을 각각 1,000회 변조해 1,000회 모두 검출했고, 테스트 61개 통과를 직접 확인했습니다.

- [GitHub](https://github.com/zeroway3/vibe-supervisor)

### AlphaAdopter, 관심 키워드 뉴스 실시간 알림
**2026.09 ~ 현재, 1인 프로젝트**

Kotlin, Spring Boot, Kafka, MongoDB, PostgreSQL, Redis, SSE, React, AWS EKS, Terraform으로 이벤트 드리븐 알림을 구축하고 운영합니다. Claude Haiku 판정은 튜닝용 20건과 검증용 80건을 분리해, 정밀도 48%에서 71%, 재현율 63%, 무관 기사 76% 차단을 확인했습니다. 컨슈머 동시성을 3으로 올려 버스트 처리 시간을 87초에서 37초로 줄였고, 노드 강제 종료 훈련에서 124초 복구 및 수집 유실 0건, 알림 지연 p95 4.8초, k6(최대 50 VU) 13,490건 실패 0%를 확인했습니다. 조회 전용 조사 에이전트는 10개 시나리오 5회 반복에서 정확도 98%였습니다.

- [GitHub](https://github.com/zeroway3/alpha-adopter)

## 학력

### 한남대학교 멀티미디어공학 학사 (2018.03 ~ 2025.02)

학점 3.30 / 4.5, 총 이수학점 140. 재학 중 육군 병장으로 만기 제대했습니다(감시장비운용병, 2019.09.23 ~ 2021.04.12).

## 교육, 수상 및 활동

### 한국소프트웨어인재개발원 (2024.03.04 ~ 2024.08.27)

빅데이터 기반 인공지능 융합 서비스 개발자 과정, 960시간. 최종 프로젝트 우수상(2024.08, 5인 팀, Spring Boot 기반 Git 형상관리 웹 Dev-Hub).

### 한남대학교 혁신교과 성과 발표대회 최우수상 (2024.12)

융합캡스톤디자인 8인 팀 팀장. Vue 3, Spring Boot, Spring Security, MySQL, JWT로 빗물받이 위치 확인 및 신고 웹앱 WWW 프로토타입을 개발했습니다.

### 국제 해커톤

- **싱가포르공과대(SIT) 및 아시아문명박물관** (2025.01, 싱가포르 현지): 한국 및 싱가포르 8인 팀 개발 파트. AR 및 AI 챗봇 유물 해설 웹 앱 콘셉트를 영어로 발표했습니다.
- **영국 브루넬대 및 Stylideas** (2024.10, 국내): 한국 및 영국 6인 팀. 스마트폰 연동 LED 뷰티 기기를 제안하고 앱 화면 프로토타입을 만들었습니다.

### 창업 지원

- 중소벤처기업부 모두의 창업 2기 1라운드 선정 (2026.10, VibeSupervisor)
- 중소벤처기업부 모두의 창업 1기 선정 (2026.06, VibeShield)

## Skills

**Backend**
: Node.js, NestJS, TypeScript, Java, Kotlin, Spring Boot, JPA, TypeORM, GraphQL

**Database**
: PostgreSQL, TimescaleDB, Redis, MySQL, MSSQL, MongoDB, SQLite

**Realtime and Messaging**
: Kafka, Redis Pub/Sub 및 Stream, WebSocket, SSE, STOMP

**Frontend**
: Next.js, React, TypeScript, JavaScript, HTML, CSS, Vite, Flutter

**Cloud and Infra**
: AWS EKS, AWS ECS, AWS RDS, ElastiCache, Kubernetes, Helm, Terraform, Docker, Git, GitHub Actions, Prometheus, Grafana, k6

**Industrial Protocol**
: Modbus, MQTT, OPC-UA, SNMP, BACnet

**AI**
: Claude Code, Cursor, Claude API(Anthropic), Voyage AI(임베딩)

## Contact

- Email: [ys0000250000@gmail.com](mailto:ys0000250000@gmail.com)
- GitHub: [zeroway3](https://github.com/zeroway3)

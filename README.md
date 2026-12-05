# 결혼 준비 서비스, 비비디

## 목차

- [서비스 링크](#서비스-링크)
- [팀원](#팀원)
- [실행 방법](#실행-방법)
- [핵심 기능](#핵심-기능)
- [기술 스택](#기술-스택)
- [시스템 아키텍처](#시스템-아키텍처)
- [ERD](#erd)
- [기술적 의사결정](#기술적-의사결정)
- [트러블슈팅](#트러블슈팅)
- [테스트 전략](#테스트-전략)
- [AI 활용 기록](#ai-활용-기록)

결혼을 하기 위해서는 할 일이 아주 많습니다. 이를 관리하기 위해서 `Jira`, `Excel`, `Notion` 등을 사용하고 있지만, 이들의 사용 방법을 익히기도 어렵고, 어떤 일이 필요한 지 알기 어렵다고 판단했습니다.

비비디는 이러한 문제를 해결하기 위해 시작된 프로젝트입니다. 결혼식까지의 준비 상황을 한 곳에서 관리할 수 있도록 구성했으며, 무엇을 해야하는 지를 준비 목록이란 이름으로 제공합니다. 사용자는 준비 과정을 카테고리·단계·항목 순서로 볼 수 있고, 일정과 함께 관리할 수 있습니다. 준비 목록에서도 무엇을 골라야 할지 막막한 사용자들은 AI 챗봇과 이야기하면서 추천을 받고, 관리를 부탁할 수도 있습니다.

## 서비스 링크

- 운영 서비스 : <https://www.bibbidi.kr>
- 원본 저장소 : <https://github.com/woowacourse-teams/2026-bibbidi>

## 팀원

- 총 4명
  - **백엔드**
    - 고동수(라티, @kdongsu5509, 기여 : 30.4%)
    - 박민욱(티뉴, @JohnPrk, 기여 : 18.8%)
    - 김수민(보예, @boyekim, 기여 : 9.9%)
  - **클라이언트**
    - 김병현(바드, @byunghyunkim0, 기여 : 40.9%)

## 실행 방법

### BE

- JDK 25 필요.
- 실행 프로필 : `dev` (권장)
  - `prod` 사용 시 별도의 `mysql` 컨테이너 혹은 서버 필요
  - `dev` 사용 시 `H2 in-memory DB`에 초기 데이터까지 적재.
- 테스트

    ```bash
    cd BE
    ./gradlew check
    ```

- 실행 명령어(`swagger ui` 작성)

    ```bash
    cd BE
    export SPRING_PROFILES_ACTIVE=dev
    export AUTH_JWT_SECRET="local-only-secret-value-at-least-32-bytes-long"
    export BIBBIDI_BALANCE_GAME_QUESTIONS_LOCATION="file:src/test/resources/balance-game/test-questions.json"
    export BIBBIDI_BALANCE_GAME_TYPES_LOCATION="file:src/test/resources/balance-game/test-types.json"
    ./gradlew bootRun
    ```

- 실행 명령어(`swagger ui` 작성 x)

    ```bash
    cd BE
    export SPRING_PROFILES_ACTIVE=dev
    export AUTH_JWT_SECRET="local-only-secret-value-at-least-32-bytes-long"
    export BIBBIDI_BALANCE_GAME_QUESTIONS_LOCATION="file:src/test/resources/balance-game/test-questions.json"
    export BIBBIDI_BALANCE_GAME_TYPES_LOCATION="file:src/test/resources/balance-game/test-types.json"
    ./gradlew bootRun -x test -x openapi3 -x generateSwaggerUIBibbidi -x copySwaggerUI
    ```

- 상태 확인: `http://localhost:8081/actuator/health`

### 프론트엔드

- `Node.js 24`, `pnpm 11` 필요
- `FE/.env.example`을 `FE/.env`로 복사 후 `BIBBIDI_API_PROXY_TARGET=http://localhost:8080`을 확인

```bash
pnpm install --frozen-lockfile
pnpm web
```

- 자세한 설정은 [FE/README.md](FE/README.md) 참고

## 핵심 기능

```mermaid
flowchart LR
    A[준비 목록 둘러보기] --> B[체크리스트에 담기]
    A --> C[AI에게 묻기]
    C --> B
    B --> D[일정 잡기]
    D --> E[진행·완료 처리]
    E --> F[진행률과 다가오는 일정 확인]
    F --> C
```

- **준비 목록(카탈로그)**
  - 로그인 없이 카테고리 → 단계 → 항목 순서로 둘러보기
- **소셜 로그인**
  - 카카오·구글 계정 지원
  - 약관 동의 시 로그인 전에 담아 둔 항목을 계정에 병합
- **체크리스트·일정**
  - 준비 목록의 항목이나 직접 만든 할 일을 담고 완료 처리
  - 할 일마다 날짜·시간·장소·메모 추가, 겹치는 일정 확인
- **AI 챗봇**
  - 내 체크리스트와 준비 목록 기준으로 답변·추천
  - 추천 카드에서 바로 항목 담기
  - 대화로 할 일의 상태·이름 변경과 삭제, 일정 추가·수정·완료·삭제. 변경 전에 내용을 알리고 동의를 받음
  - 새 항목 담기는 도구로 하지 않고, 사용자가 추천 카드를 눌렀을 때 기존 체크리스트 API에서 처리
- **밸런스게임**
  - 질문에 답해 유형 알아보기
- **의견 보내기**
  - 로그인 없이 좋았던 점과 아쉬운 점 남기기

## 기술 스택

- **백엔드(BE)**
  - Java 25, Spring Boot 4.1, Spring Data JPA, Spring Security, Spring AI 2.0, Flyway, Caffeine
  - DB : MySQL(운영), H2(개발·테스트)
  - AI 모델 : Amazon Bedrock Converse, OpenAI
- **프론트엔드(Frontend)**
  - React 19, TypeScript, Webpack, React Router, pnpm
- **앱(`APP/`)**
  - Kotlin Multiplatform, Jetpack Compose, SwiftUI
  - 현재 두 플랫폼에서 앱 이름을 띄우는 진입 화면만 구현
- **인프라(Infra)**
  - AWS EC2·S3·CloudFront·CodePipeline·CodeBuild·Lambda·SNS·CloudWatch
  - Docker Compose, Nginx
- **CI/CD**
  - GitHub Actions : BE CI/CD, 프론트엔드 CI
  - AWS CodePipeline : 프론트엔드 CD
- **관측**
  - Grafana, Prometheus, Loki, Tempo, Alloy
  - Grafana Cloud IRM(장애 대응·온콜)
  - Sentry, PostHog, Google Analytics
- **테스트**
  - JUnit, ArchUnit, Testcontainers, REST Docs, JaCoCo, PIT
  - Vitest, React Testing Library
  - k6

### 기술 선정 이유

- **Spring Boot 4.1**
  - 자동 설정·Starter·내장 Tomcat·Actuator로 개발과 운영 설정 부담 감소
  - Spring Data JPA, Spring Security, Validation 등을 같은 생태계에서 확장
  - Boot 3.5는 2026-06-30에 OSS 지원 종료, 4.0 대신 이미 GA인 4.1 채택
- **JDK 25**
  - Spring Boot 4 기준에 맞춰 선택, LTS가 아닌 JDK 26은 제외
  - Gradle 툴체인으로 팀원 로컬 환경과 관계없이 버전 고정
  - 툴체인 값만 바꿔 JDK 21로 빌드·기동되는 것을 확인
- **MySQL**
  - PostgreSQL은 커넥션 풀러를 따로 운영할 가능성이 있는데 관리할 인력이 없고, 주요 쿼리가 PK 조회와 짧은 트랜잭션 중심이라 제외
- **Spring AI**
  - AI 모델은 DB를 직접 볼 수 없으므로, 서버가 정해 둔 조회·변경 기능을 Tool Calling으로 호출
- **SSE(Server-Sent Events)**
  - 생성 중인 답변을 `delta` 이벤트 조각으로 바로 전달
  - `done`·`failure` 이벤트로 정상 완료와 실패 구분
- **Caffeine 로컬 캐시**
  - 서버가 1대이고 모든 사용자가 같은 카탈로그 값 하나를 받으므로 별도 Redis 없이 처리
- **Testcontainers MySQL**
  - H2만으로는 Flyway SQL과 실제 MySQL DDL, JPA 매핑의 일치를 보장할 수 없어 마이그레이션 검증에 사용
- **k6**
  - 오픈 소스이고 부가 기능이 필요 없어 상용 도구 제외
  - 로컬과 GitHub Actions runner의 구동 시간·메모리를 아끼려고 JVM 기반 도구 제외
  - Locust와 비교해, 기존에 쓰던 Grafana 도구와 지표 연동이 쉬운 k6 선택
- **`mysqldump` + binlog**
  - 확인 당시 DB가 약 1.16MiB로 작아, 별도 백업 도구 없이 파일을 직접 확인하고 SQL로 복구할 수 있는 조합부터 적용

## 시스템 아키텍처

- 개발 환경과 운영 환경 분리
- 두 환경 모두 AWS 서울 리전 사용

```mermaid
flowchart LR
    U([사용자]) --> CF[CloudFront]
    CF --> S3[(S3 정적 파일)]
    U --> NG

    subgraph APP[앱 서버 EC2 · Docker Compose]
        NG[Nginx<br/>TLS · rate limit] --> BE[Spring Boot]
        BE --> AL[Alloy]
    end

    BE --> DB[(MySQL<br/>운영: private subnet)]
    BE --> JEV[Jev<br/>요청 분류 · 차단]

    subgraph AI[AI 모델 3계층]
        LOW[LOW<br/>Qwen3 · Bedrock]
        MID[MEDIUM<br/>Luna · OpenAI]
        HIGH[HIGH<br/>Sol · Bedrock]
    end

    BE --> LOW & MID & HIGH
    BE --> OIDC[카카오 · 구글 OIDC]

    subgraph MON[모니터링 서버 EC2]
        PR[(Prometheus)]
        LO[(Loki)]
        TE[(Tempo)]
        GR[Grafana]
        GR -.-> PR & LO & TE
    end

    AL -- HTTPS + 수집 토큰 --> PR & LO & TE
    GR --> AL1[Discord · 당번 전화]
    CW[CloudWatch 경보] --> AL1
```

### AI 챗봇 흐름

```mermaid
flowchart LR
    A[사용자 요청과 대화 맥락] --> B[Jev 분류<br/>route + injection + hijack]
    B -->|인젝션·도메인 이탈| E[모델 호출 없이 고정 거절 문구]
    B --> C{요청 난도}
    C -->|단순 요청| Q[Qwen]
    C -->|일반 상담과 추천| L[GPT-6 Luna]
    C -->|복합 조건과 대화 이력 비교| S[GPT-6.1 Sol]
    C -->|분류가 모호함| U[한 단계 상위 등급]
    U -->|Qwen에서 상향| L
    U -->|Luna에서 상향| S
    B -->|Jev 호출 실패| S
```

| 경로 | Qwen | GPT-6 Luna | GPT-6.1 Sol |
| --- | --- | --- | --- |
| 운영 | Bedrock | Spring AI OpenAI | Bedrock |
| 품질 평가 | Bedrock | CLI | CLI |

- **혼합 요청** : 준비 관련 요청과 도메인 밖 요청이 섞이면 차단하지 않고 모델에 전달
- **모델 전환** : 답변 전송과 변경 도구 실행이 시작되기 전에 실패하면 다른 등급으로 재시도

### 배포 흐름

```mermaid
flowchart LR
    W[작업 브랜치] -- PR --> D[dev-be]
    D -- push --> DCD[개발 CD<br/>이미지 빌드]
    D -- 승격 PR --> R[release-be]
    H[hotfix 브랜치] -- PR --> R
    R -- push --> PCD[운영 CD<br/>블루그린]
```

- **백엔드**
  - 승격 배포는 개발 서버에서 검증한 이미지를 다시 빌드하지 않고 운영에 배포
  - hotfix만 새로 빌드
- **프론트엔드**
  - `dev-fe`, `release-fe`에 push하면 CodePipeline이 S3에 올리고 CloudFront 무효화
- **참고**
  - 이 사본 저장소에는 runner와 secrets가 없어 GitHub Actions 비활성화

## ERD

```mermaid
erDiagram
    users ||--o| checklists : owns
    users ||--o| social_identities : has
    users ||--o{ refresh_sessions : has
    users ||--o{ handoff_codes : issues
    users ||--o{ terms_agreements : agrees
    terms ||--o{ terms_agreements : agreed
    users ||--o{ chat_turns : asks
    categories ||--o{ steps : groups
    steps ||--o{ catalog_items : contains
    catalog_items ||--o{ precedences : orders
    checklists ||--o{ checklist_items : contains
    categories o|--o{ checklist_items : classifies
    catalog_items o|--o{ checklist_items : source
    checklist_items ||--o{ appointments : schedules

    users {
        bigint id PK
        varchar nickname
        varchar status
        varchar role
        date wedding_date
    }
    categories {
        bigint id PK
        varchar name
        int display_order UK
    }
    steps {
        bigint id PK
        bigint category_id FK
        varchar name
        int display_order
    }
    catalog_items {
        bigint id PK
        bigint step_id FK
        varchar title
        boolean essential
    }
    precedences {
        bigint id PK
        bigint item_id
        bigint preceding_item_id
    }
    checklists {
        bigint id PK
        bigint owner_id UK
    }
    checklist_items {
        bigint id PK
        bigint checklist_id
        bigint category_id
        bigint source_catalog_item_id
        varchar title
        varchar status
    }
    appointments {
        bigint id PK
        bigint checklist_item_id
        date appointment_date
        datetime start_time
        datetime end_time
        boolean is_done
        boolean done_by_checklist_item
    }
    social_identities {
        bigint id PK
        bigint user_id UK
        varchar provider
    }
    refresh_sessions {
        bigint id PK
        bigint user_id
        char family_id
        varchar token_hash UK
    }
    handoff_codes {
        bigint id PK
        bigint user_id
        varchar code_hash UK
    }
    oidc_auth_requests {
        bigint id PK
        varchar state_hash UK
        varchar nonce
    }
    terms {
        bigint id PK
        varchar code
        varchar version
        boolean required
    }
    terms_agreements {
        bigint id PK
        bigint user_id
        bigint terms_id
    }
    chat_turns {
        bigint id PK
        bigint user_id
        varchar conversation_id
        varchar model
        bigint duration_ms
    }
    feedbacks {
        bigint id PK
        varchar sentiment
        varchar content
    }
```

## 기술적 의사결정

### 운영 블루그린 배포

- **문제**
  - 기존 컨테이너를 먼저 중지하고 교체하면, 새 앱이 초기화되는 동안 처리할 앱이 없어 요청 실패
  - SSE로 답하는 챗봇은 중간에 끊기면 사용자가 답변을 끝까지 볼 수 없음
  - 되돌리는 것도 재배포라 컨테이너 기동과 헬스 확인 시간만큼 복구가 늦어짐
  - → Nginx가 BE 인스턴스 하나로 전달하는 기존 구조를 유지하면서, 배포 중에도 서비스를 유지해야 함
- **해결**
  - 롤링·카나리·블루그린 가운데 블루그린 선택
  - 배포 중에만 새 앱을 띄우고 준비를 확인한 뒤 전달 대상 변경
- **결과**
  - 대화 기억이 앱 메모리에 있어 교체 후 맥락이 이어지지 않음
  - 실제 챗봇 SSE의 전환 검증은 남아 있음

### 챗봇의 변경 도구와 서버 검증

- **문제**
  - 모델이 없는 항목을 추천하거나 하지 않은 작업을 했다고 답하면, 사용자가 준비 상황을 잘못 알게 됨
  - 대화로 체크리스트와 일정을 바꾸면, 잘못 판단한 모델이 원하지 않은 변경이나 삭제를 할 수 있음
  - → 대화로 변경은 맡기되, 대상과 시점을 제한해야 함
- **해결**
  - 사용자 ID는 모델이 아니라 서버가 `ToolContext`로 전달
  - 변경은 할 일의 상태·이름·삭제와 일정의 추가·수정·완료·삭제로 한정, 새 항목 담기는 추천 카드로 안내
  - 시스템 프롬프트와 도구 설명에 규칙 명시 : 변경 내용을 알리고, 다음 메시지에서 동의했을 때만 호출
  - 대상 ID는 `getMyChecklist`로 확인한 것만 사용하고, 도구가 오류 없이 끝났을 때만 변경했다고 안내하도록 지시
  - 변경 도구 실행이 시작된 요청은 실패해도 다른 모델로 재시도하지 않음
- **결과**
  - 변경이 성공하면 서버가 SSE로 갱신 이벤트 전송
  - 동의 확인은 프롬프트와 도구 설명의 지시에 의존

### 선후관계 대신 단계 순서를 택한 데이터 모델

- **문제**
  - 항목 사이의 선후관계 그래프를 두면 순환 검사와 삭제 시 정리를 계속 책임져야 함
  - 그런데 앞선 작업을 하지 않아도 다음 작업을 막지 않는 서비스라, 그 비용으로 얻는 것이 적음
  - → 서비스 특성에 맞는 단순한 순서 표현이 필요
- **해결**
  - 카테고리 → 단계 → 항목과 각 `display_order`로만 순서 표현
- **결과**
  - 선후관계 그래프를 유지하지 않음
  - 초기에 만든 `precedences` 테이블은 스키마에만 남아 있음

### 자체 모니터링 서버 전환과 별도 감시

- **문제**
  - 자체 모니터링 서버 한 대가 메트릭·로그·트레이스 저장과 장애 알림을 모두 담당
  - 장애 알림을 맡는 서버가 죽으면 알림도 함께 멈춰, 서비스 장애를 아무도 모를 수 있음
  - → 모니터링 서버의 장애는 바깥에서 감지해야 함
- **해결**
  - 2026년 10월 8일 메트릭·로그·트레이스 저장을 Grafana Cloud에서 자체 모니터링 서버로 전환
  - CloudWatch 상태 검사 경보로 모니터링 서버를 따로 감시
  - Critical 알림은 당번 전화와 Discord, Warning 알림은 Discord로만 전송
- **결과**
  - Grafana Cloud는 온콜 도구인 IRM에만 사용

## 트러블슈팅

### 항목 담기 API 지연

- **문제**
  - API마다 가상 사용자 1,000명을 투입한 부하 테스트에서 항목 담기 API의 응답 시간 p95가 4초를 넘어, 요청의 5%는 그보다 오래 걸림
  - 항목 담기는 준비 목록을 자기 할 일로 옮기는 핵심 행동이라, 사용자가 누를 때마다 수 초를 기다릴 수 있음
  - 담을 항목이 이미 정해져 있는데도 전체 카탈로그를 읽어 불필요한 DB 조회와 객체 처리 비용 발생
  - → 응답에 필요한 만큼만 읽어 지연을 줄여야 함
- **해결**
  - 전체 카탈로그를 읽고 Java에서 필요한 항목을 고르던 경로 제거
  - 요청한 항목만 ID로 조회하도록 변경
- **결과**
  - p95 4,034ms → 2,662ms, p99 5,778ms → 4,605ms
  - 처리 요청 13,915건 → 16,626건
  - 전후 1회씩 비교이며, 같은 실행에서 약관 조회 p95는 4,989ms → 5,528ms로 증가

### 부하 테스트 중 연결 실패

- **문제**
  - 부하 테스트에서 Nginx 연결 한도 부족 경고와 API 연결 실패 2,562건 발생
  - 연결이 실패한 요청은 앱에 닿지 못해, 사용자의 조회·저장이 그대로 실패
  - 연결 실패가 섞이면 API 처리 성능을 따로 판단하기 어려움
  - → API 로직을 개선하기 전에 몰리는 연결부터 받아들여야 함
- **해결**
  - 부하 환경 Nginx의 `worker_connections`를 1,024 → 4,096으로 확대
  - 파일 열기 한도 `nofile`을 8,192로 조정
  - 부하 시작 전에 설정 적용 여부를 검사
- **결과**
  - 대상 API의 연결 실패 2,562건 → 0건
  - 응답 시간과 처리량 개선은 확인하지 못해 API별 조회 최적화를 이어서 진행

### 챗봇 SSE 응답 헤더 손상으로 502

- **문제**
  - 챗봇 부하 테스트에서 간헐적으로 502 발생, Nginx가 깨진 응답 헤더를 거부
  - 사용자는 챗봇 답변 대신 오류를 받음
  - AI 요청 실패를 주입하지 않아도 로컬에서 10,965건 중 3건의 헤더 손상이 재현되어, 정상 요청에서도 일어나는 문제
  - → 손상 원인을 좁히고 502를 없애야 함
- **해결**
  - 보안 헤더를 작성하는 경로가 SSE 전송과 겹치는 것을 원인으로 추정
  - 보안 헤더를 요청 스레드에서 먼저 쓰도록 변경
- **결과**
  - 로컬 Nginx 경유 60초 측정에서 실행마다 1~5건씩 나오던 오류가 두 번 모두 0건
  - 겹치는 코드 경로는 Spring 소스로 직접 확인하지 못해 원인은 추정으로 남음

### 챗봇 답변 품질 목표 미달

- **문제**
  - 모든 지표 4점 이상이 목표인데 평가 80건 중 12건이 미달
  - 특히 요청 충족도 지표는 10건 중 5건, 서비스 범위 준수 지표는 4건이 미달해, 요청을 다 채우지 못하거나 서비스 범위를 벗어난 답변이 나옴
  - 평가의 답변 생성이 서비스와 다른 입력을 써서, 평가 결과가 실제 서비스를 대변하지 못함
  - → 서비스와 같은 경로로 평가하면서 미달을 줄여야 함
- **해결**
  - 평가 경로를 서비스 경로로 통일
  - 시스템 프롬프트 개선
- **결과**
  - 목표 미달 12건 → 6건
  - 운영 모델 대신 Codex·Claude CLI로 측정
  - 새로 나빠진 평가 4건, 평균 입력 토큰 23.6% 증가

### 배포 실패 시 서비스 복구

- **문제**
  - 새 버전이 준비되지 않거나 전환에 실패하면, 사용자 요청을 받을 정상 앱이 없어질 수 있음
  - → 전환에 실패해도 기존 버전이 계속 서비스하도록 복구해야 함
- **해결**
  - 블루그린 전환과 복구 스크립트 구성
  - 실서버에 실패를 주입해 복구 동작 검증
- **결과**
  - 복구 구간의 외부 HTTPS 요청 55개 모두 성공
  - PC 한 대에서 본 표본이라 순간 중단이 없었다고 보장하지는 않음

### CI의 BE 테스트 시간

- **문제**
  - CI에서 BE 테스트의 시간 비중이 크고, 테스트 단계 중앙값이 177초
  - 변경을 올릴 때마다 결과 확인과 병합이 그만큼 늦어짐
  - → 검증 범위는 유지하면서 테스트 단계 시간을 줄여야 함
- **해결**
  - 결과 캐시, 클래스 병렬 실행, ARM runner 도입
- **결과**
  - 테스트 단계 중앙값이 이전 7회 기준 177초에서 변경 후 1회 기준 82초로 감소

### 오래된 로그로 인한 Loki 수집 거부 경고

- **문제**
  - 로그가 끊긴 컨테이너는 Alloy가 다시 연결할 때마다 마지막 줄을 다시 읽음
  - Loki는 7일 넘은 줄을 거부하므로, 그때마다 수집 거부 경고가 울림
  - 새 로그 유실이 아닌데도 경고가 반복되면 실제 수집 문제를 가려내기 어려움
  - → 거부될 줄은 보내기 전에 걸러야 함
- **해결**
  - 6일 넘은 로그는 전송 전에 버리도록 설정
  - 배포 서버 디스크를 매일 정리
- **결과**
  - 정량 결과는 따로 기록하지 않음

## 테스트 전략

- 각 계층이 책임지는 규칙을 가장 가까운 작은 테스트에서 검증
- 외부 서비스의 실제 호출은 기본 테스트에서 제외
- 자세한 기준 : [docs/convention/test-strategy.md](docs/convention/test-strategy.md)

### BE

- **Domain** : Spring 없이 상태 전이와 불변식을 단위 테스트
- **Service** : 대역을 쓴 단위 테스트, 여러 저장소의 롤백은 H2 통합 테스트로 확인
- **Repository** : `@DataJpaTest`와 H2로 검증
- **Controller** : MockMvc로 HTTP 계약·입력 검증·인가 확인, REST Docs 생성
- **동시 요청** : 클래스 단위 트랜잭션 없이 실행해 `UNIQUE` 제약 위반 재현
- **아키텍처** : ArchUnit으로 계층 의존 방향과 테스트 작성 규칙 검사
- **마이그레이션** : Testcontainers MySQL로 검증, Docker가 없으면 건너뜀
- **AI 답변 품질** : 실제 모델을 호출하는 `aiEvaluationTest`를 수동 실행
- **빌드 실패 기준** : `check` 태스크
  - JaCoCo 전체 커버리지 70% 미만
  - PR에서 변경한 운영 클래스의 PIT 변이 점수 90% 미만

### 프론트엔드

- **도구** : Vitest, React Testing Library, jsdom
- **검증 대상** : 모델, 저장소, API 경계, 훅, 화면
- **주요 확인 상황**
  - 저장 후 재조회 실패
  - 로그인 병합 실패
  - 사용자 전환 뒤 늦은 응답
  - SSE 청크 경계
  - 분석·오류 추적 전 개인정보 정제
- **제외** : 실제 BE까지 연결하는 E2E, 실기기 렌더링

### 부하

- k6 시나리오 : [Infra/k6](Infra/k6/README.md)
- 부하 환경 구성 : [Infra/loadtest](Infra/loadtest/README.md)

## AI 활용 기록

### 1. 최초 도입

처음에는 객체지향 설계 원칙처럼 팀에서 중요하게 여기는 코드 작성 기준을 공통 하네스로 묶어 관리했습니다. 이슈가 없으면 구현을 시작하지 못하도록 Hook으로 강제했고 AI로 이슈를 만들 때는 Grill Me를 써서 AI가 개발자에게 질문하며 요구사항을 구체화하게 했습니다. PR을 올리면 AI 리뷰봇이 변경된 코드와 diff를 읽고 코드 결함이나 설계 문제를 검토해 변경 라인에 댓글로 남겼으며 나중에 작업 기록을 분석해 하네스를 개선하려고 대화와 작업 내역을 `.devlog`에 기록했습니다.

### 2. 도입 후 겪은 불편함

막상 써 보니 하네스를 두어도 AI 코드 품질이 일정하지 않았습니다. AI가 길게 써 내려간 이슈·PR 문서도 정작 팀원들이 읽지 않아 작성 비용만 줄었을 뿐 읽고 검증하는 부담이 오히려 커졌습니다. 게다가 `.devlog`의 과거 코드 변경 기록까지 PR diff에 포함되어 리뷰 대상이 되면서 AI 리뷰봇이 이미 고쳐진 코드를 현재 코드로 오인해 불필요한 리뷰를 남기기도 했습니다. 하네스를 개선하려고 남긴 기록과 강제한 규칙 때문에 팀원이 각자 원하는 방식으로 AI를 쓰기 어려웠습니다.

### 3. 작업보다 리뷰를 돕는 방향으로 전환

지금은 코드 작성 방식을 팀원 각자의 자율에 맡기고 에러 처리처럼 팀 전체가 반드시 지켜야 하는 최소한의 컨벤션만 남겼습니다. 구현 전에 이슈 생성을 강제하던 Hook과 `.devlog` 기록용 Development Logger 및 관련 Hook도 제거했으며 이슈·PR 본문 템플릿을 간소화하는 대신 PR 리뷰 단계에서 이슈 연결 여부를 검사합니다. AI가 구현 중에 내린 중요한 판단은 이슈에 기록하게 하고 사람이 읽기 쉽도록 글의 근거·간결성·형식도 함께 검토하게 바꿨습니다.

리뷰봇은 사전 검사와 AI 코드 리뷰의 두 단계로 나눴습니다. 1차 사전 검사(PR 생성 시)에서는 이슈 연결 여부, 이슈·PR 본문의 최소 분량, 비밀정보 노출, 프롬프트 인젝션 의심 요소, 리뷰봇 자체의 변경 여부 등을 검사하며 통과한 PR만 다음 단계로 넘어갑니다. 이어지는 2차 AI 리뷰에서는 PR의 실제 코드 변경을 검토해 발견한 문제를 심각도로 구분하고 변경 라인에 댓글로 남기며 특정 라인에 연결하기 어려운 문제와 설계 질문은 PR 전체 요약 댓글로 남깁니다. 최종적으로는 AI의 지적을 그대로 받아들이지 않고 사람이 변경 사항과 리뷰 내용을 확인합니다.

### 4. ArchUnit 아키텍처 검증

- 계층 의존 방향 검사
- 테스트 작성 규칙 검사

### 5. 커버리지·변이 테스트 게이트

- `check` 태스크에서 아래 기준에 미달하면 빌드 실패
  - JaCoCo 전체 커버리지 70% 미만
  - PR에서 변경한 운영 클래스의 PIT 변이 점수 90% 미만

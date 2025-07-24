# ERD

<img width="1182" height="823" alt="image" src="https://github.com/user-attachments/assets/59f5a6ab-3f4d-4e82-921c-a4b975bd280e" />


### DB 설계

ERD 접속 링크 :[https://aquerytool.com/aquerymain/index/?rurl=b42e1526-f593-4d8e-9d0e-b4cc5eb650f8](https://aquerytool.com/aquerymain/index/?rurl=b42e1526-f593-4d8e-9d0e-b4cc5eb650f8)

비밀번호 : jcqnjf

# 회계 거래 자동분류 시스템 ERD 테이블 설계서

### 현재 구현 (과제 최적화 버전)

**목적**: 빠른 개발과 단순한 구조로 과제 요구사항 충족

- **읽기 최적화**: 대시보드 조회 성능을 위한 비정규화
- **단순한 관계**: 복잡한 JOIN 최소화
- **개발 효율성**: 빠른 프로토타이핑과 구현

### 미래 확장 (AI/머신러닝 고려 버전)

**목적**: 거래처 유사도 분석, AI 학습, 확장성 고려

- **데이터 정규화**: 거래처 정보의 중복 제거
- **유사도 분석**: 거래처명의 정규화 및 매칭 알고리즘 지원
- **학습 데이터**: AI 모델 훈련을 위한 로그 및 버전 관리

---

## 현재 구현 (과제 버전) - 6개 테이블

### 1. company (회사 정보)

```sql
CREATE TABLE company (
    company_id      VARCHAR(50)     NOT NULL,      -- 회사 고유 식별자
    company_name    VARCHAR(100)    NOT NULL,      -- 회사명
    created_at      TIMESTAMP       DEFAULT CURRENT_TIMESTAMP,
    PRIMARY KEY (company_id)
);

```

**역할**: 다중 회사 지원을 위한 기본 테이블

### 2. category (계정과목)

```sql
CREATE TABLE category (
    category_id      VARCHAR(50)     NOT NULL,     -- 카테고리 고유 식별자
    company_id       VARCHAR(50)     NOT NULL,     -- 소속 회사 (FK)
    category_name    VARCHAR(100)    NOT NULL,     -- 카테고리명
    created_at       TIMESTAMP       DEFAULT CURRENT_TIMESTAMP,
    PRIMARY KEY (category_id),
    FOREIGN KEY (company_id) REFERENCES company(company_id)
);

```

**역할**: 회사별 계정과목 정의 (매출, 식비, 교통비 등)

### 3. merchant_keyword (거래처 키워드)

```sql
CREATE TABLE merchant_keyword (
    keyword_id     BIGSERIAL       NOT NULL,      -- 키워드 고유 식별자
    company_id     VARCHAR(50)     NOT NULL,      -- 소속 회사 (FK)
    category_id    VARCHAR(50)     NOT NULL,      -- 연결된 카테고리 (FK)
    keyword        VARCHAR(200)    NOT NULL,      -- 실제 키워드
    created_at     TIMESTAMP       DEFAULT CURRENT_TIMESTAMP,
    PRIMARY KEY (keyword_id),
    FOREIGN KEY (company_id) REFERENCES company(company_id),
    FOREIGN KEY (category_id) REFERENCES category(category_id),
    UNIQUE (company_id, category_id, keyword)
);

```

**역할**: 회사별 키워드-카테고리 매핑 (스타벅스 → 복리후생비)

### 4. transaction (거래 내역)

```sql
CREATE TABLE transaction (
    tx_id          BIGSERIAL       NOT NULL,      -- 거래 고유 식별자
    tx_datetime    TIMESTAMP       NOT NULL,      -- 거래일시
    description    TEXT            NOT NULL,      -- 거래 내용
    deposit        BIGINT          DEFAULT 0,     -- 입금액
    withdraw       BIGINT          DEFAULT 0,     -- 출금액
    balance        BIGINT          NOT NULL,      -- 거래 후 잔액
    branch_info    VARCHAR(200),                  -- 거래점 정보
    merchant_id    BIGINT,                        -- 거래처 ID (확장용)
    created_at     TIMESTAMP       DEFAULT CURRENT_TIMESTAMP,
    PRIMARY KEY (tx_id)
);

```

**역할**: 은행 거래 내역 원본 데이터 저장

### 5. classified_transaction (분류된 거래)

```sql
CREATE TABLE classified_transaction (
    tx_id              BIGINT          NOT NULL,  -- 거래 ID (FK)
    company_id         VARCHAR(50)     NOT NULL,  -- 분류된 회사 (FK)
    company_name       VARCHAR(100)    NOT NULL,  -- 회사명 (비정규화)
    category_id        VARCHAR(50)     NOT NULL,  -- 분류된 카테고리 (FK)
    category_name      VARCHAR(100)    NOT NULL,  -- 카테고리명 (비정규화)
    matched_keyword    VARCHAR(200)    NOT NULL,  -- 매칭된 키워드
    classified_at      TIMESTAMP       DEFAULT CURRENT_TIMESTAMP,
    PRIMARY KEY (tx_id),
    FOREIGN KEY (tx_id) REFERENCES transaction(tx_id),
    FOREIGN KEY (company_id) REFERENCES company(company_id),
    FOREIGN KEY (category_id) REFERENCES category(category_id)
);

```

**역할**: 성공적으로 분류된 거래 저장 (대시보드 조회 최적화)

### 6. unclassified_transaction (미분류 거래)

```sql
CREATE TABLE unclassified_transaction (
    tx_id          BIGINT       NOT NULL,         -- 거래 ID (FK)
    reason         TEXT,                          -- 미분류 사유
    reviewed       BOOLEAN      DEFAULT FALSE,    -- 검토 여부
    reviewed_at    TIMESTAMP,                     -- 검토일시
    PRIMARY KEY (tx_id),
    FOREIGN KEY (tx_id) REFERENCES transaction(tx_id)
);

```

**역할**: 분류 실패한 거래 관리 및 수동 검토 지원

---

## 미래 확장 버전 - 11개 테이블

### 핵심 개선사항

1. **거래처 정규화**: `merchant` 테이블로 거래처 정보 분리
2. **키워드 공통화**: `keyword` 테이블로 키워드 중복 제거
3. **유사도 분석**: `keyword_merchant_link` 테이블로 AI 학습 지원
4. **로그 관리**: `transaction_log` 테이블로 분류 이력 추적

### merchant (거래처 정보)

```sql
CREATE TABLE merchant (
    merchant_id    BIGSERIAL    NOT NULL,
    name           VARCHAR      NOT NULL,         -- 원본 거래처명
    normalized     VARCHAR,                       -- 정규화된 이름 (AI 처리용)
    created_at     TIMESTAMP    DEFAULT CURRENT_TIMESTAMP,
    PRIMARY KEY (merchant_id)
);

```

**목적**: 거래처명의 정규화 및 중복 제거

### keyword (공통 키워드)

```sql
CREATE TABLE keyword (
    keyword_id    BIGSERIAL    NOT NULL,
    keyword       VARCHAR      NOT NULL,         -- 키워드
    created_at    TIMESTAMP    DEFAULT CURRENT_TIMESTAMP,
    PRIMARY KEY (keyword_id)
);

```

**목적**: 키워드 중복 제거 및 전사 키워드 관리

### keyword_merchant_link (거래처-키워드 유사도)

```sql
CREATE TABLE keyword_merchant_link (
    link_id         BIGSERIAL    NOT NULL,
    keyword_id      BIGINT       NOT NULL,      -- 키워드 (FK)
    merchant_id     BIGINT       NOT NULL,      -- 거래처 (FK)
    similarity      FLOAT        DEFAULT 0,     -- 유사도 점수
    matched_by      VARCHAR,                    -- 매칭 방법 (exact, fuzzy, ai)
    rule_version    VARCHAR,                    -- 규칙 버전
    created_at      TIMESTAMP    DEFAULT CURRENT_TIMESTAMP,
    PRIMARY KEY (link_id),
    FOREIGN KEY (keyword_id) REFERENCES keyword(keyword_id),
    FOREIGN KEY (merchant_id) REFERENCES merchant(merchant_id)
);

```

**목적**: AI 기반 거래처명 유사도 분석 및 학습 데이터 축적

### transaction_log (분류 로그)

```sql
CREATE TABLE transaction_log (
    log_id             BIGSERIAL    NOT NULL,
    tx_id              BIGINT       NOT NULL,   -- 거래 ID (FK)
    category_id        VARCHAR      NOT NULL,   -- 분류된 카테고리 (FK)
    matched_keyword    VARCHAR,                 -- 매칭된 키워드
    classifier_type    VARCHAR,                 -- 분류기 타입 (rule, ml, manual)
    rule_version       VARCHAR,                 -- 규칙 버전
    created_by         VARCHAR,                 -- 분류자 (system, user_id)
    created_at         TIMESTAMP    DEFAULT CURRENT_TIMESTAMP,
    PRIMARY KEY (log_id),
    FOREIGN KEY (tx_id) REFERENCES transaction(tx_id),
    FOREIGN KEY (category_id) REFERENCES category(category_id)
);

```

**목적**: 분류 이력 추적 및 모델 성능 분석

---

## ERD 관계도

### 현재 구조 (과제 버전)

```mermaid
erDiagram
    company ||--o{ category : "has"
    company ||--o{ merchant_keyword : "has"
    company ||--o{ classified_transaction : "classifies"

    category ||--o{ merchant_keyword : "mapped_to"
    category ||--o{ classified_transaction : "categorizes"

    transaction ||--o| classified_transaction : "classified_as"
    transaction ||--o| unclassified_transaction : "failed_as"

    company {
        varchar company_id PK
        varchar company_name
        timestamp created_at
    }

    category {
        varchar category_id PK
        varchar company_id FK
        varchar category_name
        timestamp created_at
    }

    merchant_keyword {
        bigserial keyword_id PK
        varchar company_id FK
        varchar category_id FK
        varchar keyword
        timestamp created_at
    }

    transaction {
        bigserial tx_id PK
        timestamp tx_datetime
        text description
        bigint deposit
        bigint withdraw
        bigint balance
        varchar branch_info
        timestamp created_at
    }

    classified_transaction {
        bigint tx_id PK,FK
        varchar company_id FK
        varchar company_name
        varchar category_id FK
        varchar category_name
        varchar matched_keyword
        timestamp classified_at
    }

    unclassified_transaction {
        bigint tx_id PK,FK
        text reason
        boolean reviewed
        timestamp reviewed_at
    }

```

### 미래 확장 구조


<img width="2109" height="977" alt="image 1" src="https://github.com/user-attachments/assets/552d3f50-5a68-4d41-87b3-3d76c6676283" />


ERD URL : [https://aquerytool.com/aquerymain/index/?rurl=4fa25a2e-348d-49ba-afc8-b7504a3869f4](https://aquerytool.com/aquerymain/index/?rurl=4fa25a2e-348d-49ba-afc8-b7504a3869f4)

비밀번호  z771u1

```mermaid
erDiagram
    company ||--o{ branch : "has"
    company ||--o{ category : "has"
    company ||--o{ keyword_category_mapping : "configures"
    
    branch ||--o{ transaction : "processes"
    
    transaction ||--o| transaction_category : "classified_as"
    transaction ||--o| unclassified_transaction : "failed_as"
    transaction ||--o{ transaction_log : "logs"
    
    keyword ||--o{ keyword_category_mapping : "mapped_to"
    keyword ||--o{ keyword_merchant_link : "linked_to"
    
    merchant ||--o{ keyword_merchant_link : "matched_with"
    
    category ||--o{ keyword_category_mapping : "accepts"
    category ||--o{ transaction_category : "categorizes"
    category ||--o{ transaction_log : "logs"
    
    company {
        varchar company_id PK
        varchar company_name
        timestamp created_at
        timestamp updated_at
    }
    
    branch {
        bigserial branch_id PK
        varchar company_id FK
        varchar branch_name
        varchar location
        timestamp created_at
    }
    
    merchant {
        bigserial merchant_id PK
        varchar name
        varchar normalized
        timestamp created_at
    }
    
    keyword {
        bigserial keyword_id PK
        varchar keyword
        timestamp created_at
    }
    
    category {
        varchar category_id PK
        varchar company_id FK
        varchar category_name
        timestamp created_at
    }
    
    transaction {
        bigserial tx_id PK
        timestamp tx_datetime
        text description
        bigint deposit
        bigint withdraw
        bigint balance
        bigint branch_id FK
        timestamp created_at
    }
    
    transaction_category {
        bigint tx_id PK,FK
        varchar category_id FK
        varchar matched_keyword
        timestamp classified_at
    }
    
    keyword_category_mapping {
        bigint keyword_id PK,FK
        varchar category_id PK,FK
        varchar company_id PK,FK
        int priority
        timestamp created_at
    }
    
    keyword_merchant_link {
        bigserial link_id PK
        bigint keyword_id FK
        bigint merchant_id FK
        float similarity
        varchar matched_by
        varchar rule_version
        timestamp created_at
    }
    
    transaction_log {
        bigserial log_id PK
        bigint tx_id FK
        varchar category_id FK
        varchar matched_keyword
        varchar classifier_type
        varchar rule_version
        varchar created_by
        timestamp created_at
    }
    
    unclassified_transaction {
        bigint tx_id PK,FK
        text reason
        varchar reviewed_by
        boolean resolved
        timestamp resolved_at
    }
    
    elasticsearch_sync {
        bigserial sync_id PK
        varchar table_name
        bigint record_id
        varchar index_name
        varchar document_id
        varchar sync_status
        int sync_attempt
        timestamp last_sync_at
        text error_message
        timestamp created_at
    }

```

---

## 설계 비교 분석

### 현재 구현의 장점

| 구분 | 현재 버전 | 장점 |
| --- | --- | --- |
| **개발 속도** | 6개 테이블 | 빠른 프로토타이핑 |
| **쿼리 성능** | 비정규화 적용 | 대시보드 조회 최적화 |
| **복잡도** | 단순한 관계 | 이해하기 쉬운 구조 |
| **JOIN 연산** | 최소화 | 메모리 효율적 |

### 미래 확장의 장점

| 구분 | 확장 버전 | 장점 |
| --- | --- | --- |
| **확장성** | 11개 테이블 | 유연한 확장 가능 |
| **데이터 품질** | 정규화 적용 | 중복 제거, 일관성 |
| **AI 지원** | 유사도 테이블 | 머신러닝 학습 데이터 |
| **추적성** | 로그 테이블 | 완전한 감사 추적 |

---

## 인덱스 전략

### 현재 구현 인덱스

```sql
-- 거래 날짜별 조회 최적화
CREATE INDEX idx_transaction_datetime ON transaction(tx_datetime DESC);

-- 회사별 분류 결과 조회 최적화
CREATE INDEX idx_classified_company_date ON classified_transaction(company_id, classified_at DESC);

-- 키워드 검색 최적화
CREATE INDEX idx_merchant_keyword_search ON merchant_keyword(company_id, keyword);
CREATE INDEX idx_merchant_keyword_category ON merchant_keyword(company_id, category_id);

-- 미분류 거래 관리 최적화
CREATE INDEX idx_unclassified_reviewed ON unclassified_transaction(reviewed, reviewed_at);

-- 중복 방지
CREATE UNIQUE INDEX uk_merchant_keyword_unique ON merchant_keyword(company_id, category_id, keyword);

```

### 미래 확장 인덱스 (추가)

```sql
-- 거래처 정규화명 검색
CREATE INDEX idx_merchant_normalized ON merchant(normalized);

-- 유사도 기반 매칭 최적화
CREATE INDEX idx_keyword_merchant_similarity ON keyword_merchant_link(similarity DESC, keyword_id);

-- 분류 로그 분석
CREATE INDEX idx_transaction_log_analysis ON transaction_log(classifier_type, rule_version, created_at);

-- 키워드 우선순위 정렬
CREATE INDEX idx_keyword_mapping_priority ON keyword_category_mapping(company_id, priority DESC);

```

---

## 성능 최적화 고려사항

### 현재 구현 최적화

1. **읽기 최적화**: `classified_transaction`에 회사명, 카테고리명 비정규화
2. **인덱스 최적화**: 날짜, 회사별 조회 패턴에 맞는 복합 인덱스
3. **파티셔닝**: 거래 데이터의 월별/연별 파티셔닝 고려

### 미래 확장 최적화

1. **캐싱 전략**: 키워드-거래처 매칭 결과 캐싱
2. **배치 처리**: 유사도 계산의 비동기 배치 처리
3. **압축 저장**: 로그 데이터의 압축 저장 및 아카이빙

---
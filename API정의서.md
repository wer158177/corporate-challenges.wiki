# api 정의서

# 회계 거래 자동분류 시스템 API 문서

## 개요

은행 거래 내역 CSV 파일과 분류 규칙 JSON 파일을 업로드하여 거래를 자동으로 분류하고, 회사별로 분류된 거래 내역을 조회할 수 있는 시스템입니다.

## 주요 기능

- **F-01**: rules.json 업로드 및 파싱
- **F-02**: 거래 내역(CSV) 업로드
- **F-03**: 거래 내역 자동 분류
- **F-04**: 분류 실패 처리 (미분류 저장)
- **F-05**: 중복 거래 방지 처리
- **F-06**: 분류 결과 조회 API
- **F-07**: 미분류 거래 조회 API
- **F-08**: 분류 요약 조회 API

## Base URL

```
http://localhost:8080/api/v1/accounting
```

---

## 업로드 API

### 1. CSV/JSON 파일 처리

거래 내역 CSV 파일과 분류 규칙 JSON 파일을 동시에 업로드하여 자동 분류를 실행합니다.

**Endpoint:**

```
POST /process

```

**Content-Type:** `multipart/form-data`

**Request Body:**

| 필드명 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| transactions | file | ✅ | 거래 내역 CSV 파일 |
| rules | file | ✅ | 분류 규칙 JSON 파일 |

**Example Request:**

```bash
curl --location 'http://localhost:8080/api/v1/accounting/process' \
--form 'transactions=@"transactions.csv"' \
--form 'rules=@"rules.json"'

```

**CSV 파일 형식 예시:**

```
거래일시,적요,입금액,출금액,거래후잔액,거래점
2025-07-20 13:45:11,스타벅스 강남2호점,0,5500,994500,강남지점
2025-07-20 15:12:30,(주)배달의민족,0,25000,969500,강남지점
2025-07-21 09:30:00,네이버페이(주),150000,0,1107000,온라인

```

**JSON 규칙 파일 형식 예시:**

```json
{
  "companies": [
    {
      "company_id": "com_1",
      "company_name": "A 커머스",
      "categories": [
        {
          "category_id": "cat_101",
          "category_name": "매출",
          "keywords": ["네이버페이", "쿠팡"]
        },
        {
          "category_id": "cat_102",
          "category_name": "식비",
          "keywords": ["배달의민족", "김밥천국"]
        }
      ]
    }
  ]
}

```

**Response (200 OK):**

```
처리 완료

```

**처리 로직:**

1. rules.json 파싱 → 회사/카테고리/키워드 정보를 DB에 저장
2. CSV 파싱 → 거래 내역을 내부 객체로 변환
3. 중복 거래 필터링 → 동일한 거래(날짜+내용+금액) 제거
4. 자동 분류 실행 → 키워드 매칭을 통한 카테고리 분류
5. 결과 저장 → 분류 성공/실패에 따라 각각 다른 테이블에 저장

---

## 조회 API

### 2. 회사별 분류된 거래 내역 조회

특정 회사의 성공적으로 분류된 모든 거래 내역을 조회합니다.

**Endpoint:**

```
GET /records?companyId={companyId}

```

**Parameters:**

| 파라미터 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| companyId | string | ✅ | 회사 고유 식별자 |

**Example Request:**

```bash
curl --location 'http://localhost:8080/api/v1/accounting/records?companyId=com_1' \

```

**Response (200 OK):**

```json
[
  {
    "occurredAt": "2025-07-20T15:12:30",
    "description": "(주)배달의민족",
    "deposit": 0,
    "withdraw": 25000,
    "category": {
      "id": "cat_102",
      "name": "식비"
    }
  },
  {
    "occurredAt": "2025-07-21T09:30:00",
    "description": "네이버페이(주)",
    "deposit": 150000,
    "withdraw": 0,
    "category": {
      "id": "cat_101",
      "name": "매출"
    }
  }
]

```

---

### 3. 미분류 거래 조회

분류에 실패한 거래 내역을 조회합니다.

**Endpoint:**

```
GET /unclassified?companyId={companyId}

```

**Parameters:**

| 파라미터 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| companyId | string | ✅ | 회사 고유 식별자 |

**Example Request:**

```bash
curl --location 'http://localhost:8080/api/v1/accounting/unclassified?companyId=com_2' \

```

**Response (200 OK):**

```json
[
  {
    "occurredAt": "2025-07-21T21:00:15",
    "description": "개인용도 이체",
    "deposit": 0,
    "withdraw": 100000
  }
]

```

**미분류 사유:**

- 매칭되는 키워드가 없는 경우
- 거래 설명(description)이 누락된 경우
- 해당 회사의 분류 규칙이 없는 경우

---

### 4. 전체 수입/지출 요약

회사의 전체 수입과 지출 합계를 조회합니다.

**Endpoint:**

```
GET /summary/total/{companyId}

```

**Parameters:**

| 파라미터 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| companyId | string | ✅ | 회사 고유 식별자 (Path Variable) |

**Example Request:**

```bash
curl --location 'http://localhost:8080/api/v1/accounting/summary/total/com_1' \

```

**Response (200 OK):**

```json
{
  "categoryId": "TOTAL",
  "categoryName": "전체",
  "totalIncome": 400000,
  "totalExpenditure": 111000
}

```

---

### 5. 카테고리별 수입/지출 요약

회사의 각 카테고리별 수입과 지출을 분류하여 조회합니다.

**Endpoint:**

```
GET /summary/categories/{companyId}

```

**Parameters:**

| 파라미터 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| companyId | string | ✅ | 회사 고유 식별자 (Path Variable) |

**Example Request:**

```bash
curl --location 'http://localhost:8080/api/v1/accounting/summary/categories/com_1' \

```

**Response (200 OK):**

```json
[
  {
    "categoryId": "cat_101",
    "categoryName": "매출",
    "totalIncome": 400000,
    "totalExpenditure": 0
  },
  {
    "categoryId": "cat_102",
    "categoryName": "식비",
    "totalIncome": 0,
    "totalExpenditure": 33000
  },
  {
    "categoryId": "cat_103",
    "categoryName": "사무용품비",
    "totalIncome": 0,
    "totalExpenditure": 78000
  }
]

```

---

## 데이터 모델

### 응답 필드 설명

**거래 내역 (Transaction)**

- `occurredAt`: 거래 발생 일시 (ISO 8601 형식)
- `description`: 거래 내용/적요
- `deposit`: 입금액 (원 단위, 0 이상)
- `withdraw`: 출금액 (원 단위, 0 이상)
- `category.id`: 분류된 카테고리 ID
- `category.name`: 분류된 카테고리명

**요약 정보 (Summary)**

- `categoryId`: 카테고리 고유 식별자
- `categoryName`: 카테고리명
- `totalIncome`: 총 수입 합계 (원 단위)
- `totalExpenditure`: 총 지출 합계 (원 단위)

---

## 사용 시나리오

### 시나리오 1: 새로운 거래 데이터 처리

```bash
# 1. CSV와 JSON 파일 업로드하여 자동 분류 실행
POST /api/v1/accounting/process

# 2. 분류 결과 확인
GET /api/v1/accounting/records?companyId=com_1

# 3. 미분류된 거래 확인
GET /api/v1/accounting/unclassified?companyId=com_1

```

### 시나리오 2: 재무 현황 분석

```bash
# 1. 전체 수입/지출 현황 확인
GET /api/v1/accounting/summary/total/com_1

# 2. 카테고리별 세부 분석
GET /api/v1/accounting/summary/categories/com_1

# 3. 상세 거래 내역 확인
GET /api/v1/accounting/records?companyId=com_1

```

---

## 처리 플로우

```mermaid
graph TD
    A[CSV/JSON 파일 업로드] --> B[rules.json 파싱 및 DB 저장]
    B --> C[거래 내역 CSV 파싱]
    C --> D[중복 거래 필터링]
    D --> E[분류 로직 실행]
    E --> F{키워드 매칭}
    F -->|성공| G[분류된 거래 저장]
    F -->|실패| H[미분류 거래 저장]
    G --> I[처리 완료 응답]
    H --> I

```

---

## 예시 데이터

### 회사 정보

| 회사 ID | 회사명 |
| --- | --- |
| com_1 | A 커머스 |
| com_2 | B 커머스 |

### A 커머스 카테고리

| 카테고리 ID | 카테고리명 | 키워드 |
| --- | --- | --- |
| cat_101 | 매출 | 네이버페이, 쿠팡 |
| cat_102 | 식비 | 배달의민족, 김밥천국 |
| cat_103 | 사무용품비 | 오피스디포 |

### B 커머스 카테고리

| 카테고리 ID | 카테고리명 | 키워드 |
| --- | --- | --- |
| cat_201 | 교통비 | 카카오 T, 택시 |
| cat_202 | 통신비 | KT, SKT |
| cat_203 | 지급수수료 | 우체국, 등기 |
| cat_204 | 복리후생비 | 스타벅스 |

---

## 에러 처리

### HTTP 상태 코드

- `200`: 성공
- `400`: 잘못된 요청 (파일 형식 오류, 필수 파라미터 누락)
- `404`: 리소스를 찾을 수 없음
- `413`: 파일 크기 초과
- `500`: 서버 내부 오류

### 에러 응답 형식

```json
{
  "timestamp": "2025-07-24T10:30:00",
  "status": 400,
  "error": "Bad Request",
  "message": "CSV 파일 형식이 올바르지 않습니다.",
  "path": "/api/v1/accounting/process"
}

```

---
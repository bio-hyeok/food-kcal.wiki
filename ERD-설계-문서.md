# ERD 설계 문서

> 상태: 초안 (v0.1) · 대상: 음식 사진 인식 및 칼로리 표시 프로그램
> 관련 문서: [전체 흐름 문서](전체-흐름-문서) · [API 문서](API-문서)

## 1. 설계 원칙

- **AI 예측과 사용자 확정 기록을 분리한다.** 모델이 낸 결과는 `RECOGNITION_*` 테이블에, 사용자가 확정한 섭취 기록은 `MEALS` / `MEAL_ITEMS`에 둔다. 둘을 분리해야 이후 재학습 데이터로 쓸 수 있다.
- **칼로리는 "기준 중량 + 섭취량"으로 계산한다.** `NUTRITION_FACTS.basis_g`에 영양값이 어떤 중량 기준인지 저장하므로, 데이터셋이 100g당이든 1인분당이든 같은 구조로 처리된다.
- **섭취 시점의 값을 스냅샷으로 저장한다.** 영양 DB가 나중에 바뀌어도 과거 기록은 변하지 않는다.
- **모델 버전을 추적한다.** 어떤 모델이 어떤 결과를 냈는지 `MODEL_VERSIONS`로 남긴다.

## 2. ERD

```mermaid
erDiagram
    USERS ||--o| USER_GOALS : sets
    USERS ||--o{ FOOD_IMAGES : uploads
    USERS ||--o{ MEALS : logs
    FOOD_IMAGES ||--o| RECOGNITION_RESULTS : analyzed_by
    MODEL_VERSIONS ||--o{ RECOGNITION_RESULTS : produced_by
    RECOGNITION_RESULTS ||--o{ RECOGNITION_ITEMS : contains
    FOODS ||--o{ RECOGNITION_ITEMS : predicted_as
    FOODS ||--o{ FOOD_ALIASES : has
    FOODS ||--|| NUTRITION_FACTS : has
    FOOD_IMAGES ||--o| MEALS : attached_to
    MEALS ||--o{ MEAL_ITEMS : includes
    FOODS ||--o{ MEAL_ITEMS : refers
    RECOGNITION_ITEMS ||--o{ MEAL_ITEMS : confirmed_as

    USERS {
        bigint user_id PK
        varchar email UK
        varchar nickname
        varchar password_hash
        date birth_date
        varchar gender
        timestamp created_at
    }
    USER_GOALS {
        bigint goal_id PK
        bigint user_id FK
        int daily_kcal
        decimal carb_g
        decimal protein_g
        decimal fat_g
        timestamp updated_at
    }
    FOOD_IMAGES {
        bigint image_id PK
        bigint user_id FK
        varchar file_path
        int width
        int height
        timestamp uploaded_at
    }
    MODEL_VERSIONS {
        bigint model_id PK
        varchar name
        varchar version
        varchar dataset_source
        json metrics_json
        boolean is_active
        timestamp trained_at
    }
    RECOGNITION_RESULTS {
        bigint result_id PK
        bigint image_id FK
        bigint model_id FK
        varchar status
        int latency_ms
        timestamp analyzed_at
    }
    RECOGNITION_ITEMS {
        bigint item_id PK
        bigint result_id FK
        bigint food_id FK
        decimal confidence
        int rank_no
        json bbox_json
        decimal estimated_amount_g
    }
    FOODS {
        bigint food_id PK
        varchar name_ko
        varchar name_en
        varchar category
        decimal serving_size_g
        varchar source
    }
    FOOD_ALIASES {
        bigint alias_id PK
        bigint food_id FK
        varchar alias_name
    }
    NUTRITION_FACTS {
        bigint nutrition_id PK
        bigint food_id FK
        decimal basis_g
        decimal kcal
        decimal carb_g
        decimal protein_g
        decimal fat_g
        decimal sugar_g
        decimal sodium_mg
        decimal fiber_g
    }
    MEALS {
        bigint meal_id PK
        bigint user_id FK
        bigint image_id FK
        varchar meal_type
        timestamp eaten_at
        varchar memo
    }
    MEAL_ITEMS {
        bigint meal_item_id PK
        bigint meal_id FK
        bigint food_id FK
        bigint source_item_id FK
        decimal amount_g
        decimal serving_ratio
        varchar input_type
        decimal kcal_snapshot
        decimal carb_snapshot
        decimal protein_snapshot
        decimal fat_snapshot
        boolean is_user_corrected
    }
```

## 3. 테이블 정의

### USERS
| 컬럼 | 타입 | 제약 | 설명 |
| --- | --- | --- | --- |
| user_id | BIGINT | PK | 사용자 ID |
| email | VARCHAR(255) | UNIQUE, NOT NULL | 로그인 이메일 |
| nickname | VARCHAR(50) | NOT NULL | 표시 이름 |
| password_hash | VARCHAR(255) | NOT NULL | 비밀번호 해시 |
| birth_date | DATE | | 생년월일 |
| gender | VARCHAR(10) | | 성별 |
| created_at | TIMESTAMP | NOT NULL | 가입일시 |

### USER_GOALS
| 컬럼 | 타입 | 제약 | 설명 |
| --- | --- | --- | --- |
| goal_id | BIGINT | PK | |
| user_id | BIGINT | FK, UNIQUE | 사용자당 목표 1건 |
| daily_kcal | INT | | 일일 목표 칼로리 |
| carb_g / protein_g / fat_g | DECIMAL(6,1) | | 일일 목표 탄수화물/단백질/지방(g) |
| updated_at | TIMESTAMP | | |

### FOOD_IMAGES
| 컬럼 | 타입 | 제약 | 설명 |
| --- | --- | --- | --- |
| image_id | BIGINT | PK | |
| user_id | BIGINT | FK, NOT NULL | 업로드한 사용자 |
| file_path | VARCHAR(500) | NOT NULL | 스토리지 경로(원본 파일은 DB에 넣지 않음) |
| width / height | INT | | 이미지 크기 |
| uploaded_at | TIMESTAMP | NOT NULL | |

### MODEL_VERSIONS
| 컬럼 | 타입 | 제약 | 설명 |
| --- | --- | --- | --- |
| model_id | BIGINT | PK | |
| name | VARCHAR(100) | NOT NULL | 예: efficientnet_b0_food |
| version | VARCHAR(30) | NOT NULL | 예: v0.1.0 |
| dataset_source | VARCHAR(200) | | 학습에 쓴 데이터 출처(예: AI-Hub 74) |
| metrics_json | JSON | | top-1/top-5, 칼로리 오차 등 평가 지표 |
| is_active | BOOLEAN | NOT NULL | 현재 서비스 중인 모델 여부(동시에 1건만 true) |
| trained_at | TIMESTAMP | | |

### RECOGNITION_RESULTS
| 컬럼 | 타입 | 제약 | 설명 |
| --- | --- | --- | --- |
| result_id | BIGINT | PK | |
| image_id | BIGINT | FK, UNIQUE | 이미지당 인식 결과 1건 |
| model_id | BIGINT | FK, NOT NULL | 사용한 모델 버전 |
| status | VARCHAR(20) | NOT NULL | PENDING / SUCCESS / FAILED |
| latency_ms | INT | | 추론 소요 시간 |
| analyzed_at | TIMESTAMP | | |

### RECOGNITION_ITEMS
| 컬럼 | 타입 | 제약 | 설명 |
| --- | --- | --- | --- |
| item_id | BIGINT | PK | |
| result_id | BIGINT | FK, NOT NULL | |
| food_id | BIGINT | FK, NOT NULL | 예측한 음식 |
| confidence | DECIMAL(5,4) | NOT NULL | 0~1 신뢰도 |
| rank_no | INT | NOT NULL | 후보 순위(1이 최상위) |
| bbox_json | JSON | | 위치 정보(객체 탐지를 쓸 때만) |
| estimated_amount_g | DECIMAL(7,1) | | 모델이 추정한 중량(양 추정을 쓸 때만) |

### FOODS
| 컬럼 | 타입 | 제약 | 설명 |
| --- | --- | --- | --- |
| food_id | BIGINT | PK | 앱 전체에서 쓰는 표준 음식 ID |
| name_ko | VARCHAR(100) | NOT NULL | 표준 한글명 |
| name_en | VARCHAR(100) | | 영문명 |
| category | VARCHAR(50) | | 밥류, 국/찌개류 등 |
| serving_size_g | DECIMAL(7,1) | | 1인분 기준 중량(g). 모르면 NULL |
| source | VARCHAR(50) | | 출처(AI-Hub, 식약처 등) |

### FOOD_ALIASES
| 컬럼 | 타입 | 제약 | 설명 |
| --- | --- | --- | --- |
| alias_id | BIGINT | PK | |
| food_id | BIGINT | FK, NOT NULL | |
| alias_name | VARCHAR(100) | NOT NULL | 동의어·표기 변형(예: "김치 찌개"). 검색과 라벨 매핑에 쓴다. |

### NUTRITION_FACTS
| 컬럼 | 타입 | 제약 | 설명 |
| --- | --- | --- | --- |
| nutrition_id | BIGINT | PK | |
| food_id | BIGINT | FK, UNIQUE | 음식당 1건 |
| basis_g | DECIMAL(7,1) | | 아래 영양값이 몇 g 기준인지. 100g당이면 100. 1인분 기준인데 g을 모르면 NULL(=1인분 기준) |
| kcal | DECIMAL(7,1) | NOT NULL | 칼로리 |
| carb_g / protein_g / fat_g | DECIMAL(6,1) | | 탄수화물/단백질/지방(g) |
| sugar_g | DECIMAL(6,1) | | 당류(g) |
| sodium_mg | DECIMAL(8,1) | | 나트륨(mg) |
| fiber_g | DECIMAL(6,1) | | 식이섬유(g) |

### MEALS
| 컬럼 | 타입 | 제약 | 설명 |
| --- | --- | --- | --- |
| meal_id | BIGINT | PK | |
| user_id | BIGINT | FK, NOT NULL | |
| image_id | BIGINT | FK, NULL | 사진 없이 수동 기록하면 NULL |
| meal_type | VARCHAR(20) | NOT NULL | BREAKFAST / LUNCH / DINNER / SNACK |
| eaten_at | TIMESTAMP | NOT NULL | 섭취 일시 |
| memo | VARCHAR(300) | | |

### MEAL_ITEMS
| 컬럼 | 타입 | 제약 | 설명 |
| --- | --- | --- | --- |
| meal_item_id | BIGINT | PK | |
| meal_id | BIGINT | FK, NOT NULL | |
| food_id | BIGINT | FK, NOT NULL | 사용자가 확정한 음식 |
| source_item_id | BIGINT | FK, NULL | 어떤 AI 후보에서 왔는지(수동 검색이면 NULL) |
| amount_g | DECIMAL(7,1) | | 섭취량(g) |
| serving_ratio | DECIMAL(4,2) | | 섭취량(인분 배율, 예: 0.5, 1, 1.5) |
| input_type | VARCHAR(20) | NOT NULL | DEFAULT_SERVING / SERVING_RATIO / GRAM / AI_ESTIMATE |
| kcal_snapshot | DECIMAL(7,1) | NOT NULL | 섭취 시점에 계산된 칼로리 |
| carb_snapshot / protein_snapshot / fat_snapshot | DECIMAL(6,1) | | 섭취 시점 영양소 |
| is_user_corrected | BOOLEAN | NOT NULL | AI 1순위 결과와 다르게 사용자가 바꿨는지 → 재학습 후보 |

## 4. 칼로리 계산 규칙

```
(a) 영양값이 basis_g 기준일 때:   kcal = NUTRITION_FACTS.kcal × amount_g ÷ basis_g
(b) 인분 배율로 입력할 때:         amount_g = serving_ratio × FOODS.serving_size_g   (serving_size_g를 알 때)
(c) basis_g가 NULL(1인분 기준)일 때: kcal = NUTRITION_FACTS.kcal × serving_ratio
```

계산한 값은 `MEAL_ITEMS.kcal_snapshot`에 저장한다. 어떤 입력 방식이었는지는 `input_type`에 남긴다.

## 5. 인덱스

| 테이블 | 인덱스 | 목적 |
| --- | --- | --- |
| MEALS | (user_id, eaten_at) | 날짜별 식단 조회 |
| MEAL_ITEMS | (meal_id) | 끼니별 항목 조회 |
| RECOGNITION_ITEMS | (result_id, rank_no) | 후보 순위 조회 |
| FOODS | (name_ko) | 이름 검색 |
| FOOD_ALIASES | (alias_name) | 동의어 검색 |
| MODEL_VERSIONS | (is_active) | 현재 모델 조회 |

## 6. DDL 초안 (PostgreSQL)

```sql
CREATE TABLE users (
  user_id       BIGSERIAL PRIMARY KEY,
  email         VARCHAR(255) NOT NULL UNIQUE,
  nickname      VARCHAR(50)  NOT NULL,
  password_hash VARCHAR(255) NOT NULL,
  birth_date    DATE,
  gender        VARCHAR(10),
  created_at    TIMESTAMP NOT NULL DEFAULT now()
);

CREATE TABLE user_goals (
  goal_id    BIGSERIAL PRIMARY KEY,
  user_id    BIGINT NOT NULL UNIQUE REFERENCES users(user_id),
  daily_kcal INT,
  carb_g     NUMERIC(6,1),
  protein_g  NUMERIC(6,1),
  fat_g      NUMERIC(6,1),
  updated_at TIMESTAMP NOT NULL DEFAULT now()
);

CREATE TABLE food_images (
  image_id    BIGSERIAL PRIMARY KEY,
  user_id     BIGINT NOT NULL REFERENCES users(user_id),
  file_path   VARCHAR(500) NOT NULL,
  width       INT,
  height      INT,
  uploaded_at TIMESTAMP NOT NULL DEFAULT now()
);

CREATE TABLE model_versions (
  model_id       BIGSERIAL PRIMARY KEY,
  name           VARCHAR(100) NOT NULL,
  version        VARCHAR(30)  NOT NULL,
  dataset_source VARCHAR(200),
  metrics_json   JSONB,
  is_active      BOOLEAN NOT NULL DEFAULT FALSE,
  trained_at     TIMESTAMP,
  UNIQUE (name, version)
);

CREATE TABLE foods (
  food_id        BIGSERIAL PRIMARY KEY,
  name_ko        VARCHAR(100) NOT NULL,
  name_en        VARCHAR(100),
  category       VARCHAR(50),
  serving_size_g NUMERIC(7,1),
  source         VARCHAR(50)
);
CREATE INDEX idx_foods_name_ko ON foods (name_ko);

CREATE TABLE food_aliases (
  alias_id   BIGSERIAL PRIMARY KEY,
  food_id    BIGINT NOT NULL REFERENCES foods(food_id),
  alias_name VARCHAR(100) NOT NULL
);
CREATE INDEX idx_food_aliases_name ON food_aliases (alias_name);

CREATE TABLE nutrition_facts (
  nutrition_id BIGSERIAL PRIMARY KEY,
  food_id      BIGINT NOT NULL UNIQUE REFERENCES foods(food_id),
  basis_g      NUMERIC(7,1),
  kcal         NUMERIC(7,1) NOT NULL,
  carb_g       NUMERIC(6,1),
  protein_g    NUMERIC(6,1),
  fat_g        NUMERIC(6,1),
  sugar_g      NUMERIC(6,1),
  sodium_mg    NUMERIC(8,1),
  fiber_g      NUMERIC(6,1)
);

CREATE TABLE recognition_results (
  result_id   BIGSERIAL PRIMARY KEY,
  image_id    BIGINT NOT NULL UNIQUE REFERENCES food_images(image_id),
  model_id    BIGINT NOT NULL REFERENCES model_versions(model_id),
  status      VARCHAR(20) NOT NULL,
  latency_ms  INT,
  analyzed_at TIMESTAMP
);

CREATE TABLE recognition_items (
  item_id            BIGSERIAL PRIMARY KEY,
  result_id          BIGINT NOT NULL REFERENCES recognition_results(result_id),
  food_id            BIGINT NOT NULL REFERENCES foods(food_id),
  confidence         NUMERIC(5,4) NOT NULL,
  rank_no            INT NOT NULL,
  bbox_json          JSONB,
  estimated_amount_g NUMERIC(7,1)
);
CREATE INDEX idx_recog_items_result_rank ON recognition_items (result_id, rank_no);

CREATE TABLE meals (
  meal_id   BIGSERIAL PRIMARY KEY,
  user_id   BIGINT NOT NULL REFERENCES users(user_id),
  image_id  BIGINT REFERENCES food_images(image_id),
  meal_type VARCHAR(20) NOT NULL,
  eaten_at  TIMESTAMP NOT NULL,
  memo      VARCHAR(300)
);
CREATE INDEX idx_meals_user_eaten ON meals (user_id, eaten_at);

CREATE TABLE meal_items (
  meal_item_id      BIGSERIAL PRIMARY KEY,
  meal_id           BIGINT NOT NULL REFERENCES meals(meal_id) ON DELETE CASCADE,
  food_id           BIGINT NOT NULL REFERENCES foods(food_id),
  source_item_id    BIGINT REFERENCES recognition_items(item_id),
  amount_g          NUMERIC(7,1),
  serving_ratio     NUMERIC(4,2),
  input_type        VARCHAR(20) NOT NULL,
  kcal_snapshot     NUMERIC(7,1) NOT NULL,
  carb_snapshot     NUMERIC(6,1),
  protein_snapshot  NUMERIC(6,1),
  fat_snapshot      NUMERIC(6,1),
  is_user_corrected BOOLEAN NOT NULL DEFAULT FALSE
);
CREATE INDEX idx_meal_items_meal ON meal_items (meal_id);
```

## 7. 확인이 필요한 사항

- AI-Hub 74번 데이터의 영양정보가 **음식 종류별인지 사진별인지**, 그리고 **100g당인지 1인분당인지**. 다운로드한 메타데이터 파일을 열어본 뒤 `NUTRITION_FACTS.basis_g` 채우는 방식을 확정한다.
- 데이터셋에 1인분 중량(g)이 있는지. 없으면 `FOODS.serving_size_g`를 식약처 식품영양성분 DB 등 다른 출처로 채운다.
- 한 사진에 여러 음식을 다룰지(객체 탐지) 여부. 다루지 않는다면 `bbox_json`은 NULL로 둔다.

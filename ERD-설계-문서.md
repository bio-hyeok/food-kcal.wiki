# ERD 설계 문서

> 상태: 초안 (v0.5) · 대상: 음식 사진 인식 및 칼로리 표시 프로그램
> 관련 문서: [전체 흐름 문서](전체-흐름-문서) · [API 문서](API-문서)

## 1. 설계 원칙

- **AI 예측과 사용자 확정 기록을 분리한다.** 모델이 낸 결과는 `RECOGNITION_*` 테이블에, 사용자가 확정한 섭취 기록은 `MEALS` / `MEAL_ITEMS`에 둔다. 둘을 분리해야 이후 재학습 데이터로 쓸 수 있다.
- **칼로리는 "기준 중량 + 섭취량"으로 계산한다.** `NUTRITION_FACTS.basis_g`에 영양값이 어떤 중량 기준인지 저장하므로, 데이터셋이 100g당이든 1인분당이든 같은 구조로 처리된다.
- **섭취 시점의 값을 스냅샷으로 저장한다.** 영양 DB가 나중에 바뀌어도 과거 기록은 변하지 않는다.
- **모델 버전을 추적한다.** 어떤 모델이 어떤 결과를 냈는지 `MODEL_VERSIONS`로 남긴다.
- **규칙은 가능한 한 DB 제약으로 건다.** 상태값, 입력 방식, 활성 모델 1건 제한 등을 `CHECK`·유니크 인덱스로 막아 둔다. 실제 SQL은 코드 저장소 `server/db/migrations/`의 마이그레이션 파일(001~003)이며, 이 문서의 6절은 그 파일들을 순서대로 옮긴 것이다.
- **시간 값은 한국 표준시(KST, +09:00) 기준으로 다룬다.** 컬럼은 `TIMESTAMP`(타임존 없음)이고, API는 `+09:00` 오프셋이 붙은 ISO 8601로 주고받는다. 해외 사용자를 받게 되면 `TIMESTAMPTZ`로 바꾼다(7절 참고).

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
    FOODS ||--o| NUTRITION_FACTS : has
    FOOD_IMAGES ||--o| MEALS : attached_to
    MEALS ||--o{ MEAL_ITEMS : includes
    FOODS ||--o{ MEAL_ITEMS : refers
    RECOGNITION_ITEMS |o--o{ MEAL_ITEMS : confirmed_as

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
| email | VARCHAR(255) | NOT NULL, 유니크(대소문자 무시) | 로그인 이메일. 입력한 표기 그대로 저장하고 `lower(email)` 유니크 인덱스로 중복을 막는다. 조회는 `lower(email) = lower($1)`로 한다 |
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
| is_active | BOOLEAN | NOT NULL | 현재 서비스 중인 모델 여부. 동시에 1건만 true가 되도록 부분 유니크 인덱스로 막는다 |
| trained_at | TIMESTAMP | | |

### RECOGNITION_RESULTS
| 컬럼 | 타입 | 제약 | 설명 |
| --- | --- | --- | --- |
| result_id | BIGINT | PK | |
| image_id | BIGINT | FK, UNIQUE | 이미지당 인식 결과 1건. 같은 이미지를 다시 인식 요청하면 새로 만들지 않고 기존 결과를 돌려준다 |
| model_id | BIGINT | FK, NOT NULL | 사용한 모델 버전 |
| status | VARCHAR(20) | NOT NULL | PENDING / SUCCESS / FAILED. 1순위 신뢰도가 기준값 미만(음식이 아닌 사진 포함)이어도 FAILED이며, 이때 `RECOGNITION_ITEMS`는 분석용으로 남긴다 |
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
| basis_g | DECIMAL(7,1) | | 아래 영양값이 몇 g 기준인지. 100g당이면 100. 1인분 기준인데 g을 모르면 NULL(=1인분 기준). 값이 있다면 0보다 커야 한다 |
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
| is_user_corrected | BOOLEAN | NOT NULL | 사용자가 AI 1순위 결과와 다른 음식을 확정했는지. 규칙은 4.1절 → 재학습 후보 |

## 4. 칼로리 계산 규칙

```
(a) 영양값이 basis_g 기준일 때:      kcal = NUTRITION_FACTS.kcal × amount_g ÷ basis_g
(b) 인분 배율로 입력할 때:            amount_g = serving_ratio × FOODS.serving_size_g   (serving_size_g를 알 때)
(c) basis_g가 NULL(1인분 기준)일 때:  kcal = NUTRITION_FACTS.kcal × serving_ratio
```

계산한 값은 `MEAL_ITEMS.kcal_snapshot`에 저장한다. 어떤 입력 방식이었는지는 `input_type`에 남긴다.

### 4.1 입력 조합별 계산 가능 여부

음식마다 `basis_g`와 `serving_size_g`가 채워진 정도가 다르므로, 입력 방식에 따라 계산할 수 없는 경우가 생긴다.

| `basis_g` | `serving_size_g` | g으로 입력 | 인분 배율로 입력 | 기본(1인분) 표시 |
| --- | --- | --- | --- | --- |
| 있음 | 있음 | 가능 (a) | 가능 (b → a) | 가능 |
| 있음 | NULL | 가능 (a) | **불가** — 1인분 중량을 모른다 | `basis_g` 기준값만 표시 |
| NULL (1인분 기준) | 있음 | **불가** — g 기준 값이 없다 | 가능 (c) | 가능 |
| NULL (1인분 기준) | NULL | **불가** | 가능 (c) | 가능 |

- 불가한 조합은 API에서 `AMOUNT_UNIT_NOT_SUPPORTED`(422)로 응답하고, 화면은 가능한 입력 방식만 보여준다.
- 이 표는 74번 데이터의 영양정보 단위를 확인한 뒤(전체 흐름 문서 6.1) 실제 음식 데이터로 다시 점검한다.
- **확인 결과 (2026-10-27)**: 74번 영양DB 400종은 모두 한 접시 기준이고 중량이 있어 `basis_g = serving_size_g = 중량(g)`이다. 그래서 모든 음식이 첫 줄(있음/있음)에 해당해 g 입력과 인분 입력이 모두 된다. 앱의 `app/src/foods.json`도 같은 값을 쓴다.

### 4.2 `is_user_corrected` 규칙

| 상황 | 값 |
| --- | --- |
| 사진 인식 후 **1순위 후보**를 그대로 확정 | false |
| 사진 인식 후 **2순위 이하 후보**를 선택 | true |
| 사진 인식 후 후보에 없는 음식을 **검색해서** 선택 | true |
| 사진 없이 처음부터 수동 기록 (비교할 AI 결과가 없음) | false |
| 저장한 뒤 음식을 다른 음식으로 수정 | true |
| 양만 수정 | 바뀌지 않음 |

`true`인 항목과 그 사진이 재학습 후보가 된다. 양만 바뀐 경우는 음식 인식이 틀린 것이 아니므로 제외한다.

### 4.3 영양정보가 없는 음식

`MEAL_ITEMS.kcal_snapshot`은 NOT NULL이므로 `NUTRITION_FACTS`가 없는 음식은 식단에 저장하지 않는다(API는 `422 NUTRITION_NOT_AVAILABLE`). `FOODS`에는 영양정보 없이 음식이 먼저 들어올 수 있지만(`FOODS` ↔ `NUTRITION_FACTS`는 0..1 관계), **모델이 인식하는 클래스는 모두 영양정보가 있어야 한다.** 이는 모델 배포 전에 점검한다(전체 흐름 문서 6.9절).

## 5. 인덱스

| 테이블 | 인덱스 | 목적 |
| --- | --- | --- |
| MEALS | (user_id, eaten_at) | 날짜별 식단 조회 |
| MEAL_ITEMS | (meal_id) | 끼니별 항목 조회 |
| RECOGNITION_ITEMS | (result_id, rank_no) | 후보 순위 조회 |
| USERS | (lower(email)) 유니크 | 이메일 중복 방지(대소문자 무시)·로그인 조회 |
| FOODS | (name_ko) | 이름 검색(정확히 일치) |
| FOODS | (name_ko) GIN 트라이그램 | 이름 포함 검색(`LIKE '%q%'`) |
| FOOD_ALIASES | (alias_name) | 동의어 검색(정확히 일치) |
| FOOD_ALIASES | (alias_name) GIN 트라이그램 | 동의어 포함 검색 |
| MODEL_VERSIONS | (is_active) 부분 유니크 (`WHERE is_active`) | 현재 모델 조회 + 활성 모델 1건 보장 |

트라이그램 인덱스는 **검색어가 3글자 이상일 때** 쓰인다. 1~2글자 검색어는 순차 스캔이며, 음식이 수만 건 이하면 문제없다. 더 커지면 접두어 검색이나 전문 검색을 검토한다.

## 6. DDL (PostgreSQL)

코드 저장소 `server/db/migrations/`의 파일을 번호 순서대로 적용한 결과다. 이미 merge된 마이그레이션은 고치지 않고 번호를 올려 새 파일로 추가한다(전체 흐름 문서 4.7절). 스키마를 바꾸면 SQL과 이 문서를 함께 고친다.

### 001_init_schema.sql

```sql
-- food-kcal 초기 스키마 (PostgreSQL)
-- 기준 문서: Wiki "ERD 설계 문서"

-- 사용자 -------------------------------------------------------------------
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

-- 이미지 -------------------------------------------------------------------
CREATE TABLE food_images (
  image_id    BIGSERIAL PRIMARY KEY,
  user_id     BIGINT NOT NULL REFERENCES users(user_id),
  file_path   VARCHAR(500) NOT NULL,
  width       INT,
  height      INT,
  uploaded_at TIMESTAMP NOT NULL DEFAULT now()
);

-- 모델 버전 ----------------------------------------------------------------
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

-- 서비스 중인 모델은 동시에 1건만 허용
CREATE UNIQUE INDEX uq_model_versions_active ON model_versions (is_active) WHERE is_active;

-- 음식·영양정보 --------------------------------------------------------------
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
  basis_g      NUMERIC(7,1),            -- 영양값의 기준 중량(g). NULL이면 1인분 기준
  kcal         NUMERIC(7,1) NOT NULL,
  carb_g       NUMERIC(6,1),
  protein_g    NUMERIC(6,1),
  fat_g        NUMERIC(6,1),
  sugar_g      NUMERIC(6,1),
  sodium_mg    NUMERIC(8,1),
  fiber_g      NUMERIC(6,1),
  CONSTRAINT chk_nutrition_basis_positive CHECK (basis_g IS NULL OR basis_g > 0)
);

-- 인식 결과 ----------------------------------------------------------------
CREATE TABLE recognition_results (
  result_id   BIGSERIAL PRIMARY KEY,
  image_id    BIGINT NOT NULL UNIQUE REFERENCES food_images(image_id),
  model_id    BIGINT NOT NULL REFERENCES model_versions(model_id),
  status      VARCHAR(20) NOT NULL,
  latency_ms  INT,
  analyzed_at TIMESTAMP,
  CONSTRAINT chk_recognition_status CHECK (status IN ('PENDING', 'SUCCESS', 'FAILED'))
);

CREATE TABLE recognition_items (
  item_id            BIGSERIAL PRIMARY KEY,
  result_id          BIGINT NOT NULL REFERENCES recognition_results(result_id),
  food_id            BIGINT NOT NULL REFERENCES foods(food_id),
  confidence         NUMERIC(5,4) NOT NULL,
  rank_no            INT NOT NULL,
  bbox_json          JSONB,
  estimated_amount_g NUMERIC(7,1),
  CONSTRAINT chk_recognition_confidence CHECK (confidence BETWEEN 0 AND 1)
);
CREATE INDEX idx_recognition_items_result_rank ON recognition_items (result_id, rank_no);

-- 식단 기록 ----------------------------------------------------------------
CREATE TABLE meals (
  meal_id   BIGSERIAL PRIMARY KEY,
  user_id   BIGINT NOT NULL REFERENCES users(user_id),
  image_id  BIGINT REFERENCES food_images(image_id),
  meal_type VARCHAR(20) NOT NULL,
  eaten_at  TIMESTAMP NOT NULL,
  memo      VARCHAR(300),
  CONSTRAINT chk_meals_type CHECK (meal_type IN ('BREAKFAST', 'LUNCH', 'DINNER', 'SNACK'))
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
  is_user_corrected BOOLEAN NOT NULL DEFAULT FALSE,
  CONSTRAINT chk_meal_items_input_type CHECK (input_type IN ('DEFAULT_SERVING', 'SERVING_RATIO', 'GRAM', 'AI_ESTIMATE')),
  CONSTRAINT chk_meal_items_amount CHECK (amount_g IS NOT NULL OR serving_ratio IS NOT NULL)
);
CREATE INDEX idx_meal_items_meal ON meal_items (meal_id);
```

### 002_users_email_lower.sql

```sql
-- 이메일을 대소문자 구분 없이 유일하게 한다. 원본 표기는 그대로 저장한다.
-- 조회할 때는 반드시 lower(email) = lower($1) 로 비교해야 이 인덱스를 탄다.
ALTER TABLE users DROP CONSTRAINT users_email_key;
CREATE UNIQUE INDEX uq_users_email_lower ON users (lower(email));
```

### 003_food_search_trgm.sql

```sql
-- 이름에 검색어가 "포함된" 음식 검색(LIKE '%q%')용 인덱스. 검색어가 3글자 이상일 때 쓰인다.
-- shortcut: 1~2글자 검색어는 인덱스를 못 타고 순차 스캔한다. 음식이 수만 건 이하면 충분하고, 더 커지면 접두어 검색이나 전문 검색을 검토한다.
CREATE EXTENSION IF NOT EXISTS pg_trgm;
CREATE INDEX idx_foods_name_ko_trgm ON foods USING gin (name_ko gin_trgm_ops);
CREATE INDEX idx_food_aliases_name_trgm ON food_aliases USING gin (alias_name gin_trgm_ops);
```

ERD 그림과 컬럼 표에 없는 **DB 제약**은 다음과 같다.

| 대상 | 제약 |
| --- | --- |
| `model_versions` | 활성(`is_active = true`) 모델은 1건만 허용 (부분 유니크 인덱스) |
| `recognition_results.status` | `PENDING` / `SUCCESS` / `FAILED` |
| `recognition_items.confidence` | 0 이상 1 이하 |
| `nutrition_facts.basis_g` | NULL이거나 0보다 큼 |
| `meals.meal_type` | `BREAKFAST` / `LUNCH` / `DINNER` / `SNACK` |
| `meal_items.input_type` | `DEFAULT_SERVING` / `SERVING_RATIO` / `GRAM` / `AI_ESTIMATE` |
| `meal_items` | `amount_g`와 `serving_ratio` 중 하나는 값이 있어야 함 |
| `users.email` | 대소문자만 다른 이메일은 중복 불가 (002) |

## 7. 확인이 필요한 사항

- ~~AI-Hub 74번 데이터의 영양정보가 음식 종류별인지 사진별인지, 100g당인지 1인분당인지~~ → 해결(2026-10-27): 음식 종류별, 한 접시 기준. `basis_g` = 한 접시 중량(g).
- ~~데이터셋에 1인분 중량(g)이 있는지~~ → 해결: 있음. `serving_size_g` = 한 접시 중량(g).
- 한 사진에 여러 음식을 다룰지(객체 탐지) 여부. 다루지 않는다면 `bbox_json`은 NULL로 둔다.
- **시간 컬럼 타입.** 지금은 한국 서비스만 가정해 `TIMESTAMP` + KST로 통일했다. 해외 사용자나 서버 시간대 변경 가능성이 있으면 `TIMESTAMPTZ`로 바꾸는 편이 안전하다. 서비스 대상이 정해지면 결정한다.
- **영양값 출처가 둘 이상일 때.** `NUTRITION_FACTS`는 음식당 1건이다. AI-Hub 값과 식약처 값을 함께 쓰려면 출처별로 나누거나 하나를 우선하는 규칙이 필요하다.
- **사용자 사진 보관 기간.** `FOOD_IMAGES`의 원본을 얼마나 보관하고, 재학습에 쓰려면 동의를 어떻게 받을지 정해야 한다.

## 8. 변경 이력

| 버전 | 날짜 | 내용 |
| --- | --- | --- |
| v0.1 | 2026-10-14 | 초안 작성 |
| v0.2 | 2026-10-14 | 검토 반영: 관계선(nullable) 수정, 입력 조합별 계산 가능 여부, `is_user_corrected` 규칙, 시간 규칙, DB 제약, DDL을 실제 SQL과 일치 |
| v0.3 | 2026-10-14 | 인식 실패(신뢰도 미달) 기준, 영양정보가 없는 음식의 처리(4.3) 추가 |
| v0.4 | 2026-10-14 | 이메일 대소문자 무시(002), 음식 이름 포함 검색 인덱스(003) 반영. 6절 DDL을 001~003 마이그레이션으로 교체 |
| v0.5 | 2026-10-27 | 74번 영양정보 단위 확인 결과(한 접시 기준) 반영 (4.1, 7절) |

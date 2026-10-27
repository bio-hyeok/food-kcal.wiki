# API 문서

> 상태: 초안 (v0.5) · 대상: 음식 사진 인식 및 칼로리 표시 프로그램
> 관련 문서: [전체 흐름 문서](전체-흐름-문서) · [ERD 설계 문서](ERD-설계-문서)

## 1. 공통 규칙

| 항목 | 내용 |
| --- | --- |
| Base URL | `/api/v1` |
| 형식 | 요청·응답 모두 `application/json` (이미지 업로드만 `multipart/form-data`) |
| 인증 | `Authorization: Bearer <JWT>` (회원가입·로그인 제외) |
| 시간 | ISO 8601, 예: `2026-10-14T12:30:00+09:00`. 서버는 한국 표준시(KST, +09:00) 기준으로 저장하고 날짜를 집계한다 |
| 단위 | 중량 g, 칼로리 kcal, 나트륨 mg |
| 소유권 | 이미지·인식 결과·식단·목표는 본인 것만 조회·수정할 수 있다. 다른 사용자의 자원은 `403 FORBIDDEN` |

### 성공 응답

```json
{
  "success": true,
  "data": { }
}
```

### 오류 응답

```json
{
  "success": false,
  "error": {
    "code": "FOOD_NOT_FOUND",
    "message": "음식을 찾을 수 없습니다."
  }
}
```

| HTTP | code | 설명 |
| --- | --- | --- |
| 400 | INVALID_REQUEST | 필수 값 누락, 형식 오류 |
| 401 | UNAUTHORIZED | 토큰 없음 또는 만료 |
| 403 | FORBIDDEN | 다른 사용자의 자원 접근 |
| 404 | NOT_FOUND | 대상 없음 (`FOOD_NOT_FOUND`, `IMAGE_NOT_FOUND` 등) |
| 409 | EMAIL_ALREADY_EXISTS | 이미 가입된 이메일 (대소문자 무시) |
| 413 | IMAGE_TOO_LARGE | 이미지 용량 초과 |
| 415 | UNSUPPORTED_IMAGE | 지원하지 않는 이미지 형식 |
| 422 | AMOUNT_UNIT_NOT_SUPPORTED | 이 음식은 요청한 양 단위(g 또는 인분)로 계산할 수 없음 ([ERD 설계 문서](ERD-설계-문서) 4.1절) |
| 422 | NUTRITION_NOT_AVAILABLE | 영양정보가 없는 음식이라 칼로리를 계산하거나 기록할 수 없음 |
| 500 | INTERNAL_ERROR | 서버 오류 |

## 2. 전체 엔드포인트

| 영역 | Method | Endpoint | 설명 |
| --- | --- | --- | --- |
| 인증 | POST | `/auth/signup` | 회원가입 |
| 인증 | POST | `/auth/login` | 로그인 |
| 이미지 | POST | `/images` | 음식 사진 업로드 |
| 인식 | POST | `/recognitions` | 음식 인식 요청 |
| 인식 | GET | `/recognitions/{resultId}` | 인식 결과 조회 |
| 음식 | GET | `/foods/search` | 음식 이름 검색 |
| 음식 | GET | `/foods/{foodId}` | 음식 상세 + 영양정보 |
| 칼로리 | POST | `/nutrition/calculate` | 음식 + 섭취량으로 칼로리 계산 |
| 식단 | POST | `/meals` | 식단 기록 생성 |
| 식단 | GET | `/meals` | 날짜별 식단 조회 |
| 식단 | PATCH | `/meals/{mealId}/items/{mealItemId}` | 기록 항목(음식·양) 수정 |
| 식단 | DELETE | `/meals/{mealId}` | 식단 기록 삭제 |
| 목표 | GET | `/goals` | 목표 조회 |
| 목표 | PUT | `/goals` | 목표 설정·수정 |
| 통계 | GET | `/stats/daily` | 일별 섭취 요약 |
| 통계 | GET | `/stats/monthly` | 월별 섭취 통계 |

## 3. 인증

### POST `/auth/signup`

이메일은 **대소문자를 구분하지 않는다.** `Case@x.com`으로 가입한 사용자가 있으면 `case@x.com`은 `409 EMAIL_ALREADY_EXISTS`이다. 표기는 입력한 그대로 저장하고, 로그인할 때도 대소문자와 상관없이 같은 계정을 찾는다.

요청
```json
{
  "email": "user@example.com",
  "password": "********",
  "nickname": "지혁"
}
```
응답 `201`
```json
{ "success": true, "data": { "userId": 1 } }
```

### POST `/auth/login`

요청
```json
{ "email": "user@example.com", "password": "********" }
```
응답 `200`
```json
{
  "success": true,
  "data": {
    "accessToken": "eyJhbGciOi...",
    "expiresIn": 3600
  }
}
```

## 4. 이미지 · 인식

### POST `/images`

음식 사진을 업로드한다. `multipart/form-data`, 필드명 `file`.

- 허용 형식: JPEG, PNG
- 최대 용량: 10MB (조정 가능)

응답 `201`
```json
{
  "success": true,
  "data": {
    "imageId": 101,
    "width": 1280,
    "height": 960,
    "uploadedAt": "2026-10-14T12:30:00+09:00"
  }
}
```

### POST `/recognitions`

업로드한 이미지에 대해 음식 인식을 요청한다. 추론은 비동기로 처리하고, 상태는 조회 API로 확인한다.

같은 `imageId`로 다시 요청하면 새로 만들지 않고 기존 `resultId`를 `200`으로 돌려준다(이미지당 인식 결과는 1건).

요청
```json
{ "imageId": 101 }
```
응답 `202 Accepted`
```json
{
  "success": true,
  "data": {
    "resultId": 501,
    "status": "PENDING"
  }
}
```

### GET `/recognitions/{resultId}`

인식 결과를 조회한다. `status`가 `PENDING`이면 일정 간격으로 다시 조회한다.

응답 `200`
```json
{
  "success": true,
  "data": {
    "resultId": 501,
    "imageId": 101,
    "status": "SUCCESS",
    "model": { "name": "efficientnet_b0_food", "version": "v0.1.0" },
    "items": [
      {
        "itemId": 9001,
        "rankNo": 1,
        "confidence": 0.9213,
        "food": {
          "foodId": 12,
          "nameKo": "김치찌개",
          "servingSizeG": 300.0
        },
        "defaultNutrition": {
          "basisG": 300.0,
          "kcal": 210.0,
          "carbG": 8.0,
          "proteinG": 16.0,
          "fatG": 12.0
        }
      },
      {
        "itemId": 9002,
        "rankNo": 2,
        "confidence": 0.0415,
        "food": { "foodId": 13, "nameKo": "된장찌개", "servingSizeG": 300.0 },
        "defaultNutrition": { "basisG": 300.0, "kcal": 150.0 }
      }
    ]
  }
}
```

> 위 숫자는 형식을 보여주기 위한 예시 값이다. 실제 값은 학습·영양 DB에서 나온다.

`status` 값: `PENDING` · `SUCCESS` · `FAILED`

- **`FAILED`이면 `items`는 빈 배열이다.** 오류 코드가 아니라 `status`로 알리며, 화면은 "음식을 찾지 못했어요"와 수동 검색(`GET /foods/search`)을 보여 준다.
- **음식이 아닌 사진도 `FAILED`로 처리한다.** 분류 모델은 학습한 음식 안에서만 고르기 때문에, 1순위 신뢰도가 서버 설정값 `RECOGNITION_MIN_CONFIDENCE` 미만이면 음식이 아니거나 인식하기 어려운 사진으로 본다. 이때 후보는 DB(`RECOGNITION_ITEMS`)에는 남겨 임계값 조정과 분석에 쓰고, 응답에는 내려주지 않는다.
- `RECOGNITION_MIN_CONFIDENCE`의 값은 검증셋 평가로 정한다([전체 흐름 문서](전체-흐름-문서) 6.8절). **현재 값은 `0.30`**(2026-10-27, v3 모델. 옛 임시 값 0.5). 모델이 바뀌면 다시 정한다.

> **과제 시연용 구현 (2026-10-27)**: API 서버는 아직 없다. 앱이 추론 서버의 `POST /predict`(multipart `file`)를 직접 부르고, 영양정보는 앱 안의 `foods.json`에서 찾는다([전체 흐름 문서](전체-흐름-문서) 2.2절). 추론 서버 응답은 이 문서 1절의 공통 형식을 따르며 `status`, `minConfidence`, `candidates[]`(`rankNo`, `foodId`, `confidence`)를 준다. `FAILED`여도 `candidates`는 내려주므로, API 서버를 만들면 이를 `RECOGNITION_ITEMS`에 저장하고 앱에는 빈 `items`를 보낸다. 명세는 저장소 `server/inference/README.md`를 본다.
- 후보 음식에 영양정보가 없으면 `defaultNutrition`은 `null`이다. 후보 목록에는 보이지만 이 음식으로는 기록할 수 없으며(`POST /meals`에서 `422 NUTRITION_NOT_AVAILABLE`), 화면은 "영양정보가 없는 음식이에요. 다른 음식을 선택해 주세요"로 안내한다. 모델이 인식하는 모든 음식에는 영양정보가 있어야 하므로 이는 데이터 오류에 가깝다(전체 흐름 문서 6.9절의 배포 전 점검).
- `rankNo` 순서대로 내려가며, 후보 수는 서버 설정(기본 5개)을 따른다.

## 5. 음식 · 칼로리 계산

### GET `/foods/search`

음식 이름으로 검색한다. 동의어(`FOOD_ALIASES`)도 함께 검색한다. 인식에 실패했을 때 수동 등록에 쓴다.

이름에 검색어가 **포함된** 음식을 찾는다(예: `찌개` → 김치찌개, 된장찌개). 검색어가 3글자 이상이면 인덱스를 쓰고, 1~2글자는 순차 스캔이라 음식이 많아지면 느려질 수 있다.

| 쿼리 | 필수 | 설명 |
| --- | --- | --- |
| q | O | 검색어 |
| limit | | 기본 20 |

응답 `200`
```json
{
  "success": true,
  "data": {
    "foods": [
      { "foodId": 12, "nameKo": "김치찌개", "category": "국/찌개류", "kcalPerServing": 210.0 }
    ]
  }
}
```

`kcalPerServing`은 1인분 칼로리다. 1인분 값을 계산할 수 없는 음식은 `null`이다.

### GET `/foods/{foodId}`

음식 상세와 영양정보를 조회한다.

응답 `200`
```json
{
  "success": true,
  "data": {
    "foodId": 12,
    "nameKo": "김치찌개",
    "servingSizeG": 300.0,
    "nutrition": {
      "basisG": 300.0,
      "kcal": 210.0,
      "carbG": 8.0,
      "proteinG": 16.0,
      "fatG": 12.0,
      "sugarG": 3.0,
      "sodiumMg": 1200.0,
      "fiberG": 2.0
    }
  }
}
```

영양정보가 없는 음식은 `nutrition`이 `null`이다.

### POST `/nutrition/calculate`

음식과 섭취량으로 칼로리·영양소를 계산한다. 사용자가 양을 바꿀 때마다 미리보기 용도로 호출한다. 저장하지 않는다.

요청은 `amountG`와 `servingRatio` 중 하나만 보낸다.
```json
{ "foodId": 12, "servingRatio": 1.5 }
```
```json
{ "foodId": 12, "amountG": 250 }
```
응답 `200`
```json
{
  "success": true,
  "data": {
    "foodId": 12,
    "amountG": 450.0,
    "servingRatio": 1.5,
    "kcal": 315.0,
    "carbG": 12.0,
    "proteinG": 24.0,
    "fatG": 18.0,
    "inputType": "SERVING_RATIO"
  }
}
```

계산 규칙은 [ERD 설계 문서](ERD-설계-문서)의 "칼로리 계산 규칙"을 따른다.

- `amountG`와 `servingRatio`는 **정확히 하나만** 보낸다. 둘 다 보내거나 둘 다 없으면 `400 INVALID_REQUEST`.
- 음식의 기준 값 때문에 요청한 단위로 계산할 수 없으면 `422 AMOUNT_UNIT_NOT_SUPPORTED`. 어떤 단위가 가능한지는 `GET /foods/{foodId}`의 `nutrition.basisG`, `servingSizeG`로 알 수 있다.
- 응답의 `inputType`은 `amountG`를 보냈으면 `GRAM`, `servingRatio`를 보냈으면 `SERVING_RATIO`이다.
- 영양정보가 없는 음식이면 `422 NUTRITION_NOT_AVAILABLE`.

## 6. 식단

### POST `/meals`

사용자가 확정한 음식과 양을 저장한다. 서버가 칼로리를 다시 계산해 `kcalSnapshot`으로 저장한다.

요청
```json
{
  "mealType": "LUNCH",
  "eatenAt": "2026-10-14T12:30:00+09:00",
  "imageId": 101,
  "memo": "회사 근처 식당",
  "items": [
    {
      "foodId": 12,
      "sourceItemId": 9001,
      "servingRatio": 1.0,
      "inputType": "DEFAULT_SERVING"
    }
  ]
}
```

| 필드 | 설명 |
| --- | --- |
| mealType | `BREAKFAST` · `LUNCH` · `DINNER` · `SNACK` |
| imageId | 사진 없이 수동 기록이면 생략 |
| items[].sourceItemId | AI 후보에서 골랐으면 `itemId`, 수동 검색이면 생략 |
| items[].inputType | `DEFAULT_SERVING` · `SERVING_RATIO` · `GRAM` · `AI_ESTIMATE` |
| items[].amountG / servingRatio | 정확히 하나만 보낸다. 둘 다 보내거나 둘 다 없으면 `400`, 계산할 수 없는 조합이면 `422 AMOUNT_UNIT_NOT_SUPPORTED` |

응답 `201`
```json
{
  "success": true,
  "data": {
    "mealId": 3001,
    "totalKcal": 210.0,
    "items": [
      { "mealItemId": 4001, "foodId": 12, "kcalSnapshot": 210.0, "isUserCorrected": false }
    ]
  }
}
```

서버는 `kcalSnapshot`을 항상 다시 계산한다(클라이언트 값은 받지 않는다). 영양정보가 없는 음식은 칼로리를 계산할 수 없으므로 저장하지 않고 `422 NUTRITION_NOT_AVAILABLE`로 거절한다(DB의 `kcal_snapshot`은 NOT NULL이다). 인분 배율로 보냈고 1인분 중량을 알면 `amount_g`도 함께 채워 저장한다.

`isUserCorrected`는 서버가 정한다. 1순위 후보를 그대로 확정하면 `false`, 다른 후보나 검색한 음식을 고르면 `true`, 사진 없는 수동 기록은 `false`이다([ERD 설계 문서](ERD-설계-문서) 4.2절).

### GET `/meals`

| 쿼리 | 필수 | 설명 |
| --- | --- | --- |
| date | O | `YYYY-MM-DD` |

응답 `200`
```json
{
  "success": true,
  "data": {
    "date": "2026-10-14",
    "totalKcal": 1850.0,
    "meals": [
      {
        "mealId": 3001,
        "mealType": "LUNCH",
        "eatenAt": "2026-10-14T12:30:00+09:00",
        "totalKcal": 210.0,
        "items": [
          { "mealItemId": 4001, "nameKo": "김치찌개", "amountG": 300.0, "kcalSnapshot": 210.0 }
        ]
      }
    ]
  }
}
```

### PATCH `/meals/{mealId}/items/{mealItemId}`

음식이나 양을 수정한다. 바뀐 값으로 `kcalSnapshot`을 다시 계산한다. 음식이 바뀌면 `isUserCorrected`가 `true`가 되고, 양만 바꾸면 값이 바뀌지 않는다.

요청 (보내는 필드만 수정)
```json
{ "foodId": 13, "servingRatio": 0.5, "inputType": "SERVING_RATIO" }
```

### DELETE `/meals/{mealId}`

식단 기록과 하위 항목을 삭제한다. 응답 `204 No Content`.

## 7. 목표 · 통계

### GET `/goals` · PUT `/goals`

PUT 요청
```json
{
  "dailyKcal": 2000,
  "carbG": 280.0,
  "proteinG": 100.0,
  "fatG": 60.0
}
```

### GET `/stats/daily`

목표를 설정하지 않았으면 `goalKcal`과 `achievementRate`는 `null`이다.

| 쿼리 | 필수 | 설명 |
| --- | --- | --- |
| date | O | `YYYY-MM-DD` |

응답 `200`
```json
{
  "success": true,
  "data": {
    "date": "2026-10-14",
    "totalKcal": 1850.0,
    "goalKcal": 2000,
    "achievementRate": 0.925,
    "carbG": 250.0,
    "proteinG": 85.0,
    "fatG": 55.0
  }
}
```

### GET `/stats/monthly`

| 쿼리 | 필수 | 설명 |
| --- | --- | --- |
| month | O | `YYYY-MM` |

응답 `200`
```json
{
  "success": true,
  "data": {
    "month": "2026-10",
    "dailyTotals": [
      { "date": "2026-10-01", "totalKcal": 1920.0 }
    ],
    "avgKcal": 1880.0,
    "topFoods": [
      { "foodId": 12, "nameKo": "김치찌개", "count": 5 }
    ]
  }
}
```

## 8. 호출 순서 예시 (사진으로 기록하기)

```
1. POST /images                      → imageId
2. POST /recognitions {imageId}      → resultId (PENDING)
3. GET  /recognitions/{resultId}     → 후보 목록 (SUCCESS가 될 때까지 폴링)
4. POST /nutrition/calculate         → 사용자가 양을 바꿀 때마다 칼로리 미리보기
5. POST /meals                       → 확정·저장 (kcalSnapshot 저장)
6. GET  /stats/daily                 → 오늘 섭취 현황 갱신
```

인식에 실패하면 3번 대신 `GET /foods/search`로 음식을 직접 찾고 4~5번으로 이어간다.

## 9. 이 버전(v0.4)에 포함하지 않은 것

| 항목 | 비고 |
| --- | --- |
| 로그아웃, 토큰 갱신(refresh) | 로그인 시 받은 토큰이 만료되면 다시 로그인한다 |
| 목록 페이지네이션 | `GET /meals`는 하루 단위라 우선 생략 |
| 이미지·계정 삭제 | 사진 보관 정책이 정해지면 추가 |
| 비밀번호 재설정, 이메일 인증 | |

## 10. 변경 이력

| 버전 | 날짜 | 내용 |
| --- | --- | --- |
| v0.1 | 2026-10-14 | 초안 작성 |
| v0.2 | 2026-10-14 | 검토 반영: 단위 계산 불가(422), 재요청 처리, `isUserCorrected` 규칙, 시간대, 소유권, 미포함 항목 명시 |
| v0.3 | 2026-10-14 | 음식이 아닌 사진(신뢰도 미달) 처리 규칙, 영양정보 없는 음식 처리(`NUTRITION_NOT_AVAILABLE`) 추가 |
| v0.4 | 2026-10-14 | 이메일 대소문자 무시(`409 EMAIL_ALREADY_EXISTS`), 음식 검색의 포함 검색 방식 명시 |
| v0.5 | 2026-10-27 | `RECOGNITION_MIN_CONFIDENCE` 0.30 확정, 과제 시연용 구현(앱 → 추론 서버 직접 호출) 안내 |

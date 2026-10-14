# API 문서

> 상태: 초안 (v0.1) · 대상: 음식 사진 인식 및 칼로리 표시 프로그램
> 관련 문서: [전체 흐름 문서](전체-흐름-문서) · [ERD 설계 문서](ERD-설계-문서)

## 1. 공통 규칙

| 항목 | 내용 |
| --- | --- |
| Base URL | `/api/v1` |
| 형식 | 요청·응답 모두 `application/json` (이미지 업로드만 `multipart/form-data`) |
| 인증 | `Authorization: Bearer <JWT>` (회원가입·로그인 제외) |
| 시간 | ISO 8601, 예: `2026-10-14T12:30:00+09:00` |
| 단위 | 중량 g, 칼로리 kcal, 나트륨 mg |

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
| 413 | IMAGE_TOO_LARGE | 이미지 용량 초과 |
| 415 | UNSUPPORTED_IMAGE | 지원하지 않는 이미지 형식 |
| 422 | RECOGNITION_FAILED | 음식을 인식하지 못함 |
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

## 5. 음식 · 칼로리 계산

### GET `/foods/search`

음식 이름으로 검색한다. 동의어(`FOOD_ALIASES`)도 함께 검색한다. 인식에 실패했을 때 수동 등록에 쓴다.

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
| items[].amountG / servingRatio | 둘 중 하나 |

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

음식이나 양을 수정한다. 바뀐 값으로 `kcalSnapshot`을 다시 계산한다. 음식이 바뀌면 `isUserCorrected`가 `true`가 된다.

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

## 9. 변경 이력

| 버전 | 날짜 | 내용 |
| --- | --- | --- |
| v0.1 | 2026-10-14 | 초안 작성 |

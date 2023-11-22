<h1>유저(user)</h1>

필드 | 속성 | 설명 | 예시 값 | 객체 속성
-- | -- | -- | -- | --
id | uuid | PK |   | string
username | varchar | 계정 |   | string
password | varchar | 패스워드 |   | string
refresh_token | varchar | 리프레시 토큰 |   | string
created_at | timestamp | 생성날짜시간 |   | date
updated_at | timestamp | 수정날짜시간 |   | date
deleted_at | timestamp | 삭제날짜시간 |   | date

<h1>카테고리(category)</h1>

필드 | 속성 | 설명 | 예시 값 | 객체 속성
-- | -- | -- | -- | --
id | uuid | PK |   | string
name | varchar | 카테고리 이름 |   | string
created_at | timestamp | 생성날짜시간 |   | date
updated_at | timestamp | 수정날짜시간 |   | date
deleted_at | timestamp | 삭제날짜시간 |   | date

<h1>월별 예산(monthly_budget)</h1>

필드 | 속성 | 설명 | 예시 값 | 객체 속성
-- | -- | -- | -- | --
id | uuid | PK |   | string
user_id | uuid | 유저 FK |   | User
year | int2 | 예산 설정 년도 |   | number
month | int2 | 예산 설정 월 |   | number
total_amount | int4 | 월별 전체 예산 금액 |   | number
created_at | timestamp | 생성날짜시간 |   | date
updated_at | timestamp | 수정날짜시간 |   | date
deleted_at | timestamp | 삭제날짜시간 |   | date

<h1>카테고리별 예산(category_budget)</h1>

필드 | 속성 | 설명 | 예시 값 | 객체 속성
-- | -- | -- | -- | --
id | uuid | PK |   | string
monthly_budget_id | uuid | 월별 예산 FK |   | MonthlyBudget
category_id | uuid | 카테고리 FK |   | Category
amount | int4 | 카테고리 별 예산 금액 |   | number
created_at | timestamp | 생성날짜시간 |   | date
updated_at | timestamp | 수정날짜시간 |   | date
deleted_at | timestamp | 삭제날짜시간 |   | date

<h1>월별 지출(monthly_expense)</h1>

필드 | 속성 | 설명 | 예시 값 | 객체 속성
-- | -- | -- | -- | --
id | uuid | PK |   | string
user_id | uuid | 유저 FK |   | User
year | int2 | 지출 년도 |   | number
month | int2 | 지출 월 |   | number
total_amount | int4 | 월별 전체 지출 금액 |   | number
created_at | timestamp | 생성날짜시간 |   | date
updated_at | timestamp | 수정날짜시간 |   | date
deleted_at | timestamp | 삭제날짜시간 |   | date

<h1>카테고리별 지출(category_expense)</h1>

필드 | 속성 | 설명 | 예시 값 | 객체 속성
-- | -- | -- | -- | --
id | uuid | PK |   | string
monthly_expense_id | uuid | 월별 지출 FK |   | MonthlyExpense
category_id | uuid | 카테고리 FK |   | Category
date | int2 | 지출 일 |   | number
memo | varchar | 지출 메모 |   | string
amount | int4 | 카테고리 별 지출 금액 |   | number
excluding_in_total | boolean | 지출 금액 합계제외 여부 |   | boolean
created_at | timestamp | 생성날짜시간 |   | date
updated_at | timestamp | 수정날짜시간 |   | date
deleted_at | timestamp | 삭제날짜시간 |   | date

# ERD

![ERD](https://user-images.githubusercontent.com/56855262/284803683-4e79b351-4950-4df6-90f6-d48cf82a7172.png)

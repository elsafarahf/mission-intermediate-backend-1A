# VideoBelajar ERD Analysis

## 1. Entitas dan Atribut

### User
- user_id (PK)
- username
- email
- password
- full_name
- phone_number
- profile_picture
- registration_date
- last_login

### Tutor
- tutor_id (PK)
- user_id (FK)
- expertise
- bio
- rating
- total_students
- verification_status

### Course_Category
- category_id (PK)
- category_name
- description
- icon

### Course
- course_id (PK)
- tutor_id (FK)
- category_id (FK)
- course_name
- description
- price
- total_duration
- level (beginner/intermediate/advanced)
- thumbnail
- status (active/inactive)
- created_date

### Course_Module
- module_id (PK)
- course_id (FK)
- module_name
- sequence
- description

### Material
- material_id (PK)
- module_id (FK)
- material_type (video/summary/quiz)
- title
- content
- duration (for video)
- sequence

### My_Course
- enrollment_id (PK)
- user_id (FK)
- course_id (FK)
- enrollment_date
- progress_percentage
- status (active/completed/dropped)
- last_accessed

### Order
- order_id (PK)
- user_id (FK)
- course_id (FK)
- total_amount
- order_date
- status (pending/completed/cancelled)

### Payment
- payment_id (PK)
- order_id (FK)
- payment_method
- amount
- payment_date
- status (success/failed/pending)
- transaction_id

### Pretest
- pretest_id (PK)
- course_id (FK)
- title
- description
- passing_score

### Review
- review_id (PK)
- user_id (FK)
- course_id (FK)
- rating (1-5)
- comment
- review_date

## 2. Relasi Antar Entitas

1. User → Tutor (1:1) - Seorang user bisa menjadi tutor
2. Tutor → Course (1:N) - One tutor can create many courses
3. Course_Category → Course (1:N) - One category has many courses
4. Course → Course_Module (1:N) - One course has many modules
5. Course_Module → Material (1:N) - One module has many materials
6. User → My_Course (1:N) - User can enroll in many courses
7. Course → My_Course (1:N) - One course can be taken by many users
8. User → Order (1:N) - User can create many orders
9. Course → Order (1:N) - One course can be ordered multiple times
10. Order → Payment (1:1) - One order has one payment
11. Course → Pretest (1:1) - One course has one pretest
12. User → Review (1:N) - User can give many reviews
13. Course → Review (1:N) - One course can have many reviews
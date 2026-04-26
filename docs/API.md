# Programming Academy - API Documentation

دليل API لمنصة تعليم البرمجة

## Base URL

```
Development: http://localhost:4000/api
Production: https://api.programmingacademy.com/api
```

## Authentication

جميع الطلبات المحمية تتطلب JWT Token في الرأس:

```
Authorization: Bearer your_jwt_token
```

---

## Endpoints

### 1. Authentication (المصادقة) 🔐

#### تسجيل مستخدم جديد
```
POST /auth/register
Content-Type: application/json

{
  "username": "john_doe",
  "email": "john@example.com",
  "password": "secure_password",
  "first_name": "John",
  "last_name": "Doe"
}

Response: 201
{
  "id": "uuid",
  "username": "john_doe",
  "email": "john@example.com",
  "token": "jwt_token"
}
```

#### دخول المستخدم
```
POST /auth/login
Content-Type: application/json

{
  "email": "john@example.com",
  "password": "secure_password"
}

Response: 200
{
  "id": "uuid",
  "username": "john_doe",
  "email": "john@example.com",
  "token": "jwt_token"
}
```

#### خروج المستخدم
```
POST /auth/logout
Authorization: Bearer token

Response: 200
{
  "message": "تم تسجيل الخروج بنجاح"
}
```

---

### 2. Courses (الكورسات) 📚

#### الحصول على جميع الكورسات
```
GET /courses
Query Parameters:
- category: string (optional)
- level: string (optional) - beginner, intermediate, advanced
- search: string (optional)
- page: number (default: 1)
- limit: number (default: 10)

Response: 200
{
  "data": [
    {
      "id": "uuid",
      "title": "Python Basics",
      "description": "...",
      "category": "Python",
      "level": "beginner",
      "rating": 4.5,
      "enrolled_count": 1000
    }
  ],
  "pagination": {
    "total": 50,
    "page": 1,
    "limit": 10
  }
}
```

#### الحصول على كورس معين
```
GET /courses/:id

Response: 200
{
  "id": "uuid",
  "title": "Python Basics",
  "description": "...",
  "lessons": [
    {
      "id": "uuid",
      "title": "Introduction",
      "order": 1
    }
  ]
}
```

#### إنشاء كورس جديد (Admin Only)
```
POST /courses
Authorization: Bearer token
Content-Type: application/json

{
  "title": "Advanced Python",
  "description": "...",
  "category_id": "uuid",
  "level": "advanced"
}

Response: 201
{
  "id": "uuid",
  "title": "Advanced Python"
}
```

---

### 3. Lessons (الدروس) 📖

#### الحصول على دروس الكورس
```
GET /courses/:courseId/lessons

Response: 200
{
  "data": [
    {
      "id": "uuid",
      "title": "Lesson 1",
      "order": 1,
      "content": "...",
      "duration": 30
    }
  ]
}
```

#### الحصول على درس معين
```
GET /lessons/:id

Response: 200
{
  "id": "uuid",
  "title": "Lesson 1",
  "content": "...",
  "exercises": [...]
}
```

---

### 4. Enrollments (التسجيل في الكورسات) 📝

#### التسجيل في كورس
```
POST /enrollments
Authorization: Bearer token
Content-Type: application/json

{
  "course_id": "uuid"
}

Response: 201
{
  "id": "uuid",
  "user_id": "uuid",
  "course_id": "uuid",
  "enrolled_at": "2024-01-01T00:00:00Z"
}
```

#### الحصول على كورسات المستخدم
```
GET /users/:userId/courses
Authorization: Bearer token

Response: 200
{
  "data": [
    {
      "id": "uuid",
      "title": "Python Basics",
      "progress": 45
    }
  ]
}
```

---

### 5. Submissions (تقديم التمارين) ✅

#### تقديم حل التمرين
```
POST /submissions
Authorization: Bearer token
Content-Type: application/json

{
  "exercise_id": "uuid",
  "code": "print('Hello World')"
}

Response: 201
{
  "id": "uuid",
  "is_correct": true,
  "output": "Hello World"
}
```

---

### 6. Certificates (الشهادات) 🏆

#### الحصول على شهادات المستخدم
```
GET /users/:userId/certificates
Authorization: Bearer token

Response: 200
{
  "data": [
    {
      "id": "uuid",
      "course": "Python Basics",
      "issued_at": "2024-01-01T00:00:00Z"
    }
  ]
}
```

---

### 7. Forum (المنتدى) 💬

#### إنشاء منشور
```
POST /forum/posts
Authorization: Bearer token
Content-Type: application/json

{
  "title": "How to...",
  "content": "...",
  "course_id": "uuid"
}

Response: 201
{
  "id": "uuid",
  "title": "How to...",
  "author": "john_doe"
}
```

#### الحصول على المنشورات
```
GET /forum/posts
Query Parameters:
- course_id: string (optional)
- page: number
- limit: number

Response: 200
{
  "data": [...]
}
```

#### الرد على منشور
```
POST /forum/posts/:postId/replies
Authorization: Bearer token
Content-Type: application/json

{
  "content": "..."
}

Response: 201
{
  "id": "uuid",
  "content": "..."
}
```

---

## Status Codes

- `200` - OK
- `201` - Created
- `400` - Bad Request
- `401` - Unauthorized
- `403` - Forbidden
- `404` - Not Found
- `500` - Internal Server Error

---

## Error Response

```json
{
  "error": {
    "message": "وصف الخطأ",
    "code": "ERROR_CODE",
    "details": {}
  }
}
```

---

## Rate Limiting

- 100 requests per minute per IP

---

## Versioning

الإصدار الحالي: v1

المستقبل: تخطيط للإصدار v2
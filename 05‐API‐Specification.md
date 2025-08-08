# API Specification – Dolly

## 1. Authentication
- JWT token in Authorization header.
- Refresh token endpoint.

---

## 2. Endpoints Examples
### Users
- POST /auth/register
- POST /auth/login
- GET /users/{id}
- PATCH /users/{id}

### Products
- GET /products
- GET /products/{id}
- POST /products
- PATCH /products/{id}

### Q&A
- GET /products/{id}/questions
- POST /products/{id}/questions
- POST /questions/{id}/answers

### Blog
- GET /blog
- POST /blog
- GET /blog/{id}

---

## 3. Status Codes
- 200 OK
- 201 Created
- 400 Bad Request
- 401 Unauthorized
- 404 Not Found

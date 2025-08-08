# Technical Design Document (TDD) – Dolly

## 1. Technology Stack
- **Backend**: FastAPI (Python)
- **Database**: PostgreSQL + Redis cache
- **Auth**: JWT, OAuth2
- **API Docs**: OpenAPI/Swagger
- **Testing**: pytest
- **Deployment**: Docker, CI/CD

---

## 2. Architecture
- API-first, RESTful design.
- Modular, microservices-ready.
- Event-driven (message queue ready).
- Redis caching layer.

---

## 3. Security
- RBAC.
- Data encryption in transit/at rest.
- SQL injection, XSS, CSRF prevention.
- Security headers.

---

## 4. Performance
- <200ms API response target.
- Load balancing.
- Horizontal scaling.

---

## 5. Monitoring
- Real-time performance tracking.
- Error logging.
- System health monitoring.

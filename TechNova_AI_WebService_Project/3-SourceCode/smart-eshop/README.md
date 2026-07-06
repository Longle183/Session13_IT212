# TechNova Smart E-Shop - Spring Boot Backend

## 1. Technology Stack
- Java 21
- Spring Boot 3.3.5
- Spring Security 6 + JWT
- Spring Data JPA / Hibernate
- MySQL 8
- Bean Validation
- Swagger OpenAPI

## 2. How to Run

### Step 1: Create database
```sql
CREATE DATABASE technova_shop CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

### Step 2: Update database password
Open `src/main/resources/application.properties` and change:
```properties
spring.datasource.username=root
spring.datasource.password=123456
```

### Step 3: Run
```bash
mvn spring-boot:run
```

Swagger UI:
```text
http://localhost:8080/swagger-ui.html
```

## 3. Demo Accounts
The system seeds these accounts automatically:

| Role | Email | Password |
|---|---|---|
| Manager | manager@technova.vn | 123456 |
| Staff | staff@technova.vn | 123456 |

## 4. Required RBAC Rules
- `GET /api/v1/public/products`: public
- `/api/v1/admin/products/**`: STAFF or MANAGER
- `/api/v1/admin/users/**`: MANAGER only

## 5. N+1 Query Handling
This project avoids common N+1 issues by:
- Using `FetchType.LAZY` on entity relationships.
- Using `@EntityGraph` in repositories when fetching roles, cart items, products, and order items.
- Disabling Open Session in View with `spring.jpa.open-in-view=false`.
- Setting `hibernate.default_batch_fetch_size=50`.

Key examples:
- `UserRepository.findByEmail()` fetches user roles by `@EntityGraph`.
- `OrderRepository.findWithItemsById()` fetches order items and products by `@EntityGraph`.
- `CartRepository.findByUserId()` fetches cart items and product details by `@EntityGraph`.

## 6. Test Flow
1. Login as manager:
```http
POST /api/v1/auth/login
{
  "email":"manager@technova.vn",
  "password":"123456"
}
```
2. Copy the token.
3. Use header:
```http
Authorization: Bearer <token>
```
4. Test admin product API or user role API.

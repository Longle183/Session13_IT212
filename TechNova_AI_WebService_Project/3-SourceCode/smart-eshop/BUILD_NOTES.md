# Build Notes

I prepared this as a runnable Maven Spring Boot project.

## Requirements
- Java 21
- Maven 3.9+
- MySQL 8+

## Build commands
```bash
cd 3-SourceCode/smart-eshop
mvn clean package
mvn spring-boot:run
```

## If MySQL password is different
Edit `src/main/resources/application.properties`:
```properties
spring.datasource.username=root
spring.datasource.password=YOUR_PASSWORD
```

## First API to test
```http
GET http://localhost:8080/api/v1/public/products
```

## Login demo manager
```http
POST http://localhost:8080/api/v1/auth/login
Content-Type: application/json

{
  "email": "manager@technova.vn",
  "password": "123456"
}
```

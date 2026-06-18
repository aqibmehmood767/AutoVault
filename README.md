# AutoVault
AutoVault is a Java Spring Boot–based backend system for managing dealer and vehicle inventory. It provides scalable REST APIs for handling vehicle data, dealer records, and stock operations, showcasing clean code, modular design, and real-world backend development practices.

---

## 🚀 Tech Stack
- Spring Boot
- Spring Data JPA / Hibernate
- H2 Database

---

## ✨ Features
- Multi-tenant architecture using `X-Tenant-Id`
- Dealer & Vehicle CRUD operations
- Pagination & sorting support
- Advanced filtering for vehicle search
- Subscription-based dealer management
- Admin-level analytics (global scope)

---

## 🔐 Headers / Security
- `X-Tenant-Id` (Required for all tenant-specific operations)
- `X-Role = GLOBAL_ADMIN` (Required for admin APIs)

---

## H2 Console
http://localhost:8080/h2-console

---

## 🧱 Architecture Overview

- Modular Monolith design
- Tenant enforcement at filter level + database query layer
- Global admin operations are not tenant-scoped
- Clean separation of controller, service, and repository layers

---

## ⚙️ Validation Rules
- Email format validation enforced
- Required field validation implemented
- Request-level validation handled via Spring validation

---

## 🔒 Security Design
- Header-based role validation
- Tenant isolation enforced
- Unauthorized cross-tenant access returns `403 Forbidden`
- Missing tenant header returns `400 Bad Request`

---

## Notes
- Cross-tenant access returns 403
- Missing tenant returns 400

---

## ▶️ How to Run
```bash
mvn spring-boot:run
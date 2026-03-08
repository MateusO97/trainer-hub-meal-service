# 🍽️ Meal Service

[![Kotlin](https://img.shields.io/badge/Kotlin-1.9.22-7F52FF?style=flat&logo=kotlin)](https://kotlinlang.org/)
[![Spring Boot](https://img.shields.io/badge/Spring_Boot-3.2.3-6DB33F?style=flat&logo=springboot)](https://spring.io/projects/spring-boot)
[![Status](https://img.shields.io/badge/Status-Not_Started-red?style=flat)](#)

Meal logging, planning, and tracking service for Trainer Hub platform.

---

## 🔗 Trainer Hub Ecosystem

**📚 [Documentation Hub](https://github.com/MateusO97/trainer-hub-docs)** | **🗺️ [Ecosystem Map](https://github.com/MateusO97/trainer-hub-docs/blob/master/ECOSYSTEM-MAP.md)** | **📋 [All Repositories](https://github.com/MateusO97/trainer-hub-docs/blob/master/REPOSITORIES.md)** | **🔌 [API Contracts](https://github.com/MateusO97/trainer-hub-docs/blob/master/docs/API-CONTRACTS.md)**

---

## 📋 Overview

The **Meal Service** handles everything related to meal logging and planning:
- Meal logging (what users ate)
- Meal plans (created by nutritionists)
- Meal templates & favorites
- Photo attachments
- Quick logging from recents
- Scheduled meal reminders

This service is part of **Wave 2** (core business logic) and depends on User Service and Food DB Service.

---

## ✨ Features

- ✅ Meal logging (breakfast, lunch, dinner, snacks, custom)
- ✅ Photo upload & attachment (S3 integration)
- ✅ Meal plans (nutritionist-created)
- ✅ Meal templates for quick logging
- ✅ Favorite meals
- ✅ Copy from recent meals
- ✅ Scheduled meal reminders (RabbitMQ)
- ✅ Nutritional calculations per meal
- ✅ Meal history & search

---

## 🏗️ Architecture

**Port**: `8084`  
**Database**: PostgreSQL  
**Cache**: Redis  
**Message Broker**: RabbitMQ  
**Pattern**: Clean Architecture (Controller → Service → Repository → Entity)

### Dependencies
- **Auth Service** (8081) - Token validation
- **User Service** (8082) - User preferences
- **Food DB Service** (8083) - Food nutritional data

### Events Published
- `meal.logged` → Nutrition Service, Tracking Service, AI Service
- `meal.reminder` → Notification Service

### API Endpoints

```
POST   /api/v1/meals
GET    /api/v1/meals?userId={userId}&date={date}&mealType={type}
GET    /api/v1/meals/{mealId}
PATCH  /api/v1/meals/{mealId}
DELETE /api/v1/meals/{mealId}
POST   /api/v1/meals/{mealId}/photo
GET    /api/v1/meal-plans/{userId}/current
POST   /api/v1/meal-plans
GET    /api/v1/meal-plans/{planId}
GET    /api/v1/meals/templates
POST   /api/v1/meals/favorites
GET    /api/v1/meals/favorites/{userId}
GET    /api/v1/meals/recent/{userId}
```

---

## 🚀 Quick Start

```bash
# Clone repository
git clone https://github.com/MateusO97/trainer-hub-meal-service.git
cd trainer-hub-meal-service

# Start dependencies (PostgreSQL + Redis + RabbitMQ)
docker-compose up -d

# Build and run
./gradlew bootRun

# Run tests
./gradlew test

# Check code quality
./gradlew ktlintCheck detekt
```

---

## 🗄️ Database Schema

### Tables
- `meals` - Logged meals with foods
- `meal_foods` - Many-to-many relationship (meal ↔ foods)
- `meal_plans` - Nutritionist-created plans
- `meal_templates` - Reusable meal configurations
- `favorite_meals` - User favorites
- `meal_photos` - S3 URLs for meal photos
- `meal_reminders` - Scheduled reminder settings

See full schema in `src/main/resources/db/migration/V1__initial_schema.sql`

---

## 📡 Event-Driven Architecture

### Published Events

#### `meal.logged`
Published when user logs a meal. Consumed by:
- **Nutrition Service** - Update daily summary
- **Tracking Service** - Update adherence metrics
- **AI Service** - Improve recommendations

**Payload**:
```json
{
  "eventId": "uuid",
  "eventType": "meal.logged",
  "timestamp": "2024-03-08T12:35:00Z",
  "userId": "uuid",
  "mealId": "uuid",
  "mealType": "LUNCH",
  "totalCalories": 650,
  "totalProtein": 45,
  "totalCarbs": 70,
  "totalFat": 15
}
```

#### `meal.reminder`
Published by scheduled jobs for meal reminders. Consumed by:
- **Notification Service** - Send push/email notification

---

## 📚 Documentation

- **[API Contract](https://github.com/MateusO97/trainer-hub-docs/blob/master/docs/API-CONTRACTS.md#4-meal-service-apis)** - Detailed API specification
- **[Architecture](https://github.com/MateusO97/trainer-hub-docs/blob/master/docs/02-ARCHITECTURE.md)** - Overall system design
- **[Engineering Standards](https://github.com/MateusO97/trainer-hub-docs/blob/master/docs/INFRASTRUCTURE/)** - Coding guidelines

---

## 🧪 Testing

- **Unit Tests**: ≥80% coverage required
- **Integration Tests**: TestContainers for PostgreSQL + RabbitMQ
- **Contract Tests**: Pact for API contracts

```bash
./gradlew test jacocoTestReport
open build/reports/jacoco/test/html/index.html
```

---

## 🛠️ Tech Stack

| Component | Technology |
|-----------|-----------|
| Language | Kotlin 1.9.22 |
| Framework | Spring Boot 3.2.3 |
| Database | PostgreSQL 15 |
| Cache | Redis 7.0 |
| Message Broker | RabbitMQ 3.12 |
| Storage | AWS S3 (meal photos) |
| Build Tool | Gradle 8.6 |
| Testing | JUnit 5, Mockito, TestContainers |
| Linting | ktlint 11.6.1, detekt 1.23.0 |
| Documentation | SpringDoc OpenAPI 2.3.0 |

---

## 🤝 Contributing

See [Git Workflow](https://github.com/MateusO97/trainer-hub-docs/blob/master/docs/INFRASTRUCTURE/GIT-WORKFLOW.md) and [Coding Standards](https://github.com/MateusO97/trainer-hub-docs/blob/master/docs/INFRASTRUCTURE/CODING-STANDARDS.md).

1. Create feature branch: `git checkout -b feature/MEAL-001-description`
2. Implement with tests (≥80% coverage)
3. Run linting: `./gradlew ktlintCheck detekt`
4. Create PR following [PR Standards](https://github.com/MateusO97/trainer-hub-docs/blob/master/docs/INFRASTRUCTURE/PR-STANDARDS.md)
5. Wait for CI/CD and code review

---

## 📄 License

MIT License - See [LICENSE](LICENSE)

---

**Part of [Trainer Hub Platform](https://github.com/MateusO97/trainer-hub-docs)** 🏋️

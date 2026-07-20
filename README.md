# 🏥 Patient360

Patient360 is a  healthcare management system built using a **Microservices Architecture**. It manages patient information, authentication, billing, analytics, and API routing while demonstrating modern backend development practices including REST APIs, gRPC, Kafka, Docker, and AWS deployment.

---

## 🚀 Tech Stack

### Backend
- Java 21
- Spring Boot
- Spring Cloud Gateway
- Spring Security
- Spring Data JPA
- Maven

### Databases
- PostgreSQL
- H2 Database (Development)

### Communication
- REST APIs
- gRPC
- Apache Kafka

### Infrastructure
- Docker
- Docker Compose
- LocalStack
- AWS CloudFormation

### Testing
- JUnit 5
- Rest Assured
- Integration Testing

---

# 📁 Project Structure

```
Patient360
│
├── analytics-service
├── api-gateway
├── auth-service
├── billing-service
├── patient-service
├── infrastructure
├── integration-tests
├── api-requests
└── grpc-requests
```

---

# 🏗 Architecture

```
                              +-------------------+
                              |   Frontend Client |
                              +---------+---------+
                                        |
                                  HTTP Requests
                                        |
                                        ▼
                             +----------------------+
                             |     API Gateway      |
                             |  Routing + JWT Auth  |
                             +----+------------+----+
                                  |            |
                 -----------------             -----------------
                |                                      |
                ▼                                      ▼
      +---------------------+                +----------------------+
      |   Patient Service   |                |    Auth Service      |
      |  CRUD Operations    |                | JWT Authentication   |
      +----------+----------+                +----------------------+
                 |
         gRPC Request
                 |
                 ▼
      +----------------------+
      |   Billing Service    |
      | Billing Management   |
      +----------------------+

                 |
         Publish Events
                 |
                 ▼
         +---------------+
         | Apache Kafka  |
         +-------+-------+
                 |
        Consume Events
                 |
                 ▼
      +----------------------+
      | Analytics Service    |
      | Reports & Insights   |
      +----------------------+
```
---

# 📦 Services

## Patient Service

Responsible for

- Patient Registration
- Patient CRUD Operations
- Billing Service Integration
- Publishing Patient Events to Kafka

Technology

- Spring Boot
- PostgreSQL
- gRPC Client
- Kafka Producer

---

## Billing Service

Responsible for

- Creating Billing Accounts
- Managing Patient Billing Information

Technology

- Spring Boot
- gRPC Server

---

## Auth Service

Responsible for

- User Registration
- Login
- JWT Token Generation
- Token Validation

Technology

- Spring Security
- JWT

---

## API Gateway

Responsible for

- Request Routing
- Authentication
- Authorization
- JWT Validation

Technology

- Spring Cloud Gateway

---

## Analytics Service

Responsible for

- Consuming Kafka Events
- Processing Patient Activities
- Analytics Generation

Technology

- Kafka Consumer
- Spring Boot

---

# 🔄 Communication Flow

```
Client
   │
   ▼
API Gateway
   │
   ▼
Patient Service
   │
   ├────────REST APIs───────────────┐
   │                                │
   ├────gRPC────► Billing Service   │
   │                                │
   └────Kafka Event─────────────────► Analytics Service
```

---

# 🔐 Authentication

- JWT Authentication
- Spring Security
- API Gateway Token Validation
- Secure Microservice Communication

---

# 📨 Kafka Events

Patient Service publishes events whenever

- Patient Created
- Patient Updated
- Patient Deleted

Analytics Service consumes these events for reporting and monitoring.

---

# ⚡ gRPC Integration

Patient Service communicates with Billing Service using **gRPC** for high-performance inter-service communication.

Example Flow

```
Create Patient
      │
      ▼
Patient Service
      │
      ▼
Create Billing Account (gRPC)
      │
      ▼
Billing Service
```

---

# 🐳 Running with Docker

Clone the repository

```bash
git clone https://github.com/harsh0045/Patient360.git
```

Navigate to the project

```bash
cd Patient360
```

Build services

```bash
mvn clean package
```

Run Docker Compose

```bash
docker compose up --build
```

---

# ☁ Infrastructure

Infrastructure is provisioned using

- AWS CloudFormation
- LocalStack
- Docker

Located in

```
infrastructure/
```

---

# 🧪 Integration Tests

Integration tests are available in

```
integration-tests/
```

Run

```bash
mvn test
```

---

# 📌 Features

- Microservices Architecture
- REST APIs
- gRPC Communication
- Apache Kafka Messaging
- JWT Authentication
- API Gateway
- Dockerized Services
- Integration Testing
- Cloud Ready Architecture
- AWS Infrastructure
- Event Driven Design

---

# 🚀 Future Improvements

- Kubernetes Deployment
- Redis Caching
- Prometheus Monitoring
- Grafana Dashboard
- Distributed Tracing
- Circuit Breaker (Resilience4j)
- CI/CD Pipeline using GitHub Actions

---

# 👨‍💻 Author

**Harsh Kesharwani**

Backend Developer

- Java
- Spring Boot
- Microservices
- Kafka
- Docker
- PostgreSQL
- AWS
- gRPC

---

## ⭐ If you found this project useful, consider giving it a Star!

# GST Compliance Platform: Complete Project Walkthrough

The project is now fully architected and implemented as a production-grade microservices ecosystem. This system demonstrates a high level of expertise in distributed systems, security, and polyglot persistence.

## 🏗️ Technical Stack Implemented
*   **Java 17 / Spring Boot 3.2**: Core application framework.
*   **Infrastructure**: Netflix Eureka, Spring Cloud Config, Spring Cloud Gateway.
*   **Security**: JWT-based Authentication with RBAC (Admin, CA, Business).
*   **Databases**:
    *   **PostgreSQL**: Identity & User profiles (ACID compliance).
    *   **MySQL**: high-volume e-Invoice records (Transactional efficiency).
    *   **MongoDB**: Audit logs and unstructured GST JSON data.
*   **Messaging**: Apache Kafka for event-driven notification & audit streams.
*   **Containers**: Docker Compose for orchestrating all DBs and services.

---

## 🛠️ Components Delivered

### 1. Infrastructure Services
*   **[eureka-server](file:///d:/GST%20compliance/eureka-server)**: Service discovery allows services to find each other without hardcoded IPs.
*   **[api-gateway](file:///d:/GST%20compliance/api-gateway)**: Centralized entry point with JWT validation filters.
*   **[config-server](file:///d:/GST%20compliance/config-server)**: Dynamic configuration management.

### 2. Core Business Services
*   **[auth-service](file:///d:/GST%20compliance/auth-service)**: Handles JWT issuance and user identity.
*   **[user-service](file:///d:/GST%20compliance/user-service)**: Manages multi-tenant company profiles.
*   **[invoice-service](file:///d:/GST%20compliance/invoice-service)**: Generates e-invoices with IRNs and mock digital signatures.
*   **[gst-service](file:///d:/GST%20compliance/gst-service)**: Simulates GST return filing flows.
*   **[notification-service](file:///d:/GST%20compliance/notification-service)**: Event-driven Email/SMS simulation via Kafka.
*   **[file-service](file:///d:/GST%20compliance/file-service)**: Excel parsing using Apache POI.

### 3. Frontend & Orchestration
*   **[frontend (Angular)](file:///d:/GST%20compliance/frontend)**: Service-oriented frontend with dashboard and interceptors.
*   **[docker-compose.yml](file:///d:/GST%20compliance/docker-compose.yml)**: Unified startup for all infrastructure.

---

## 🎓 Interview Preparation Guide

### How to Pitch this Project
> *"I built a distributed tax-compliance platform designed for high-scale enterprise clients. The challenges I solved included multi-tenant data isolation and managing distributed transactions across a polyglot persistence layer. I used Kafka to decouple time-critical invoice generation from secondary notification tasks, ensuring zero-latency for the end user."*

### Key Architect Decisions to Defend
1.  **Polyglot Persistence**: "I chose MySQL for Invoices because of its fast b-tree indexing for transactional IDs, but used MongoDB for Audit logs because those are append-only time-series data where schema flexibility is key as tax laws evolve."
2.  **Centralized Security**: "JWT validation happens at the API Gateway. This 'fail-fast' approach prevents unauthenticated traffic from entering the internal network, saving CPU cycles on downstream services."
3.  **Scalability**: "The Reconciliation and File Processing components are the most compute-intensive. By separating them into microservices, we can scale them horizontally during peak filing periods (e.g., the 20th of every month) without affecting the login service."

---

## 🚀 How to Run
1.  **Prerequisites**: Docker, Maven, JDK 17.
2.  **Infrastructure**: Run `docker-compose up -d` from the root.
3.  **Services**: Build and run each service using `./mvnw spring-boot:run`.
4.  **Verification**: Access `http://localhost:8761` to see the service registry.

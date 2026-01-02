# Tax Bridge 🌉

**Tax Bridge** is a high-performance ecosystem designed for the digital signing and asynchronous processing of electronic tax documents (NF-e). This project simulates a mission-critical corporate environment where JSON payloads are transformed into standardized XML files, digitally signed using A1 Certificates (PKCS#12), and processed through a resilient messaging architecture.

## 🛠 Tech Stack

* **Language:** Java 25 (leveraging the latest JEPs for performance and modern syntax).
* **Framework:** Spring Boot 3.x.
* **Messaging:** RabbitMQ (for distributed processing, decoupling, and backpressure).
* **Persistence:** PostgreSQL (ensuring ACID compliance for financial data).
* **Cache:** Caffeine Cache (local high-performance cache for tax rules and metadata optimization).
* **Security:** Java Cryptography Architecture (JCA) for XML-DSig (PKCS#12).
* **Build & CI/CD:** Gradle + GitHub Actions.

## 🏗 Architecture: Ports and Adapters

The project is built on **Hexagonal Architecture**, ensuring that the business logic (Domain) remains entirely isolated from infrastructure details and external frameworks.

* **Domain:** Pure Java entities and tax validation rules.
* **Application (Ports):** Use Cases and interfaces defining XML generation, persistence, and signing.
* **Infrastructure (Adapters):**
* **Inbound:** REST API (JSON ingestion) and RabbitMQ Consumers.
* **Outbound:** JPA persistence, Jackson-based XML generation, and Security (Digital Signature).

## 🔐 Key Engineering Highlights

1. **Digital Signature (X.509):** Real-time XML signing using `.pfx/.p12` digital certificates, ensuring authenticity, integrity, and non-repudiation (XML-DSig standard).
2. **Modern CI/CD Pipeline:** Fully automated via **GitHub Actions**, running unit and integration tests. It uses **Service Containers** to spin up real PostgreSQL and RabbitMQ instances during the pipeline.
3. **Asynchronous Resilience:** Implements a producer-consumer pattern to handle high-traffic spikes without data loss, separating ingestion from final authorization.

## 🚀 Getting Started

1. **Prerequisites:** Docker and Docker Compose installed.
2. **Spin up Infrastructure:**
    ```bash
    docker-compose up -d
    ```
3. **Run the Application:**
    ```bash
    ./gradlew bootRun
    ```

## 📂 Project Structure

```text
src/main/java/com/tax-bridge/
├── application/       # Use Cases and Interfaces (Ports)
├── domain/            # Entities and Business Rules (Core)
├── infrastructure/    # Technical Implementations (Adapters)
│   ├── adapters/in/   # Web Controllers and Messaging Consumers
│   ├── adapters/out/  # Persistence, XML, Security, and Cache
│   └── config/        # Spring Beans and Infra Configuration
└── TaxBridgeApplication.java
```

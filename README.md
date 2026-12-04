# E-Commerce Platform

A full-stack microservices-based e-commerce platform that demonstrates product management, inventory validation, order placement, event-driven notifications, authentication, and distributed observability.

**GitHub Repository:** https://github.com/thorat-pratik/E-commerce-platform/tree/master

## Features

- Browse and display products
- Create products through the Angular frontend
- Place orders with quantity and user details
- Validate stock through the inventory service
- Authenticate users with Keycloak using OIDC
- Publish order events through Kafka
- Send order confirmation emails
- Aggregate API documentation through Swagger
- Monitor services with Prometheus and Grafana
- Distributed tracing with Micrometer and Tempo
- Centralized logging with Loki
- Deploy the platform locally with Docker Compose or Kubernetes

## Technology Stack

### Frontend
- Angular 18
- TypeScript
- Tailwind CSS
- RxJS
- OpenID Connect / OAuth 2.0

### Backend
- Java 21
- Spring Boot 3.2
- Spring Cloud Gateway
- Spring Data JPA
- Spring Data MongoDB
- Spring Security
- Spring Kafka
- Resilience4j
- SpringDoc OpenAPI
- Lombok
- Flyway

### Infrastructure
- MySQL
- MongoDB
- Apache Kafka
- Kafka Schema Registry
- Keycloak
- Docker and Docker Compose
- Kubernetes
- Prometheus
- Grafana
- Loki
- Tempo
- Kafka UI
- Mailtrap

## Architecture

The application uses a microservices architecture behind an API gateway.

```text
Angular Frontend
       │
       ▼
API Gateway :9000
       ├── Product Service :8080
       ├── Order Service :8081
       ├── Inventory Service :8082
       └── Notification Service :8083
```

### Services

| Service | Responsibility | Data Store |
|---|---|---|
| API Gateway | Routes requests, authenticates JWTs, applies resilience policies | — |
| Product Service | Creates and lists products | MongoDB |
| Order Service | Validates inventory and creates orders | MySQL |
| Inventory Service | Checks whether an SKU is in stock | MySQL |
| Notification Service | Consumes order events and sends emails | — |

### Order Flow

1. The user authenticates through Keycloak.
2. The Angular frontend sends an order request to the API gateway.
3. The gateway forwards the request to the order service.
4. The order service calls the inventory service.
5. If stock is available, the order is saved.
6. An `order-placed` event is published to Kafka.
7. The notification service consumes the event and sends a confirmation email.

## Project Structure

```text
E-commerce-platform/
├── api-gateway/
├── product-service/
├── order-service/
├── inventory-service/
├── notification-service/
├── frontend/
├── docker/
├── k8s/
├── docker-compose.yml
├── pom.xml
└── Architecture.png
```

## Prerequisites

- Java 21
- Maven
- Node.js and npm
- Docker and Docker Compose
- Angular CLI
- Kubernetes and Kind, if using Kubernetes deployment

## Run with Docker Compose

Start the infrastructure:

```bash
docker compose up -d
```

This starts MongoDB, MySQL, Kafka, Schema Registry, Kafka UI, Keycloak, Loki, Prometheus, Tempo, and Grafana.

Stop the infrastructure:

```bash
docker compose down
```

## Run the Backend

From the repository root:

```bash
mvn clean install
mvn spring-boot:run -pl api-gateway
mvn spring-boot:run -pl product-service
mvn spring-boot:run -pl order-service
mvn spring-boot:run -pl inventory-service
mvn spring-boot:run -pl notification-service
```

Run each service in a separate terminal.

### Default Local Ports

| Component | Port |
|---|---:|
| Angular frontend | 4200 |
| API gateway | 9000 |
| Product service | 8080 |
| Order service | 8081 |
| Inventory service | 8082 |
| Notification service | 8083 |
| Keycloak | 8181 |
| Kafka | 9092 |
| Schema Registry | 8085 |
| Grafana | 3000 |
| Prometheus | 9090 |

## Run the Frontend

```bash
cd frontend
npm install
npm start
```

Open `http://localhost:4200`.

## API Documentation

After starting the services, open:

```text
http://localhost:9000/swagger-ui.html
```

The gateway exposes an aggregated Swagger interface for the product, order, and inventory APIs.

## Kubernetes Deployment

The repository includes Kind setup scripts and Kubernetes manifests:

```bash
cd k8s/kind
./create-kind-cluster.sh
```

Review and apply the manifests from `k8s/manifests`:

```bash
kubectl apply -f k8s/manifests/infrastructure
kubectl apply -f k8s/manifests/applications
```

## Observability

The platform includes:

- Prometheus metrics
- Grafana dashboards
- Loki log aggregation
- Tempo distributed tracing
- Spring Boot Actuator endpoints
- Resilience4j health indicators

## Security

The API gateway acts as an OAuth 2.0 resource server. JWT validation is integrated with Keycloak, and the Angular frontend uses OpenID Connect to obtain and renew access tokens.

## Future Improvements

- Add automated unit and integration test coverage
- Move secrets and credentials to environment variables
- Add inventory reservation and stock decrement during checkout
- Add payment processing
- Add cart and checkout state
- Introduce Spring Cloud service discovery
- Add CI/CD pipelines
- Add Helm charts
- Add production-ready TLS and secret management

## License

This project is licensed under the [MIT License](LICENSE).

## Author

[Pratik Thorat](https://github.com/thorat-pratik)

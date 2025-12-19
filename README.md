# Microservices Architecture Project

A Spring Cloud-based microservices application demonstrating service discovery, API gateway, centralized configuration, and business services.

## Architecture

This project implements a microservices architecture with the following components:

```
┌─────────────────┐
│   API Gateway   │ (gateway-svc)
└────────┬────────┘
         │
    ┌────┴─────────────────┐
    │                      │
┌───▼────────┐    ┌───────▼──────┐
│ Customer   │    │  Inventory   │
│  Service   │    │   Service    │
└────────────┘    └──────────────┘
         │                │
         └────────┬───────┘
                  │
         ┌────────▼────────┐
         │ Service         │
         │ Discovery       │
         │ (Eureka)        │
         └─────────────────┘
                  │
         ┌────────▼────────┐
         │ Config Server   │
         └─────────────────┘
                  │
         ┌────────▼────────┐
         │  Config Repo    │
         └─────────────────┘
```

## Services

### 1. **config-svc** (Config Server)

- **Port**: 8888 (default)
- **Purpose**: Centralized configuration management using Spring Cloud Config Server
- **Dependencies**: config-repo

### 2. **discovery-svc** (Eureka Server)

- **Port**: 8761 (default)
- **Purpose**: Service registry and discovery using Netflix Eureka
- **Dashboard**: http://localhost:8761

### 3. **gateway-svc** (API Gateway)

- **Port**: 8080 (default)
- **Purpose**: Single entry point for all microservices, routing and load balancing
- **Technology**: Spring Cloud Gateway

### 4. **customer-svc** (Customer Service)

- **Purpose**: Manages customer data and operations
- **Features**:
  - Customer entity management
  - REST API endpoints
  - Custom projections (email)
  - Spring Data JPA repositories

### 5. **inventory-svc** (Inventory Service)

- **Purpose**: Manages inventory and product data
- **Features**: Business logic for inventory management

### 6. **config-repo** (Configuration Repository)

- **Purpose**: Stores configuration files for all services
- **Files**:
  - `application.properties` - Common configuration
  - `customer-svc.properties` - Customer service config
  - `inventory-svc.properties` - Inventory service config
  - `billing-svc.properties` - Billing service config (future)

## Prerequisites

- Java 17 or higher
- Gradle 8.x
- Git

## Getting Started

### 1. Clone the Repository

```bash
git clone <repository-url>
cd tp
```

### 2. Start Services in Order

**Step 1: Start Config Server**

```bash
cd config-svc
./gradlew bootRun
# Wait until server is ready on port 8888
```

**Step 2: Start Discovery Service**

```bash
cd discovery-svc
./gradlew bootRun
# Wait until Eureka is ready on port 8761
```

**Step 3: Start Business Services**

```bash
# Terminal 1
cd customer-svc
./gradlew bootRun

# Terminal 2
cd inventory-svc
./gradlew bootRun
```

**Step 4: Start API Gateway**

```bash
cd gateway-svc
./gradlew bootRun
```

### 3. Verify Services

- **Eureka Dashboard**: http://localhost:8761
- **Config Server**: http://localhost:8888/customer-svc/default
- **API Gateway**: http://localhost:8080

## Building the Project

Build all services:

```bash
# Build each service individually
cd config-svc && ./gradlew build
cd ../discovery-svc && ./gradlew build
cd ../gateway-svc && ./gradlew build
cd ../customer-svc && ./gradlew build
cd ../inventory-svc && ./gradlew build
```

## Configuration

Configuration files are stored in `config-repo/` and managed by the Config Server. Each service fetches its configuration from the Config Server on startup.

To modify configuration:

1. Edit the appropriate `.properties` file in `config-repo/`
2. Restart the Config Server
3. Restart the affected service or trigger a refresh

## API Endpoints

### Customer Service

- `GET /customers` - Get all customers
- `GET /customers/{id}` - Get customer by ID
- `POST /customers` - Create new customer
- `PUT /customers/{id}` - Update customer
- `DELETE /customers/{id}` - Delete customer

### Inventory Service

- (Add endpoints as implemented)

## Technology Stack

- **Spring Boot** - Application framework
- **Spring Cloud Config** - Centralized configuration
- **Spring Cloud Netflix Eureka** - Service discovery
- **Spring Cloud Gateway** - API gateway
- **Spring Data JPA** - Data persistence
- **Gradle** - Build tool

## Project Structure

```
tp/
├── config-repo/           # Configuration files
├── config-svc/           # Config Server
├── discovery-svc/        # Eureka Server
├── gateway-svc/          # API Gateway
├── customer-svc/         # Customer microservice
├── inventory-svc/        # Inventory microservice
└── README.md
```

## Development

### Running Individual Services

Each service can be run independently using Gradle:

```bash
cd <service-name>
./gradlew bootRun
```

### Testing

Run tests for a specific service:

```bash
cd <service-name>
./gradlew test
```

## Troubleshooting

### Service Not Registering with Eureka

- Ensure Discovery Service is running
- Check `application.properties` for correct Eureka URL
- Wait 30-60 seconds for registration

### Config Server Not Found

- Verify Config Server is running on port 8888
- Check `bootstrap.properties` or `application.properties` for config server URL

### Port Already in Use

- Check if another service is using the port
- Modify port in service configuration

## Future Enhancements

- [ ] Add billing-svc
- [ ] Implement distributed tracing (Zipkin/Sleuth)
- [ ] Add API documentation (Swagger/OpenAPI)
- [ ] Implement circuit breakers (Resilience4j)
- [ ] Add monitoring (Spring Boot Admin)
- [ ] Containerization with Docker
- [ ] Kubernetes deployment

## Author

Achraf

## License

[Add your license here]

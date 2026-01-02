# Microservices Project (Client & Car Management)

This project demonstrates a microservices architecture using Spring Boot, Docker, Consul for service discovery and configuration, and Eureka as an alternative discovery server. Ideally suited for managing clients, cars, and reservations.

## Architecture

The system consists of the following microservices:

*   **Gateway Service**: Entry point for all external requests, routing them to the appropriate services.
*   **Discovery Services**:
    *   **Consul**: Primary service for discovery and distributed configuration.
    *   **Eureka Server**: Alternative service registry.
*   **Client Service**: Manages client entities.
*   **Voiture Service**: Manages car (voiture) entities.
*   **Database**: MySQL database for permanent storage.

## Prerequisites

Ensure you have the following installed locally:

*   [Java 17](https://www.oracle.com/java/technologies/javase/jdk17-archive-downloads.html) or higher
*   [Maven](https://maven.apache.org/)
*   [Docker](https://www.docker.com/) & [Docker Compose](https://docs.docker.com/compose/)

## Getting Started

### 1. Clone the Repository

```bash
git clone <repository-url>
cd conteneurisation-microservices
```

### 2. Build the Services

To ensure all JAR files are generated before building the Docker images, run:

```bash
mvn clean package -DskipTests
```
*Note: Run this in the root directory if there is a parent pom, or individually in each service directory.*

### 3. Run with Docker Compose

Start the entire ecosystem with a single command:

```bash
docker-compose up -d --build
```

This command will:
1.  Start the **MySQL** database.
2.  Start **Consul** and **Eureka**.
3.  Start **phpMyAdmin**.
4.  Start the application microservices (**Gateway**, **Client**, **Voiture**).

## Services Overview & Access Ports

| Service | Port | Description |
| :--- | :--- | :--- |
| **Gateway Service** | `8888` | Main API Gateway. Access other services through this. |
| **Eureka Server** | `8761` | Service Registry Dashboard. |
| **Consul** | `8500` | Consul UI for service discovery & KV store. |
| **Client Service** | `8088` | Direct access to Client Service API. |
| **Voiture Service** | `8089` | Direct access to Car Service API. |
| **MySQL** | `3306` | Database Port. |
| **phpMyAdmin** | `8081` | Web interface for managing the database. |

## Usage

### Accessing Endpoints via Gateway

The API Gateway routes traffic to the specific microservices.

*   **Clients**: `http://localhost:8888/CLIENT-SERVICE/clients`
*   **Cars**: `http://localhost:8888/VOITURE-SERVICE/voitures`

### Database Management

You can manage the **Micro_ClientDB** and **Micro_VoitureDB** databases via phpMyAdmin:

*   **URL**: `http://localhost:8081`
*   **Server**: `mysql`
*   **Username**: `root`
*   **Password**: `root`

## Configuration

The services are configured to use **Consul** for configuration management. Check the `bootstrap.yml` or `application.yml` in each service for specific configuration settings.

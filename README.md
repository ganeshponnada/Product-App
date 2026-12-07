# Product Management Application

A full-stack Product Management application built using **Java 21, Spring Boot, PostgreSQL, Maven, Docker, and Docker Compose**.

The application provides REST APIs to create, retrieve, update, and delete product records. It includes a web-based frontend and a PostgreSQL database. The application and database are containerized and run together using Docker Compose.

## 1. Project Architecture

```text
+---------------------+
|    Frontend (UI)    |
|    HTML / CSS / JS  |
+----------+----------+
           |
           v
+---------------------+
| Spring Boot Backend |
| REST APIs           |
| Controller          |
| Service             |
| Repository (JPA)    |
+----------+----------+
           |
           v
+---------------------+
|     PostgreSQL      |
|     Database        |
+---------------------+
```

### Application flow

1. The user interacts with the frontend.
2. The frontend sends HTTP requests to the Spring Boot backend.
3. The Controller receives the requests.
4. The Service layer handles application logic.
5. The Repository layer communicates with PostgreSQL through Spring Data JPA.
6. The database stores and retrieves product information.
7. The backend returns the response to the frontend.

## 2. Features

- Create new products.
- View all products.
- Update existing products.
- Delete products.
- PostgreSQL database integration.
- RESTful API development using Spring Boot.
- Docker multi-stage image build.
- Docker Compose orchestration.
- Persistent PostgreSQL storage using a named volume.
- Database health check before application startup.

## 3. Technologies Used

| Technology | Purpose |
|---|---|
| Java 21 | Programming language |
| Spring Boot 3.5.0 | Backend framework |
| Spring Data JPA | Database operations |
| Hibernate | ORM |
| PostgreSQL 16 | Relational database |
| Maven | Build tool |
| Docker | Application containerization |
| Docker Compose | Multi-container orchestration |
| HTML, CSS, JavaScript | Frontend |
| Git and GitHub | Version control |

## 4. Project Structure

```text
Product-App/
│
├── src/
│   └── main/
│       ├── java/
│       │   └── personal/project/productapp/
│       │       ├── controller/
│       │       ├── entity/
│       │       ├── repository/
│       │       ├── service/
│       │       └── ProductAppApplication.java
│       │
│       └── resources/
│           ├── application.properties
│           └── static/
│               ├── index.html
│               ├── script.js
│               └── style.css
│
├── Dockerfile
├── docker-compose.yml
├── pom.xml
├── .gitignore
├── .env.example
└── README.md
```

## 5. Prerequisites

Install the following before running the project:

- Git
- Docker Desktop with Docker Compose
- VS Code (optional)

Java and Maven are used inside the Docker build stage, so a separate local Java/Maven installation is not required for the Docker Compose workflow.

## 6. Clone the Repository

```bash
git clone https://github.com/ganeshponnada/Product-App.git

cd Product-App
```

## 7. Configure Environment Variables

Create a `.env` file in the project root directory.

Example:

```env
POSTGRES_DB=productdb
POSTGRES_USER=postgres
POSTGRES_PASSWORD=ChangeThisToYourOwnStrongPassword
SERVER_PORT=8094
```

Use your own strong database password.

**Important:** The `.env` file contains private credentials and is excluded from Git using `.gitignore`. Never commit it to GitHub.

## 8. Build and Run Using Docker Compose

Validate the Docker Compose configuration:

```bash
docker compose config --quiet
```

Build the application image and start the containers:

```bash
docker compose up --build -d
```

Check the running containers:

```bash
docker compose ps
```

View application logs:

```bash
docker compose logs -f product-app
```

View PostgreSQL logs:

```bash
docker compose logs -f postgres-db
```

## 9. Access the Application

After both containers start successfully, open:

**Frontend:**

http://localhost:8094

**Backend API:**

http://localhost:8094/products

**PostgreSQL connection from the host:**

- Host: `localhost`
- Port: `5433`
- Database: `productdb`

The application container connects to PostgreSQL internally using the Compose service name `postgres-db` and port `5432`.

## 10. Docker Compose Architecture

The project contains two services:

### PostgreSQL service

- Image: `postgres:16-alpine`
- Container name: `postgres-db`
- Container port: `5432`
- Host port: `5433`
- Named volume: `postgres-data`
- Health check: `pg_isready`

### Spring Boot application service

- Image: `product-app:v1`
- Container name: `product-app`
- Container port: `8094`
- Host port: `8094`
- Connects to PostgreSQL using Docker Compose service discovery.

The application waits for PostgreSQL to become healthy before starting.

### Data persistence

The named volume `postgres-data` stores PostgreSQL data outside the container lifecycle.

Stopping or recreating the containers without removing the volume preserves the database data.

## 11. REST API Endpoints

Base URL:

`http://localhost:8094/products`

| HTTP Method | Endpoint | Description |
|---|---|---|
| GET | `/products` | Retrieve all products |
| POST | `/products` | Create a product |
| PUT | `/products/{id}` | Update a product |
| DELETE | `/products/{id}` | Delete a product |

### Example API requests

**GET – Retrieve products**

```bash
curl http://localhost:8094/products
```

**POST – Create a product**

```bash
curl -X POST http://localhost:8094/products \
-H "Content-Type: application/json" \
-d '{"name":"Laptop","price":55000,"quantity":10}'
```

**PUT – Update a product**

```bash
curl -X PUT http://localhost:8094/products/2 \
-H "Content-Type: application/json" \
-d '{"name":"Laptop","price":60000,"quantity":15}'
```

**DELETE – Delete a product**

```bash
curl -X DELETE http://localhost:8094/products/2
```

Replace the ID with an existing product ID when updating or deleting.

## 12. Stop the Application

Stop and remove the project containers and network:

```bash
docker compose down
```

The PostgreSQL named volume is preserved by this command.

**Warning:** Do not use `docker compose down -v` unless you intentionally want to delete the database volume and its stored data.

## 13. DevOps Implementation

The following DevOps practices were implemented in this project:

- Created a multi-stage Dockerfile to separate application build and runtime stages.
- Containerized the Spring Boot application.
- Containerized PostgreSQL.
- Configured services using Docker Compose.
- Used environment variables for database configuration.
- Configured a PostgreSQL health check.
- Used Docker Compose service discovery for container communication.
- Configured persistent database storage using a named volume.
- Verified application deployment and REST API CRUD operations using curl.

### Possible future enhancements

- Jenkins CI/CD pipeline integration.
- Automated build and test stages.
- GitHub webhook integration.
- Automated image publishing.
- Cloud deployment.

These are future enhancements and are not claimed as completed in this project phase.

## 14. Project Verification

The following activities were completed during testing:

- Docker Compose configuration validation.
- Docker image build.
- PostgreSQL container startup and health verification.
- Spring Boot application startup.
- Frontend access through the browser.
- GET, POST, PUT, and DELETE API verification.
- Database connectivity verification.

## 15. Repository and Contribution

**Maintainer / Contributor:** Ganesh Ponnada

**GitHub:** https://github.com/ganeshponnada

**Project Repository:** https://github.com/ganeshponnada/Product-App

This repository is a fork of the original project. The fork was used for hands-on learning, project configuration, Docker Compose deployment, and implementation verification. Original project ownership and contributions are acknowledged.

---

**Project:** Product Management Application

**Status:** Dockerized application deployment and CRUD verification completed.

make some changes

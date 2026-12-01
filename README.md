# 🛍️ NOVA STORE
### Full-Stack E-Commerce Application

A modern full-stack e-commerce application built with **Angular, Node.js, Express, and MySQL**, containerized with **Docker Compose** and monitored using **Prometheus and Grafana**.

[![CI](https://github.com/dhahrysywar1-lgtm/nova-store/actions/workflows/ci.yml/badge.svg)](https://github.com/dhahrysywar1-lgtm/nova-store/actions/workflows/ci.yml)
![Angular](https://img.shields.io/badge/Angular-19-DD0031?logo=angular&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-22-339933?logo=node.js&logoColor=white)
![Express](https://img.shields.io/badge/Express-4-000000?logo=express)
![MySQL](https://img.shields.io/badge/MySQL-8-4479A1?logo=mysql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-Monitoring-E6522C?logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-Dashboards-F46800?logo=grafana&logoColor=white)

---

## 📌 Table of Contents

- [Overview](#-overview)
- [Features](#-features)
- [Technology Stack](#-technology-stack)
- [Architecture](#-architecture)
- [Project Structure](#-project-structure)
- [Getting Started](#-getting-started)
- [Docker Services](#-docker-services)
- [API Documentation](#-api-documentation)
- [Testing](#-testing)
- [CI/CD](#-cicd)
- [Monitoring](#-monitoring)
- [Security](#-security)
- [Future Improvements](#-future-improvements)

## 🚀 Overview

Nova Store is a full-stack e-commerce application designed to demonstrate the development and deployment of a modern web application.

The application provides an online shopping experience with product browsing, search, filtering, a shopping cart, and an administration interface for managing products.

The project also integrates containerization, automated testing, continuous integration, and application monitoring.

## ✨ Features

### 🛒 E-Commerce
- Product catalog and product details.
- Product search and category filtering.
- Price sorting and pagination.
- Shopping cart.
- Responsive user interface.

### ⚙️ Product Administration
- Create products.
- Display and retrieve products.
- Update product information.
- Delete products.
- Backend validation and database persistence.

### 🧪 Quality and Operations
- REST API with Express.
- MySQL database integration.
- Automated backend tests.
- Docker Compose deployment.
- GitHub Actions CI workflow.
- Prometheus metrics collection.
- Grafana monitoring dashboards.

## 🧰 Technology Stack

| Layer | Technologies |
|---|---|
| Frontend | Angular 19, TypeScript, HTML, CSS |
| Backend | Node.js 22, Express.js |
| Database | MySQL 8 |
| Database Driver | mysql2 |
| Testing | Jest, Supertest |
| Containers | Docker, Docker Compose |
| CI/CD | GitHub Actions |
| Monitoring | Prometheus, Grafana |
| Version Control | Git, GitHub |

## 🏗️ Architecture

```text
                  USER
                   |
                   v
          ANGULAR FRONTEND
             Port 8080
                   |
                   v
          EXPRESS REST API
             Port 8000
              /       \
             v         v
          MYSQL     /metrics
          Port 3306     |
                        v
                   PROMETHEUS
                    Port 9090
                        |
                        v
                     GRAFANA
                    Port 3000
```

Docker Compose orchestrates the application services and their network communication.

## 📁 Project Structure

```text
nova-store/
│
├── .github/
│   └── workflows/
│       └── ci.yml
│
├── backend/
│   ├── src/
│   ├── tests/
│   ├── package.json
│   └── Dockerfile
│
├── frontend/
│   └── Angular application
│
├── database/
│   ├── schema.sql
│   ├── seed.sql
│   └── init.sql
│
├── monitoring/
│   └── prometheus.yml
│
├── docker-compose.yml
├── .dockerignore
├── .gitignore
├── API_DOCUMENTATION.md
└── README.md
```

## 🚀 Getting Started

### Prerequisites

Install the following tools:

- Git
- Docker Desktop with WSL2 integration
- Docker Compose
- Node.js 22+ (for local development and tests)

### 1. Clone the repository

```bash
git clone https://github.com/dhahrysywar1-lgtm/nova-store.git
cd nova-store
```

### 2. Configure environment variables

Create your local `.env.docker` file and configure the variables required by `docker-compose.yml`.

Keep passwords and other secrets out of Git. The local `.env.docker` file should remain untracked.

### 3. Start the application

```bash
docker compose --env-file .env.docker up --build -d
```

### 4. Check running services

```bash
docker compose --env-file .env.docker ps
```

### 5. Stop the application

```bash
docker compose --env-file .env.docker down
```

To stop the services without deleting persistent data, do not add `-v`.

## 🐳 Docker Services

| Service | Purpose | Local URL |
|---|---|---|
| Frontend | Angular application | http://localhost:8080 |
| Backend | Express REST API | http://localhost:8000 |
| Backend Health | API and database health | http://localhost:8000/api/health |
| Prometheus | Metrics collection | http://localhost:9090 |
| Grafana | Monitoring dashboards | http://localhost:3000 |
| MySQL | Relational database | Port 3306 |

The MySQL database is intended to be accessed by the application through the Docker network.

## 🔌 API Documentation

The backend exposes a REST API for product management.

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/health` | Check API and database health |
| GET | `/api/products` | Retrieve products |
| GET | `/api/products/:id` | Retrieve a product |
| POST | `/api/products` | Create a product |
| PUT | `/api/products/:id` | Update a product |
| DELETE | `/api/products/:id` | Delete a product |
| GET | `/metrics` | Expose Prometheus metrics |

For request examples and response formats, see [API_DOCUMENTATION.md](API_DOCUMENTATION.md).

## 🧪 Testing

Backend tests use Jest and Supertest.

Run tests locally:

```bash
cd backend
npm ci
npm test
```

The test suite covers product operations, validation, error handling, and database interactions.

**Latest recorded local test result:** 16 tests passed.

To build the Angular frontend:

```bash
cd frontend
npm ci
npx ng build
```

## 🔄 CI/CD

GitHub Actions is used to automate project checks.

The CI workflow is located at:

```text
.github/workflows/ci.yml
```

It includes automated backend and frontend validation.

The workflow helps detect integration and code issues before changes are merged into the main branch.

## 📊 Monitoring

Nova Store integrates Prometheus and Grafana to observe backend performance.

### Prometheus

Prometheus collects metrics from the backend through:

```text
http://backend:8000/metrics
```

It also monitors its own metrics endpoint.

### Grafana

Grafana connects to Prometheus as a data source and provides dashboards for application monitoring.

Metrics available include:

- Backend availability.
- HTTP request counts.
- CPU usage.
- Process memory usage.
- Node.js heap usage.
- HTTP error counts.

Monitoring dashboard screenshots can be added here as the project documentation evolves.

## 🔐 Security

The project includes several security practices:

- Parameterized SQL queries.
- Backend input validation.
- Restricted sorting parameters.
- Environment-based configuration.
- Exclusion of local environment files from Git.
- Dependency vulnerability auditing.

**Important:** The administration interface is a learning/demo feature and does not currently provide authentication. The application should not be exposed publicly as a production e-commerce service without additional security controls.

The checkout functionality is a demonstration and does not process real payments.

## 🔮 Future Improvements

- User registration and authentication.
- Role-based authorization.
- Secure administration access.
- Real payment integration.
- Improved monitoring and alerting.
- Additional integration and frontend tests.
- Production deployment.

## 👩‍💻 Author

**Dhahri Siwar**

GitHub: [@dhahrysywar1-lgtm](https://github.com/dhahrysywar1-lgtm)

---

⭐ If you find this project interesting, feel free to explore the repository and its development history.

**Built as a full-stack development and DevOps learning project.**

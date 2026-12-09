# FastAPI E-Commerce Backend

A RESTful E-Commerce Backend API built using **Python, FastAPI, PostgreSQL, SQLAlchemy, and Redis**. The application provides user authentication, product management, shopping cart functionality, order processing, and caching.

## Features

- **User Authentication**
  - User registration and login
  - Secure password hashing
  - JWT-based authentication
  - Protected API endpoints
  - Token expiration

- **Product Management**
  - Create, read, update, and delete products
  - Product listing APIs
  - Redis-based product caching

- **Shopping Cart**
  - Add products to cart
  - Update cart item quantities
  - Remove items from cart
  - View cart details

- **Order Management**
  - Place orders from shopping carts
  - Order and order-item management
  - Product price snapshots in order items
  - Database transaction handling

- **Database**
  - PostgreSQL integration
  - SQLAlchemy ORM
  - Alembic database migrations

- **Caching**
  - Redis integration
  - Product data caching
  - Cache expiration using TTL

- **Containerization**
  - Docker
  - Docker Compose
  - Separate API, PostgreSQL, and Redis services

- **API Testing**
  - Interactive API documentation and manual endpoint testing through Swagger UI
  - Additional manual API testing using Postman

## Tech Stack

| Technology | Purpose |
|---|---|
| Python | Backend programming |
| FastAPI | REST API framework |
| PostgreSQL | Relational database |
| SQLAlchemy | ORM |
| Alembic | Database migrations |
| Redis | Caching |
| JWT | Authentication |
| Pydantic | Data validation |
| Docker | Containerization |
| Docker Compose | Multi-container management |
| Postman | API testing |
| Git & GitHub | Version control |

## Project Structure

```text
ecommerce-backend/
|-- alembic/
|   |-- versions/
|
|-- app/
|   |-- api/
|   |   |-- auth.py
|   |   |-- product.py
|   |   |-- cart.py
|   |   |-- order.py
|   |
|   |-- core/
|   |   |-- security.py
|   |   |-- redis_client.py
|   |
|   |-- models/
|   |-- schemas/
|   |-- database.py
|   |-- main.py
|
|-- .dockerignore
|-- .gitignore
|-- Dockerfile
|-- docker-compose.yml
|-- requirements.txt
|-- alembic.ini
|-- README.md

## Prerequisites

- Python 3.12 or compatible version
- PostgreSQL
- Redis
- Docker Desktop (recommended for containerized setup)
- Git

## Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/99771333/fastapi-ecommerce-backend.git

cd fastapi-ecommerce-backend
```

### 2. Create and activate virtual environment

Windows PowerShell:

```powershell
python -m venv myvenv

.\myvenv\Scripts\Activate.ps1
```

### 3. Install dependencies

```powershell
pip install -r requirements.txt
```

### 4. Configure environment variables

Create a `.env` file in the project root.

Configure the required variables:

```env
DATABASE_URL=your_database_connection_string
SECRET_KEY=your_random_secret_key
POSTGRES_PASSWORD=your_postgres_password
```

Use your own database credentials and a strong randomly generated secret key.

**Important:** Never commit your `.env` file or database credentials to GitHub.

### 5. Run database migrations

```powershell
alembic upgrade head
```

### 6. Start the application

For local development:

```powershell
python -m uvicorn app.main:app --reload --port 8000
```

## Running with Docker Compose

Make sure Docker Desktop is running.

Build and start all services:

```powershell
docker compose up -d --build
```

Check running containers:

```powershell
docker compose ps
```

View application logs:

```powershell
docker compose logs -f api
```

Stop services:

```powershell
docker compose down
```

**Note:** The command above does not remove named database volumes.

## API Documentation

After starting the application, access:

- Swagger UI: http://localhost:8000/docs
- ReDoc: http://localhost:8000/redoc
- API Root: http://localhost:8000/

## API Modules

| Module | Description |
|---|---|
| Authentication | Registration, login, JWT authentication |
| Products | Product CRUD and listing |
| Cart | Shopping cart operations |
| Orders | Order placement and management |

## Project Status

Core backend functionality has been implemented, including authentication, product management, shopping cart operations, order processing, PostgreSQL integration, Redis caching, and Docker containerization.

Manual API testing has been performed using Swagger UI and Postman. Deployment verification is the next step.

## Author

**Yash Koushal**

GitHub: https://github.com/99771333

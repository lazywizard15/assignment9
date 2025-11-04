# Module 9: FastAPI, Docker, and PostgreSQL Project

This project is a multi-container web application environment built for a school assignment. It uses Docker Compose to orchestrate a FastAPI application, a PostgreSQL database, and a pgAdmin management interface.

## Description

The primary goal of this project is to demonstrate a containerized development workflow. The services are defined in `docker-compose.yml` to create an isolated network where:
* **FastAPI (`web`)**: A minimal Python backend service.
* **PostgreSQL (`db`)**: The relational database for persistent data storage.
* **pgAdmin (`pgadmin`)**: A web-based GUI for managing the PostgreSQL database.

This setup allows for practicing SQL operations (CRUD) in a persistent, containerized database.

---

## 🚀 Setup and Installation

### Prerequisites

* [Docker](https://www.docker.com/get-started)
* [Docker Compose](https://docs.docker.com/compose/install/) (comes with Docker Desktop)

### 1. Clone the Repository

Clone this repository to your local machine:
```bash
git clone [https://github.com/lazywizard15/assignment9.git](https://github.com/lazywizard15/assignment9.git)
cd assignment9

2. Run with Docker Compose
From the root directory of the project (where your docker-compose.yml file is), run the following command:
docker-compose up --build

3. Stop the Application
To stop all running services, press Ctrl + C in the terminal.

To stop and remove the containers, networks, and volumes, run:
docker-compose down -v

FastAPI Application
URL: http://localhost:8000/

Description: You should see a JSON response like {"message": "FastAPI is running!"}.

pgAdmin (Database Management)
URL: http://localhost:5050

Login:

Username: admin@example.com

Password: admin (These are set in your docker-compose.yml file)

Connecting pgAdmin to the PostgreSQL Database
After logging into pgAdmin, right-click Servers > Create > Server....

General Tab: Give your server a name (e.g., fastapi-db-local).

Connection Tab: Fill in the following details (these come from your docker-compose.yml):

Host name/address: db

Port: 5432

Maintenance database: fastapi_db

Username: postgres

Password: postgres

Click Save.
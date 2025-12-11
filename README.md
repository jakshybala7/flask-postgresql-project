# Flask + PostgreSQL + Docker — Web Application

This project is a containerized Flask application connected to a PostgreSQL database.  
The setup follows modern best practices and demonstrates a clean, scalable backend architecture with Docker-based deployment.

---

## Project Structure

flask_postgres_app/
│
├── app/
│ ├── init.py
│ ├── config.py
│ ├── models.py
│ └── routes.py
│
├── Dockerfile
├── docker-compose.yml
├── requirements.txt
└── README.md


---


## Features

- Flask backend application
- PostgreSQL database container
- SQLAlchemy ORM
- Multi-container environment using Docker Compose
- Clean project structure suitable for extension
- Simple API endpoint for demonstration

---

## Running the Application

### 1. Make sure Docker is installed  
https://www.docker.com/get-started/

### 2. Build and start the containers:

```bash
docker-compose up --build


Once the containers start, the application will be available at:
👉 http://127.0.0.1:5000
or
👉 http://localhost:5001

---

API Endpoints
GET /
Returns:

{
  "message": "Flask + Docker + PostgreSQL app is running!"
}

---

Technologies Used:

Python 3
Flask
PostgreSQL
SQLAlchemy
Docker
Docker Compose

---

Environment Variables (Optional)
For more advanced setups, you may configure environment variables using a .env file.
can be loaded into the Docker services with env_file: in docker-compose.yml

---

Future Improvements can be ->

Adding authentication
Adding CRUD API endpoints
Implementing migration system (Flask-Migrate)
Adding unit tests and CI/CD pipeline





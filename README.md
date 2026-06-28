# TaskFlow API

A REST API for task management built with FastAPI and PostgreSQL, developed as a portfolio project to demonstrate backend engineering and database integration skills.

---

## Tech Stack

- **FastAPI** — web framework for building REST APIs
- **PostgreSQL** — relational database
- **SQLAlchemy** — ORM for database interaction
- **Pydantic** — data validation and serialisation
- **Docker & Docker Compose** — containerisation and service orchestration

---

## Features

Full CRUD support is provided across all task resources. Each task carries a title, description, priority level, completion status, and a creation timestamp assigned automatically at insertion time.

---

## Endpoints

| Method | Endpoint | Description |
|---|---|---|
| POST | /tasks | Create a new task |
| GET | /tasks | Retrieve all tasks |
| GET | /tasks/{id} | Retrieve a task by ID |
| PUT | /tasks/{id} | Update a task |
| DELETE | /tasks/{id} | Delete a task |

---

## Running the Project

Docker and Docker Compose are required.

```bash
docker compose up --build
```

The API is then available at `http://localhost:8000`. Interactive documentation is served automatically at `http://localhost:8000/docs`.

---

## Project Structure

```
TaskFlow/
├── main.py          # API endpoints
├── models.py        # SQLAlchemy database models
├── schemas.py       # Pydantic schemas
├── database.py      # Database connection and session
├── requirements.txt
├── Dockerfile
└── docker-compose.yml
```
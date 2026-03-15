# Docker Compose Real World Project

A production-style 3-tier application using Docker Compose.

## Architecture
- **Nginx** — reverse proxy, handles all incoming traffic on port 80
- **Flask** — Python web application on port 5000
- **PostgreSQL** — database with persistent storage

## Stack
Docker | Docker Compose | Python Flask | PostgreSQL | Nginx

## How to Run

### Prerequisites
- EC2 instance (Amazon Linux 2) or any Linux machine
- Docker and Docker Compose installed

### Steps
```bash
git clone https://github.com/aimananjum/docker-compose-project
cd docker-compose-project
docker-compose up -d
```

### Endpoints
| Endpoint | Description |
|----------|-------------|
| GET /    | Home page   |
| GET /health | Health check |
| GET /users | List users from DB |

## Key Concepts Demonstrated
- Multi-container orchestration
- Custom bridge networking (containers talk by service name)
- Named volumes for persistent database storage
- Health checks and depends_on
- Nginx as reverse proxy in front of Flask
- Environment variables for configuration
```

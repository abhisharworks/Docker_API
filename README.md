# Docker API — Student Management Service

A lightweight, stateless Student Management API built with FastAPI. The service is containerized with Docker, tested with pytest, and includes a GitHub Actions workflow for continuous integration and Docker image publishing.

**Maintainer:** Abhishar Singh Fartyal  
**Student ID:** 590011510

## Project Overview

HTTP requests pass through logging middleware that records the method, path, response status, and latency. The application is stateless, allowing multiple instances to run behind a reverse proxy.

## Project Structure

```text
.
├── .github/workflows/ActionsYaml.yaml
├── .env.example
├── .gitignore
├── automationTesting.py
├── docker-compose.yml
├── Dockerfile
├── main.py
├── nginx.conf
├── render.yaml
├── requirements.txt
└── README.md
```

## API Routes

| Method | Route | Description |
| :--- | :--- | :--- |
| GET | `/` | Service metadata and available routes |
| GET | `/health` | Service liveness check |
| GET | `/students` | List student records |
| GET | `/students/{student_id}` | Retrieve a student by ID |
| POST | `/students` | Create a student record |
| PUT | `/students/{student_id}` | Update a student record |
| DELETE | `/students/{student_id}` | Delete a student record |

Interactive OpenAPI documentation is available at `/docs`.

## Local Setup

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
uvicorn main:app --reload --port 8000
```

On Windows PowerShell, activate the virtual environment with `.venv\\Scripts\\Activate.ps1`.

## Automated Testing

Run the API test suite with:

```bash
pytest automationTesting.py -v
```

## Docker

Build and start the service:

```bash
docker compose up -d --build
```

View logs and stop the service:

```bash
docker compose logs -f
docker compose down
```

For a manual build:

```bash
docker build -t <your_docker_username>/fastapi-app:v0.1 .
docker run --rm -p 8000:8000 <your_docker_username>/fastapi-app:v0.1
```

## Scaling and Load Balancing

The supplied Nginx configuration distributes requests across two application instances on ports 8001 and 8002. Ensure that `host.docker.internal` resolves in your Docker environment before starting the proxy.

## CI/CD

The GitHub Actions workflow runs the test suite on pushes and pull requests targeting `main`. After tests pass, pushes to `main` build and publish the `v0.1` and `latest` Docker image tags.

Configure these repository secrets under **Settings → Secrets and variables → Actions**:

- `DOCKERUSERNAME`: Docker Hub username.
- `DOCKERTOKEN`: Docker Hub access token.

## Deployment

The repository includes a Render Blueprint in `render.yaml`. Connect the repository to Render and deploy it as a Docker-backed web service. Verify the deployment through `/health` and `/docs`.

## Maintainer

Abhishar Singh Fartyal  
Student ID: 590011510

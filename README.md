# Cloud-Native FastAPI Application — CI/CD & Docker Deployment

A cloud-native FastAPI application demonstrating automated testing,
Docker containerization, CI/CD automation, container image publishing,
and cloud deployment.

## Live Application

- **Live API:** https://cloud-native-fastapi.onrender.com
- **Swagger API Documentation:** https://cloud-native-fastapi.onrender.com/docs
- **GitHub Repository:** https://github.com/Vanitha-G4/cloud-native-fastapi
- **Docker Image:** `ghcr.io/Vanitha-G4/cloud-native-fastapi:latest`

## 1. Project Overview

This project demonstrates a basic software delivery workflow, from application development to cloud deployment.

The application is built with FastAPI and tested using Pytest. Docker is used to package the application into a container image. GitHub Actions automates testing and image building, publishes the image to GitHub Container Registry (GHCR), and triggers deployment on Render through a Deploy Hook.

The primary learning objective was to understand how application code moves through testing, containerization, image publishing, and deployment.

## 2. Architecture

```mermaid
flowchart TD
    A[Developer pushes code to GitHub] --> B[GitHub Actions]
    B --> C[Install dependencies]
    C --> D[Run Pytest]
    D --> E[Build Docker image]
    E --> F[Publish image to GHCR]
    F --> G[Trigger Render Deploy Hook]
    G --> H[Render deploys container]
    H --> I[Live FastAPI application]
    I --> J[API endpoint and Swagger docs]
```

Pull requests run the test and Docker build workflow without publishing the image or triggering deployment.

## 3. Technology Stack

| Technology | Purpose |
|---|---|
| Python 3.10 | Application programming language |
| FastAPI | REST API framework |
| Pytest | Automated testing |
| Docker | Application containerization |
| GitHub Actions | CI/CD automation |
| GitHub Container Registry | Docker image storage |
| Render | Cloud deployment |

## 4. Project Structure

```text
cloud-native-fastapi/
│
├── .github/
│   └── workflows/
│       └── ci.yml
│
├── tests/
│   └── test_main.py
│
├── .dockerignore
├── .gitignore
├── Dockerfile
├── main.py
├── requirements.txt
└── README.md
```

## 5. Application

The project contains a simple FastAPI application with a root endpoint.

**Endpoint:** `GET /`

**Successful response:**

```json
{
  "message": "Hello, DevOps!"
}
```

The application also exposes interactive API documentation through FastAPI's Swagger UI at `/docs`.

## 6. Automated Testing

Pytest and FastAPI's TestClient are used to verify the API.

The tests check:

- Whether the root endpoint returns HTTP 200.
- Whether the response contains the expected JSON message.

Run tests locally:

```bash
python -m pytest
```

The tests are also executed automatically through GitHub Actions.

## 7. Docker Containerization

The application is packaged using a Dockerfile based on `python:3.10-slim`.

Docker provides a consistent runtime environment and allows the application to run as a container.

**Build the image:**

```bash
docker build -t cloud-native-fastapi .
```

**Run the container:**

```bash
docker run -d -p 8000:8000 --name fastapi-container cloud-native-fastapi
```

**Test locally:**

```text
http://localhost:8000
```

The container is configured to use the `PORT` environment variable when provided by the hosting platform, with port 8000 as the default.

## 8. CI/CD Pipeline — GitHub Actions

The GitHub Actions workflow is configured to run on pushes and pull requests targeting the `main` branch.

### Workflow stages

1. Check out the repository.
2. Set up Python 3.10.
3. Install application dependencies and Pytest.
4. Execute automated tests.
5. Set up Docker Buildx.
6. Build the Docker image.
7. Publish the image to GHCR on pushes to `main`.
8. Trigger Render deployment through a GitHub Actions repository secret.

### Push vs. Pull Request

| Workflow action | Push to main | Pull request |
|---|---:|---:|
| Install dependencies | Yes | Yes |
| Run tests | Yes | Yes |
| Build Docker image | Yes | Yes |
| Publish image to GHCR | Yes | No |
| Trigger Render deployment | Yes | No |

The Render Deploy Hook URL is stored in GitHub repository secrets as `RENDER_DEPLOY_HOOK_URL`, rather than being exposed in the workflow file.

## 9. Docker Image Publishing — GHCR

The Docker image is published to GitHub Container Registry.

**Image repository:**

```text
ghcr.io/Vanitha-G4/cloud-native-fastapi
```

The workflow publishes two tags:

- `latest` — identifies the latest published image.
- `sha-<commit-id>` — identifies an image associated with a specific Git commit.

This makes the container image available independently of the local development environment.

## 10. Cloud Deployment — Render

The application is deployed on Render using the existing Docker image from GHCR.

The deployment workflow is:

1. GitHub Actions successfully completes the test and image publishing stages.
2. GitHub Actions calls the Render Deploy Hook.
3. Render starts a deployment.
4. The deployed service runs the FastAPI container.
5. The live API endpoint is tested.

The deployment was verified through Render's deployment events, service logs, and a successful HTTP response from the live application.

## 11. Security and Configuration

A few basic security practices are followed:

- `.gitignore` excludes virtual environments, cache files, and environment files.
- `.dockerignore` excludes unnecessary local files from the Docker build context.
- The Render Deploy Hook URL is stored as a GitHub Actions secret.
- GitHub's automatically provided `GITHUB_TOKEN` is used for GHCR authentication.
- Credentials and secret values are not committed to the repository.

## 12. Current Scope and Future Improvements

This is a foundational cloud-native deployment project, not a production-scale application.

Potential improvements include:

- Add more API endpoints and application functionality.
- Expand automated test coverage.
- Add application logging and monitoring.
- Introduce health checks and improved error handling.
- Add deployment version and image-digest traceability.
- Explore cloud deployment using AWS or Google Cloud.

## 13. Key Learnings

Through this project, I gained practical exposure to:

- Building and testing a REST API using FastAPI.
- Writing automated API tests with Pytest.
- Creating and running Docker containers.
- Understanding CI workflows using GitHub Actions.
- Publishing container images to GHCR.
- Configuring a deployment trigger using a Render Deploy Hook.
- Verifying a cloud deployment using logs, deployment events, and live API requests.

---

**Project status:** Application deployed and accessible through the public API endpoint.

**Note:** Render's free service may spin down after inactivity, so the first request after a period of inactivity can take longer to respond.

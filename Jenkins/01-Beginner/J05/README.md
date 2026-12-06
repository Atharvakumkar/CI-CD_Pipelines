# J05 — Docker Build CI

## 1. Pipeline Name
`J05-docker-build-ci` (Declarative Jenkins Pipeline from SCM)

## 2. Objective

Design, implement, verify, and troubleshoot a Pipeline-as-Code Continuous Integration workflow in Jenkins that:

- Builds a Docker image tagged with the Jenkins `BUILD_NUMBER`.
- Boots a sibling container using Docker-out-of-Docker.
- Verifies that the application runs as a non-root user.
- Performs a live HTTP `/health` smoke test.
- Captures container logs automatically when a build fails.
- Removes temporary containers and images using a Jenkins `post { cleanup }` block.

## 3. Problem Being Solved

Passing unit tests and compiling source code does not guarantee that a containerized application will boot or serve traffic correctly.

Building the Docker image and executing live smoke tests inside CI helps identify:

- Incorrect Dockerfile configurations.
- Container startup failures.
- Incorrect runtime user permissions.
- Unhealthy HTTP endpoints.
- Application crashes.

Automated cleanup also prevents orphaned containers and temporary images from consuming unnecessary host disk space.

## 4. Technologies Used

- **Jenkins LTS:** `jenkins/jenkins:lts` Docker container with persistent `jenkins_data` volume.
- **Docker-out-of-Docker:** Host Docker socket mounted through `/var/run/docker.sock`.
- **Docker Engine & Docker CLI:** Installed inside the Jenkins container with `--group-add` socket GID permissions.
- **Python 3.12:** `python:3.12-slim` base image for the HTTP microservice.
- **Docker:** Image building, container execution, inspection, logging, and cleanup.
- **curl:** HTTP smoke testing using `-sf`.
- **Git & GitHub:** Pipeline script management through SCM.
- **WSL2 (Ubuntu) & Docker Desktop:** Development and container environment on Windows 11.

## 5. Architecture

```text
Developer (WSL2)
       |
       | git push
       v
GitHub Repository
(app.py, Dockerfile, .dockerignore, Jenkinsfile)
       |
       v
Jenkins Controller (Docker)
       |
       | Mounted Docker Socket
       v
Host Docker Engine
       |
       v
Stage 1: Checkout
       |
       | Verify Docker CLI and workspace
       v
Stage 2: Build Image
       |
       | docker build
       | j05-docker-ci:${BUILD_NUMBER}
       v
Stage 3: Smoke Test
       |
       | Start sibling container
       | Verify non-root user (appuser)
       | Retrieve container bridge IP
       | curl -sf /health
       v
Post Block
       |
       +---- Success: Log verified image tag
       |
       +---- Failure: Capture container logs
       |
       +---- Cleanup: Remove container and image
```

### Architecture Explanation

- **Pipeline Script from SCM:** Jenkins retrieves the `Jenkinsfile` directly from the `main` branch of GitHub.
- **Docker-out-of-Docker:** Jenkins communicates with the host Docker daemon through the mounted `/var/run/docker.sock` instead of running a separate Docker daemon inside Jenkins.
- **Immutable Build Tagging:** `BUILD_NUMBER` generates unique image and container names, preventing naming collisions and making builds traceable.
- **Sibling Container Networking:** Containers launched through the host Docker socket are sibling containers. Therefore, `localhost` inside Jenkins does not refer to the application container. The pipeline retrieves the sibling container's bridge IP using `docker inspect`.
- **Hardened Container Runtime:** The application runs using a dedicated non-root user named `appuser`.
- **Strict HTTP Validation:** `curl -sf` ensures that HTTP 4xx and 5xx responses cause the smoke test to fail.
- **Guaranteed Cleanup:** The `post { cleanup }` block removes temporary containers and images after the pipeline finishes.

### Important Docker and Jenkins Decisions

- **Docker Socket Mounting:** Mounting `/var/run/docker.sock` allows Jenkins to control the host Docker daemon.
- **Socket Permissions:** `--group-add` provides the Jenkins container with the required Docker socket group permissions.
- **Bridge IP Networking:** Using `docker inspect` retrieves the sibling container's IP address for HTTP testing.
- **Shell Variable Persistence:** A single multi-line `sh ''' ... '''` block ensures shell variables remain available throughout the smoke test.
- **Unbuffered Logging:** `PYTHONUNBUFFERED=1` ensures Python logs are immediately available through `docker logs`.
- **Leak-Proof Cleanup:** Using `|| true` prevents cleanup commands from causing additional failures when temporary resources do not exist.

## 6. Prerequisites

- Running Jenkins LTS container (`jenkins`).
- Docker CLI installed inside the Jenkins container.
- Docker socket mounted at `/var/run/docker.sock`.
- Appropriate Docker socket group permissions configured using `--group-add`.
- `curl` installed inside the Jenkins container.
- Public GitHub repository named `J05-docker-build-ci`.
- Repository containing:

```text
J05-docker-build-ci/
├── app.py
├── Dockerfile
├── .dockerignore
├── .gitignore
├── Jenkinsfile
└── README.md
```

## 7. Implementation Explanation

### Key Dockerfile, app.py, and Jenkinsfile Concepts

- **Minimal Base Image:** Uses `python:3.12-slim` to reduce the container image size and attack surface.
- **Non-Root Execution:** Creates a dedicated `appuser` and switches to it using the Dockerfile `USER` instruction.
- **Runtime Verification:** Uses `docker exec "$CONTAINER_NAME" whoami` to verify that the application container runs as `appuser`.
- **HTTP Health Endpoint:** The Python application exposes `/health` on port `8000`.
- **Strict HTTP Failure Detection:** `curl -sf` suppresses unnecessary output and returns a non-zero exit code for HTTP 4xx/5xx responses.
- **Unbuffered Diagnostic Logging:** `PYTHONUNBUFFERED=1` ensures startup and request logs are immediately visible through `docker logs`.
- **Dynamic Image Tagging:** Uses `BUILD_NUMBER` to generate a unique Docker image tag for each Jenkins build.
- **Failure Diagnostics:** The `post { failure }` block captures application logs when the smoke test fails.
- **Automated Cleanup:** The `post { cleanup }` block removes temporary containers and Docker images.

## 8. Execution Instructions

1. Open Jenkins at `http://localhost:8080`.
2. Create a new **Pipeline** job named `J05-docker-build-ci`.
3. Navigate to **Pipeline → Definition**.
4. Select **Pipeline script from SCM**.
5. Set SCM to **Git**.
6. Enter the repository URL:

   `https://github.com/Atharvakumkar/J05-docker-build-ci.git`

7. Set the Branch Specifier to `*/main`.
8. Set Script Path to `Jenkinsfile`.
9. Click **Save**.
10. Click **Build Now**.
11. Open **Console Output** and verify:
    - Docker version is displayed.
    - Docker image builds successfully.
    - The sibling container starts successfully.
    - `whoami` returns `appuser`.
    - The container bridge IP is retrieved.
    - `/health` returns HTTP `200 OK`.
    - The expected JSON response is displayed.
    - Temporary container and image cleanup completes successfully.

## 9. Successful Execution Evidence

### Build #2 — Initial Successful Build

- Jenkins pipeline executed successfully.
- Docker image `j05-docker-ci:2` built successfully.
- Sibling container started successfully.
- Non-root user `appuser` was verified.
- `/health` returned:

```json
{
  "status": "ok",
  "service": "j05-docker-ci",
  "version": "1.0.0"
}
```

- Temporary container and image were removed.
- Final status: `Finished: SUCCESS`.

### Build #3 — Intentional Runtime Health Failure

- Introduced an intentional HTTP `503` response from `/health`.
- Verified that Jenkins detected the unhealthy endpoint.
- Failure diagnostics captured container logs.
- Automated cleanup removed the temporary container and image.
- Final status: `Finished: FAILURE`.

### Build #4 — Successful Recovery

- Reverted the intentional HTTP `503` failure.
- Executed the pipeline again.
- Docker image built successfully.
- Non-root user verification passed.
- HTTP health check returned `200 OK`.
- Temporary resources were removed.
- Final status: `Finished: SUCCESS`.

**Screenshots to Attach:**

- Jenkins Stage View.
- Successful Build Console Output.
- Failed Build Console Output.
- Docker image build output.
- Non-root user verification.
- HTTP `/health` response.
- Failure diagnostic logs.
- Final cleanup confirmation.

## 10. Failure Scenarios and Troubleshooting

### Scenario 1: Missing Docker CLI and Socket Inside the Jenkins Container

**Cause:**

The initial Jenkins container did not have the Docker CLI installed or `/var/run/docker.sock` mounted.

**Observed Behaviour:**

- Docker commands could not execute inside Jenkins.
- Jenkins could not communicate with the host Docker daemon.
- Docker image building and container execution were unavailable.

**Resolution:**

- Committed the existing container state using `docker commit jenkins jenkins-cicd:latest` to preserve Python, Node.js, and Maven toolchains.
- Recreated the Jenkins container with the persistent `jenkins_data:/var/jenkins_home` volume.
- Mounted `/var/run/docker.sock`.
- Configured `--group-add "$DOCKER_GID"`.
- Configured public DNS resolvers (`8.8.8.8` and `1.1.1.1`).
- Installed `docker-cli`.
- Verified `docker version` using the Jenkins user.

### Scenario 2: Git Checkout Failure on Default Branch (Build #1)

**Cause:**

Jenkins defaulted the Branch Specifier to `*/master`, while the GitHub repository used `main`.

The console displayed:

```text
fatal: couldn't find remote ref refs/heads/master
```

**Resolution:**

Updated the Branch Specifier in Jenkins job configuration from `*/master` to `*/main`.

Build #2 checked out the repository successfully and completed the pipeline.

### Scenario 3: Intentional Runtime Health Failure, Log Capture and Cleanup (Build #3)

**Cause:**

Modified `app.py` to return HTTP `503` from the `/health` endpoint.

Incorrect response:

```json
{
  "status": "unhealthy"
}
```

**Observed Behaviour:**

- Build Image completed successfully.
- Smoke Test verified that the container ran as `appuser`.
- `curl -sf` detected the HTTP `503` response and exited with status code `22`.
- Jenkins marked the Smoke Test stage as failed.
- The `post { failure }` block captured container logs.
- Console Output displayed the HTTP `503` request logs.
- The `post { success }` block was skipped.
- The `post { cleanup }` block removed `j05-test-3` and `j05-docker-ci:3`.
- No temporary containers or images were left behind.

**Resolution:**

Reverted the broken commit using:

```bash
git revert --no-edit HEAD
git push origin main
```

Build #4 completed successfully after the intentional HTTP failure was reverted.

## 11. Important Concepts Learned

1. Docker-out-of-Docker architecture and Docker socket mounting.
2. Difference between Docker-in-Docker and Docker-out-of-Docker.
3. Docker socket permissions using `--group-add`.
4. Docker image building and dynamic tagging using Jenkins `BUILD_NUMBER`.
5. Sibling container networking using Docker bridge IP addresses.
6. Difference between `localhost` inside separate Docker containers.
7. Shell variable persistence inside multi-line Jenkins `sh` blocks.
8. Non-root container execution and runtime user verification.
9. HTTP smoke testing using `curl -sf`.
10. Python logging behaviour using `PYTHONUNBUFFERED=1`.
11. Failure diagnostics using `docker logs`.
12. Automated container and image cleanup using Jenkins `post { cleanup }`.

## 12. Interview Questions and Answers

### Q1. Why does `curl http://localhost:8000/health` fail when Jenkins runs in Docker and spawns a container through `/var/run/docker.sock`?

Containers launched through the mounted host Docker socket are sibling containers on the host's Docker network, not child processes inside the Jenkins container.

Inside Jenkins, `localhost` resolves to the Jenkins container itself, not the application container.

Therefore, attempting to access the application through `localhost:8000` can result in `Connection refused`.

Retrieving the sibling container's bridge IP using `docker inspect` or attaching both containers to a shared user-defined Docker network solves this problem.

### Q2. Why is the `-f` flag in `curl -sf` essential for CI smoke tests?

By default, curl can return exit code `0` even when a server responds with HTTP `404`, `500`, or `503`, provided the HTTP request itself succeeds.

The `-f` flag (`--fail`) forces curl to return a non-zero exit code, specifically `22`, for HTTP 4xx and 5xx responses.

This ensures Jenkins immediately fails the Smoke Test stage when the application returns an unsuccessful HTTP response.

### Q3. Why set `PYTHONUNBUFFERED=1` in a Python Dockerfile used in CI/CD?

Python normally buffers standard output when it is not attached to an interactive terminal.

If a container crashes or fails a smoke test quickly, buffered logs might not be available when Jenkins executes `docker logs` inside `post { failure }`.

Setting `PYTHONUNBUFFERED=1` disables standard output buffering and makes application logs available immediately.

This improves failure diagnosis in automated CI/CD pipelines.

---

**Project:** J05 — Docker Build CI  
**Platform:** Jenkins  
**Category:** Continuous Integration / Docker / Pipeline as Code  
**Difficulty:** Beginner – Intermediate  
**Status:** Implemented, Tested and Documented
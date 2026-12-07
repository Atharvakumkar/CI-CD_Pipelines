# J06 – Docker Registry CI

## 1. Pipeline Name

`J06-docker-registry-ci` (Declarative Jenkins Pipeline from SCM)

## 2. Objective

Design, implement, verify, and troubleshoot a Pipeline-as-Code Continuous Integration workflow in Jenkins that builds a parameterized Docker image (`APP_VERSION=${BUILD_NUMBER}`), validates runtime health via a live sibling-container smoke test, authenticates securely to Docker Hub using Jenkins Credentials Manager, publishes both an immutable `${BUILD_NUMBER}` tag and a `latest` tag, and cleans up local images and registry sessions in `post { cleanup }`.

## 3. Problem Being Solved

Building a container image on a CI host leaves the artifact trapped locally and exposes teams to unverified releases if images are pushed without runtime checks.

Gating `docker push` behind a live `/health` smoke test stops broken images from reaching Docker Hub, while binding a Personal Access Token through Jenkins Credentials Manager and `--password-stdin` keeps secrets out of Git history and build logs.

## 4. Technologies Used

- **Jenkins LTS:** `jenkins` Docker container backed by `jenkins_data` persistent volume, Docker-out-of-Docker via `/var/run/docker.sock`, and `8.8.8.8` / `1.1.1.1` DNS.
- **Jenkins Credentials Manager:** `Username with password` credential `dockerhub-creds` bound via the `credentials()` helper.
- **Docker Hub Registry:** Remote container registry hosting `j06-docker-registry-ci` with `:${BUILD_NUMBER}` and `:latest` tags.
- **Docker Engine & Docker CLI:** Installed inside Jenkins with host socket GID permissions.
- **Python 3.12 (`python:3.12-slim`):** HTTP microservice exposing `/health` and reporting build-injected `APP_VERSION`.
- **curl:** HTTP status gating with `-sf` to fail builds on non-2xx responses.
- **Git & GitHub:** Pipeline script from SCM over HTTPS on `main`.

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
Jenkins Controller
(Docker container, mounted Docker socket, dockerhub-creds)
    |
    v
Stage 1: Checkout
    |-- Verify docker --version
    |-- Verify workspace files
    |
    v
Stage 2: Build Image
    |-- Inject APP_VERSION=${BUILD_NUMBER}
    |-- Build versioned and latest tags
    |
    v
Stage 3: Smoke Test
    |-- Start sibling container
    |-- Verify non-root appuser
    |-- Inspect bridge IP
    |-- Test /health using curl -sf
    |
    v
Stage 4: Push to Registry
    |-- Authenticate using --password-stdin
    |-- Push versioned tag
    |-- Push latest tag
    |-- Docker logout
    |
    v
Post Block
    |-- success: Log published image tags
    |-- failure: Capture sibling container logs
    |-- cleanup: Logout and remove container and local images
```

### Important Design Concepts

**Credential Masking (`credentials('dockerhub-creds')`):**

Binding `DOCKER_CREDS` in the `environment` block exposes `DOCKER_CREDS_USR` and `DOCKER_CREDS_PSW`. Jenkins masks recognized occurrences of the secret value in Console Output.

**Safe Stdin Authentication:**

Piping `DOCKER_CREDS_PSW` into `docker login --password-stdin` inside single-quoted shell blocks avoids exposing the token in process arguments and reduces Groovy string interpolation risks.

**Dual Tagging Strategy:**

Each build receives two tags:

- `:${BUILD_NUMBER}` — identifies a specific build.
- `:latest` — points to the most recently published image.

Both tags reference the same image layers.

**Registry Push Gating:**

Placing `Smoke Test` before `Push to Registry` prevents broken images from reaching Docker Hub or overwriting the `latest` tag.

## 6. Prerequisites

- Running Jenkins LTS container named `jenkins`.
- Docker CLI installed inside Jenkins.
- Docker socket mounted at `/var/run/docker.sock` with appropriate `--group-add` permissions.
- `curl` available inside the Jenkins container.
- Docker Hub account with a Read & Write Personal Access Token.
- Jenkins Global Credentials entry with ID `dockerhub-creds`.
- Public GitHub repository `J06-docker-registry-ci` containing:
  - `app.py`
  - `Dockerfile`
  - `.dockerignore`
  - `.gitignore`
  - `Jenkinsfile`
- Repository configured with the `main` branch.

## 7. Implementation Explanation

### Build-Time Version Injection

The Dockerfile declares:

```dockerfile
ARG APP_VERSION=1.0.0
ENV APP_VERSION=${APP_VERSION}
```

Jenkins passes the current build number through `--build-arg APP_VERSION=${BUILD_NUMBER}`. The application exposes this value through `/health`, making the running container traceable to its Jenkins build.

### Non-Root Container Execution

The Dockerfile creates a dedicated `appuser` and switches to that user.

During the Smoke Test stage, Jenkins verifies the runtime identity using:

```bash
docker exec "$CONTAINER_NAME" whoami
```

The expected output is:

```text
appuser
```

### Secure Docker Hub Authentication

The pipeline uses Jenkins Credentials Manager to retrieve the Docker Hub username and Personal Access Token.

Authentication is performed using:

```bash
echo "$DOCKER_CREDS_PSW" | docker login \
    -u "$DOCKER_CREDS_USR" \
    --password-stdin
```

This avoids passing the token directly as a command-line argument.

### Idempotent Session and Artifact Cleanup

The `post { cleanup }` block executes after the other post conditions.

It performs:

- Docker registry logout.
- Removal of the temporary smoke-test container.
- Removal of both local image tags.
- Use of `|| true` to prevent cleanup failures from unnecessarily changing the pipeline result.

## 8. Execution Instructions

1. Store the Docker Hub username and Read & Write Personal Access Token in Jenkins under **Manage Jenkins → Credentials → System → Global credentials**.
2. Set the credential ID to `dockerhub-creds`.
3. Create a new Jenkins **Pipeline** job named `J06-docker-registry-ci`.
4. Under **Pipeline → Definition**, select **Pipeline script from SCM**.
5. Select **Git** as the SCM.
6. Enter the repository URL:

   `https://github.com/Atharvakumkar/J06-docker-registry-ci.git`

7. Set the Branch Specifier to `*/main`.
8. Set the Script Path to `Jenkinsfile`.
9. Click **Save**, followed by **Build Now**.
10. Verify the Jenkins Console Output and Stage View.
11. Confirm that both the build-number tag and `latest` tag appear on Docker Hub.
12. Verify that no temporary containers or local image tags remain after cleanup.

## 9. Successful Execution Evidence

### Build #1 — Initial Successful Build

- Result: `Finished: SUCCESS`
- Built image with `APP_VERSION=1`.
- Verified the container was running as `appuser`.
- Successfully received the `/health` JSON response with `version: "1"`.
- Authenticated to Docker Hub using masked Jenkins credentials.
- Successfully pushed `:1` and `:latest`.
- Removed temporary containers and local image tags.

### Build #3 — Successful Build After Revert

- Result: `Finished: SUCCESS`
- Reverted the intentional HTTP 503 failure.
- Built image with `APP_VERSION=3`.
- Successfully completed the smoke test.
- Published `:3` and `:latest` to Docker Hub.

### Screenshots to Attach

- Jenkins Stage View.
- Jenkins Console Output showing successful authentication and image pushes.
- Docker Hub repository showing the published tags.

## 10. Failure Scenarios and Troubleshooting

### Scenario 1: Unspecified Image Argument in `docker run`

**Cause:**

The initial Smoke Test implementation invoked:

```bash
docker run -d --name "$CONTAINER_NAME"
```

without specifying the Docker image to run.

**Fix:**

Added the tagged image name to the `docker run` command.

The `CONTAINER_IP` extraction was also moved into a single multi-line `sh ''' ... '''` block so the shell variable remained available across the commands in that block.

### Scenario 2: Intentional Runtime Health Failure and Registry Push Gating (Build #2)

**Cause:**

Modified `app.py` to return HTTP `503` from `/health`:

```json
{"status": "unhealthy"}
```

**Observed Behaviour:**

- `Build Image` succeeded with `APP_VERSION=2`.
- `Smoke Test` failed because `curl -sf` received HTTP 503.
- curl returned exit code `22`.
- `Push to Registry` was skipped.
- Docker Hub remained unchanged: tag `2` was not published, and `latest` continued pointing to Build #1.
- `post { failure }` captured container logs showing `(version=2)` and the HTTP 503 response.
- `post { cleanup }` logged out and removed the local `:2` and `:latest` tags.

**Resolution:**

Reverted the broken commit using:

```bash
git revert --no-edit HEAD
```

Pushed the revert to `main` and verified that Build #3 completed successfully.

## 11. Important Concepts Learned

- Binding Jenkins credentials securely using `credentials('dockerhub-creds')`.
- Accessing username and password values through `_USR` and `_PSW` environment variables.
- Authenticating to Docker Hub using `docker login --password-stdin`.
- Ending registry sessions using `docker logout`.
- Passing build metadata into Docker images using Docker `ARG` and `ENV`.
- Using Jenkins `BUILD_NUMBER` for image versioning and traceability.
- Publishing immutable build-number tags alongside a mutable `latest` tag.
- Gating registry pushes behind live container smoke tests.
- Preventing failed builds from publishing broken images.
- Using `post { cleanup }` for reliable removal of temporary containers and local images.

## 12. Interview Questions and Answers

**Q1: Why use `echo "$DOCKER_CREDS_PSW" | docker login -u "$DOCKER_CREDS_USR" --password-stdin` instead of `docker login -p "$DOCKER_CREDS_PSW"`?**

Passing a secret through `-p` exposes the plaintext credential in the host's process arguments and triggers a Docker CLI security warning. Reading the token from standard input keeps it out of command-line arguments. Single-quoted Jenkins `sh` blocks also prevent Groovy from interpolating the secret before the shell executes.

**Q2: How does Jenkins bind `credentials('dockerhub-creds')` for a Username with Password credential?**

When assigned to `DOCKER_CREDS = credentials('dockerhub-creds')` in the `environment` block, Jenkins injects two environment variables:

- `DOCKER_CREDS_USR` — Docker Hub username.
- `DOCKER_CREDS_PSW` — Password or Personal Access Token.

Jenkins automatically masks recognized occurrences of the secret value in Console Output.

**Q3: Why run Smoke Test before Push to Registry rather than pushing first and testing afterward?**

Testing before pushing prevents broken or unbootable images from reaching the shared registry or overwriting `latest`. This protects downstream environments, such as staging systems and Kubernetes clusters, from pulling an image that has not passed runtime validation.

---

**Project:** J06-docker-registry-ci  
**Platform:** Jenkins LTS + Docker + GitHub  
**Category:** CI/CD – Docker Registry Integration  
**Difficulty:** Intermediate  
**Status:** Implemented, Tested and Documented
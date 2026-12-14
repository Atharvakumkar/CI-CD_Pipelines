J07 – Multi-Stage Docker CI

1. Project Overview

Project Name: "J07-multistage-docker-ci"
Category: CI/CD – Multi-Stage Docker Builds
Platform: Jenkins LTS + Docker + GitHub
Difficulty: Intermediate
Status: Implemented, Tested and Documented

2. Objective

Design, implement, and verify a Pipeline-as-Code Continuous Integration workflow using Jenkins and Docker Multi-Stage Builds.

The pipeline compiles Python dependencies inside an isolated "builder" stage and transfers only the required runtime artifacts into a hardened "runtime" image.

It enforces automated image-hardening checks, including:

- Maximum runtime image size of 180 MB.
- Compiler exclusion ("gcc" must not be available).
- Non-root container execution using "appuser".
- Runtime health verification through a live sibling-container smoke test.
- Automated cleanup of temporary containers, images, and dangling builder layers.

3. Problem Statement

Single-stage Docker builds often leave compilers, system headers, build tools, and package caches inside production images.

This introduces several problems:

- Increased Docker image size.
- Slower image transfers and deployments.
- Larger container attack surface.
- Additional operating-system packages and potential vulnerabilities.
- Unnecessary resource consumption during container scaling.

This project addresses these problems by implementing a multi-stage Docker build and integrating automated image-size and security checks into Jenkins CI.

4. Technologies Used

Technology| Purpose
Jenkins LTS| CI/CD pipeline orchestration
Docker| Containerization and multi-stage builds
Python 3.12| Application runtime
Flask 3.1.0| REST API development
Gunicorn 23.0.0| Production WSGI server
Git & GitHub| Source control and pipeline integration
Docker Socket| Docker-out-of-Docker
curl| Runtime health verification
Linux / WSL2| Development and execution environment

5. Project Architecture

Developer (WSL2)
       |
       | git push
       v
GitHub Repository
       |
       | Pipeline from SCM
       v
Jenkins Controller
(Docker + Mounted Docker Socket)
       |
       v
+---------------------------+
| Stage 1: Checkout         |
| - Git checkout            |
| - Docker version          |
| - Workspace verification |
+---------------------------+
       |
       v
+---------------------------+
| Stage 2: Multi-Stage Build|
| - Builder stage           |
| - Install build tools     |
| - Compile dependencies    |
| - Create /opt/venv        |
| - Build runtime image     |
+---------------------------+
       |
       v
+---------------------------+
| Stage 3: Hardening Gate   |
| - Image size <= 180 MB    |
| - Verify gcc is absent    |
+---------------------------+
       |
       v
+---------------------------+
| Stage 4: Smoke Test       |
| - Start sibling container |
| - Verify appuser          |
| - Inspect container IP    |
| - Test /health endpoint   |
+---------------------------+
       |
       v
+---------------------------+
| Post Actions              |
| - Success reporting       |
| - Failure log collection  |
| - Container cleanup       |
| - Image cleanup           |
| - Builder layer pruning   |
+---------------------------+

6. Repository Structure

J07-multistage-docker-ci/
│
├── app.py
├── requirements.txt
├── Dockerfile
├── .dockerignore
├── .gitignore
└── Jenkinsfile

File Responsibilities

File| Responsibility
"app.py"| Flask application and health endpoint
"requirements.txt"| Python production dependencies
"Dockerfile"| Builder and runtime stage definitions
".dockerignore"| Excludes unnecessary build-context files
".gitignore"| Excludes unwanted Git files
"Jenkinsfile"| Declarative Jenkins CI pipeline

7. Docker Multi-Stage Build Implementation

Builder Stage

The builder stage uses "python:3.12-slim" and installs "build-essential" to provide the compiler toolchain required for building Python dependencies.

Dependencies are installed into an isolated virtual environment:

RUN python -m venv /opt/venv

RUN /opt/venv/bin/pip install --no-cache-dir \
    -r requirements.txt

The virtual environment is created separately so it can be transferred into the runtime stage.

Runtime Stage

The runtime stage starts from a fresh "python:3.12-slim" image.

Only the required application artifacts are transferred:

COPY --from=builder /opt/venv /opt/venv

The runtime image:

- Excludes the compiler toolchain.
- Creates a dedicated non-root "appuser".
- Uses "/opt/venv/bin" in the system PATH.
- Copies application source using "COPY --chown".
- Runs the application using Gunicorn.

Layer-Efficient Ownership

COPY --chown=appuser:appuser app.py .

This assigns ownership during the copy operation without requiring a separate recursive ownership-change instruction.

Production Application Entrypoint

gunicorn --bind 0.0.0.0:8000 --workers 2 app:app

Gunicorn serves the Flask application using a production-oriented WSGI server.

Build-Time Version Injection

Jenkins passes the build number into Docker:

--build-arg APP_VERSION=${BUILD_NUMBER}

The Dockerfile transfers this value into the runtime environment, allowing the "/health" endpoint to report the corresponding Jenkins build version.

8. Jenkins Pipeline Implementation

Pipeline Type: Declarative Pipeline from SCM
Pipeline File: "Jenkinsfile"

Stage 1 – Checkout

- Checks out the source code from GitHub.
- Verifies Docker CLI availability.
- Displays the Docker version.
- Validates the repository workspace files.

Stage 2 – Build Multi-Stage Image

- Builds the runtime target using "--target runtime".
- Executes the builder stage to compile Python dependencies.
- Transfers the isolated virtual environment.
- Injects "BUILD_NUMBER" as "APP_VERSION".
- Tags the image using the Jenkins build number.

Example image tag:

j07-multistage-ci:1

Stage 3 – Image Size & Hardening Gate

The pipeline inspects the uncompressed Docker image size:

docker image inspect -f '{{.Size}}' "$IMAGE_TAG"

The size is converted into MB and compared against the configured limit:

MAX_IMAGE_SIZE_MB = 180

The pipeline fails if the image exceeds the 180 MB budget.

It also verifies compiler exclusion:

docker run --rm "$IMAGE_TAG" sh -c '! command -v gcc'

This ensures that the runtime image does not contain the GCC compiler.

Stage 4 – Smoke Test

The pipeline launches a temporary sibling container using the newly built runtime image.

Verification includes:

1. Starting the application container.
2. Checking that the container runs as "appuser".
3. Retrieving the container's bridge-network IP address.
4. Testing the "/health" endpoint using "curl -sf".
5. Confirming successful HTTP health verification.

The smoke test validates the actual running application rather than relying only on successful image construction.

9. Jenkins Post-Build Actions

The pipeline uses Declarative Pipeline post conditions.

Success

- Reports the successfully verified image tag.
- Confirms that the pipeline completed successfully.

Failure

- Collects temporary container logs using:

docker logs "$CONTAINER_NAME" || true

- Displays a failure message for troubleshooting.

Cleanup

The cleanup block removes temporary resources:

docker rm -f "$CONTAINER_NAME" || true
docker rmi "$IMAGE_TAG" || true
docker image prune -f || true

This prevents temporary containers, local runtime images, and dangling intermediate builder layers from accumulating on the Docker host.

10. Jenkins Configuration

Jenkins Environment

Configuration| Value
Jenkins Container| "jenkins"
Persistent Volume| "jenkins_data"
Jenkins HTTP Port| "8080"
Agent Communication Port| "50000"
Docker Socket| "/var/run/docker.sock"
DNS| "8.8.8.8", "1.1.1.1"

The Jenkins container uses Docker-out-of-Docker through the mounted host Docker socket.

The Docker socket group permissions are configured using "--group-add" to allow Jenkins to communicate with the Docker daemon.

Pipeline Job Configuration

Setting| Value
Job Name| "J07-multistage-docker-ci"
Definition| Pipeline script from SCM
SCM| Git
Repository| "https://github.com/Atharvakumkar/J07-multistage-docker-ci.git"
Branch| "*/main"
Script Path| "Jenkinsfile"

Execution Steps

1. Open Jenkins at "http://localhost:8080".
2. Create a new Pipeline job.
3. Configure Pipeline script from SCM.
4. Select Git as the SCM provider.
5. Enter the GitHub repository URL.
6. Set the branch specifier to "*/main".
7. Set the script path to "Jenkinsfile".
8. Save the configuration.
9. Click Build Now.
10. Inspect the Stage View and Console Output.

11. Successful Execution Evidence

Build #1 – Initial Successful Build

Result: "Finished: SUCCESS"

- Built "j07-multistage-ci:1".
- Injected "APP_VERSION=1".
- Runtime image size was approximately 150 MB.
- Passed the 180 MB image-size gate.
- Verified that "gcc" was absent.
- Verified non-root execution as "appuser".
- Successfully received the "/health" JSON response.
- Removed the temporary container and runtime image.
- Pruned dangling builder layers.

Build #2 – Intentional Failure

Result: Failed at the Image Size & Hardening Gate.

An intentional dependency-bloat test was performed by adding:

pandas==2.2.3

Observed behaviour:

- Docker successfully built the runtime image.
- Image size increased to approximately 300 MB.
- The 180 MB size gate failed with exit code "1".
- Smoke Test was skipped.
- Failure handling collected the temporary container logs.
- Cleanup removed the failed runtime image and dangling builder layers.

This confirmed that the pipeline correctly prevents oversized images from passing CI.

Build #3 – Successful Build After Revert

Result: "Finished: SUCCESS"

The intentional dependency-bloat change was reverted using:

git revert --no-edit HEAD

After pushing the revert to "main":

- The runtime image was rebuilt with "APP_VERSION=3".
- The image-size gate passed.
- The compiler-exclusion check passed.
- Non-root execution was verified.
- The runtime health smoke test passed.
- Cleanup completed successfully.

12. Screenshots to Attach

Add the following Jenkins screenshots to the repository documentation:

Screenshot| Evidence
Jenkins Stage View| Successful execution of all pipeline stages
Image Size Verification| Image size and 180 MB budget check
Compiler Exclusion| Successful GCC absence verification
Health Endpoint| Successful "/health" JSON response
Build #2| Intentional image-size gate failure
Build #3| Successful build after reverting dependency bloat

13. Failure Scenarios & Troubleshooting

Scenario 1 – Leftover Registry Variables

Cause:

The initial Jenkinsfile referenced "${DOCKER_CREDS_USR}/${IMAGE_REPO}" from the previous J06 Docker Hub pipeline.

These variables were not required in J07.

Fix:

Replaced the outdated registry references with:

${IMAGE_TAG}

Also introduced:

docker image prune -f || true

inside "post { cleanup }" to remove dangling intermediate builder layers.

Scenario 2 – Image Size Budget Failure

Cause:

The "pandas==2.2.3" dependency was intentionally added to simulate dependency bloat.

Observed Behaviour:

- Runtime image size increased to approximately 300 MB.
- The image-size gate detected that it exceeded the configured limit.
- Jenkins marked the stage as failed.
- The Smoke Test was skipped.
- Failure and cleanup post conditions executed.

Resolution:

Reverted the dependency change:

git revert --no-edit HEAD

Pushed the revert to GitHub and verified successful execution in Build #3.

14. Important Concepts Learned

- Implementing Docker multi-stage builds using separate builder and runtime stages.
- Isolating Python dependencies inside "/opt/venv".
- Transferring compiled dependencies between Docker stages.
- Excluding compilers and build tools from production images.
- Enforcing image-size budgets through Jenkins pipeline gates.
- Inspecting Docker image metadata using "docker image inspect".
- Validating compiler absence using "command -v".
- Running production Flask applications through Gunicorn.
- Implementing non-root container execution.
- Using "COPY --chown" for efficient file ownership.
- Testing running containers through sibling-container networking.
- Performing HTTP health checks using "curl -sf".
- Cleaning up Docker resources through Jenkins post conditions.
- Testing CI failure handling through intentional dependency bloat.

15. Interview Questions & Answers

Q1. How do multi-stage Docker builds reduce deployment latency and security risk?

Multi-stage builds separate build-time dependencies, such as GCC, system headers, and package build tools, from the final runtime image.

Only the required application files and compiled dependencies are copied into the runtime stage.

This reduces image size, improves image transfer and deployment times, and decreases the container attack surface by excluding unnecessary tools.

Q2. Why should builder and runtime stages use compatible Python versions?

A Python virtual environment depends on its Python interpreter version, shared libraries, and operating-system environment.

If the builder and runtime environments are incompatible, the transferred virtual environment may fail because of missing libraries, interpreter references, or incompatible native extensions.

Using the same Python base version and compatible system libraries helps ensure runtime compatibility.

Q3. Why use COPY --chown instead of a separate RUN chown command?

"COPY --chown" assigns file ownership during the copy operation.

A separate "RUN chown -R" instruction creates an additional image layer and can increase image size.

Using "COPY --chown" simplifies the Dockerfile and avoids that additional ownership-change operation.

Q4. Why is Gunicorn preferred over Flask's development server?

Flask's development server is intended for local development and debugging.

Gunicorn is a production-oriented WSGI server that can manage multiple worker processes and serve application requests more reliably in production environments.

Q5. Why inspect Docker image size using docker image inspect?

The command provides the image's uncompressed size in bytes.

Jenkins converts this value into MB and compares it against the configured image-size budget.

This creates an automated CI quality gate that prevents oversized runtime images from passing the pipeline.

Q6. Why verify that GCC is absent from the runtime image?

GCC is a build-time compiler and is generally unnecessary for running the application.

Removing it reduces unnecessary software inside the production container and limits tools that could potentially be abused if the container is compromised.

Q7. Why use a sibling-container smoke test?

A sibling-container smoke test validates the application from outside the application container.

It verifies that the container starts correctly, the service is reachable through Docker networking, and the health endpoint responds successfully.

This provides stronger runtime verification than checking whether the Docker image builds successfully.

Q8. Why use docker image prune -f in the cleanup block?

Multi-stage builds can leave dangling intermediate images and build-related layers.

Running "docker image prune -f" removes eligible dangling images without requiring manual cleanup, helping prevent unnecessary Docker storage consumption.

16. Final Outcome

Successfully implemented and tested a Jenkins Declarative CI pipeline that builds hardened Python Docker images using multi-stage builds.

The project demonstrates:

- Automated Docker image construction.
- Build-time and runtime dependency separation.
- Image-size enforcement.
- Compiler-exclusion verification.
- Non-root container security.
- Live application health testing.
- Failure detection and troubleshooting.
- Automated Docker resource cleanup.

The intentional dependency-bloat experiment successfully demonstrated that the pipeline rejects oversized runtime images, while the subsequent revert confirmed that valid images pass all configured CI checks.

---

GitHub Repository: "Atharvakumkar/J07-multistage-docker-ci" (https://github.com/Atharvakumkar/J07-multistage-docker-ci)

Project: J07 – Multi-Stage Docker CI
Platform: Jenkins LTS + Docker + GitHub
Category: CI/CD – Multi-Stage Docker Builds
Status: Implemented, Tested and Documented

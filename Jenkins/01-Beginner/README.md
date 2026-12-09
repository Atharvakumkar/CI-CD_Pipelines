J07 – Multi-Stage Docker CI

1. Pipeline Name

"J07-multistage-docker-ci" (Declarative Jenkins Pipeline from SCM)

2. Objective

Design, implement, verify, and troubleshoot a Pipeline-as-Code Continuous Integration workflow in Jenkins that compiles Python dependencies inside an isolated multi-stage "builder" image, copies only the compiled virtual environment and runtime source into a hardened "runtime" image, enforces an automated image-size budget ("<= 180 MB") and compiler-exclusion gate ("! command -v gcc"), validates runtime health via a live sibling-container smoke test, and cleans up temporary images and dangling builder layers in "post { cleanup }".

3. Problem Being Solved

Single-stage Dockerfiles leave compilers ("gcc"), system headers, and package build caches inside production images. This increases image size, slows container pull times during scaling events, and expands exposure to operating-system package vulnerabilities.

Enforcing a multi-stage build paired with an automated size budget and compiler-absence check in CI catches accidental dependency bloat and toolchain leakage before images are promoted or pushed to a registry.

4. Technologies Used

- Jenkins LTS: "jenkins" Docker container backed by "jenkins_data" persistent volume, Docker-out-of-Docker via "/var/run/docker.sock", and "8.8.8.8" / "1.1.1.1" DNS.
- Docker Multi-Stage Builds ("python:3.12-slim"): "builder" stage with "build-essential" and isolated "/opt/venv"; "runtime" stage running as non-root "appuser".
- Python 3.12, Flask ("3.1.0"), and Gunicorn ("23.0.0"): Production WSGI microservice exposing "/health" and build-injected "APP_VERSION".
- curl: HTTP status gating with "-sf" against the sibling container bridge IP.
- Git & GitHub: Pipeline script from SCM over HTTPS on "main".

5. Architecture

Developer (WSL2)
    |
    | git push
    v
GitHub Repository
(app.py, requirements.txt, Dockerfile, .dockerignore, Jenkinsfile)
    |
    v
Jenkins Controller
(Docker container with mounted Docker socket)
    |
    v
Stage 1: Checkout
    |-- Verify Docker version
    |-- Verify workspace files
    |
    v
Stage 2: Build Multi-Stage Image
    |-- Execute builder stage
    |-- Compile Python dependencies into /opt/venv
    |-- Copy runtime artifacts
    |-- Tag runtime image with BUILD_NUMBER
    |
    v
Stage 3: Image Size & Hardening Gate
    |-- Inspect image size
    |-- Enforce <= 180 MB budget
    |-- Verify gcc is absent
    |
    v
Stage 4: Smoke Test
    |-- Start sibling container
    |-- Verify non-root appuser
    |-- Inspect bridge IP
    |-- Test /health using curl -sf
    |
    v
Post Block
    |-- success: Log verified image tag
    |-- failure: Capture sibling container logs
    |-- cleanup: Remove container, image and dangling builder layers

Important Design Concepts

Build vs. Runtime Separation:

The "builder" stage installs "build-essential" and compiles dependencies into "/opt/venv". The "runtime" stage copies only "/opt/venv" and "app.py" onto a fresh "python:3.12-slim" base.

This keeps build tools out of the final runtime image and reduces its size significantly.

Automated Image Size Gate:

"docker image inspect -f '{{.Size}}'" checks the uncompressed image size in bytes. Jenkins converts the size into MB and fails the build if it exceeds "MAX_IMAGE_SIZE_MB" ("180 MB").

Compiler Exclusion Check:

An ephemeral "docker run --rm" check confirms that "gcc" is absent from the runtime filesystem before launching the service.

Dangling Builder Layer Cleanup:

The "post { cleanup }" block runs "docker image prune -f || true" alongside "docker rm -f" and "docker rmi", preventing untagged intermediate builder layers from accumulating on the Docker host.

6. Prerequisites

- Running Jenkins LTS container named "jenkins".
- Docker CLI installed inside Jenkins.
- "/var/run/docker.sock" mounted with appropriate host socket GID permissions using "--group-add".
- "curl" available inside Jenkins.
- Public GitHub repository "J07-multistage-docker-ci" containing:
  - "app.py"
  - "requirements.txt"
  - "Dockerfile"
  - ".dockerignore"
  - ".gitignore"
  - "Jenkinsfile"
- Repository configured with the "main" branch.

7. Implementation Explanation

Multi-Stage Virtual Environment Transfer

Dependencies are installed into "/opt/venv" inside the "builder" stage.

The runtime stage receives the compiled virtual environment through:

COPY --from=builder /opt/venv /opt/venv

The runtime image prepends "/opt/venv/bin" to "PATH", allowing the application to use the installed packages without requiring the compiler toolchain.

Layer-Efficient File Ownership

The application source is copied using:

COPY --chown=appuser:appuser app.py .

This assigns ownership during the copy operation instead of requiring a separate recursive "chown" instruction.

Production WSGI Entrypoint

The application runs through Gunicorn rather than Flask's development server:

gunicorn --bind 0.0.0.0:8000 --workers 2 app:app

This provides a production-oriented WSGI server for the Flask application.

Build-Time Version Injection

Jenkins passes the current build number using:

--build-arg APP_VERSION=${BUILD_NUMBER}

The Dockerfile transfers this value into the runtime environment, allowing "/health" to report the exact Jenkins build version.

Image Hardening Verification

Before running the smoke test, Jenkins verifies:

- Image size does not exceed 180 MB.
- "gcc" is unavailable inside the runtime image.
- The final container runs as the non-root "appuser".

8. Execution Instructions

1. Open Jenkins at "http://localhost:8080".

2. Create a new Pipeline job named "J07-multistage-docker-ci".

3. Under Pipeline → Definition, select Pipeline script from SCM.

4. Select Git as the SCM.

5. Enter the repository URL:
   
   "https://github.com/Atharvakumkar/J07-multistage-docker-ci.git"

6. Set the Branch Specifier to "*/main".

7. Set the Script Path to "Jenkinsfile".

8. Click Save, followed by Build Now.

9. Inspect Console Output and confirm:
   
   - The runtime image is within the 180 MB limit.
   - "gcc" is absent.
   - The container runs as "appuser".
   - The "/health" endpoint returns a successful response.
   - Temporary containers and images are removed.

9. Successful Execution Evidence

Build #1 — Initial Successful Build

- Result: "Finished: SUCCESS"
- Built "j07-multistage-ci:1" with "APP_VERSION=1".
- Runtime image size was approximately 150 MB, below the 180 MB limit.
- Verified that "gcc" was absent.
- Verified non-root execution as "appuser".
- Successfully received the "/health" JSON response.
- Removed the temporary container, local image, and dangling builder layers.

Build #3 — Successful Build After Revert

- Result: "Finished: SUCCESS"
- Reverted the intentional "pandas==2.2.3" dependency bloat.
- Built the image with "APP_VERSION=3".
- Passed the image-size gate.
- Passed compiler-exclusion verification.
- Passed the runtime health smoke test.

Screenshots to Attach

- Jenkins Stage View.
- Jenkins Console Output showing image-size verification.
- Console Output showing the "gcc" exclusion check.
- Successful "/health" response.

10. Failure Scenarios and Troubleshooting

Scenario 1: Leftover Registry Variables in Initial Jenkinsfile Draft

Cause:

The initial Smoke Test and "post" blocks referenced "${DOCKER_CREDS_USR}/${IMAGE_REPO}" from J06 instead of the current "${IMAGE_TAG}" variable.

Fix:

Replaced all image references with "${IMAGE_TAG}".

Also added:

docker image prune -f || true

inside "post { cleanup }" to remove untagged intermediate builder layers.

Scenario 2: Intentional Dependency Bloat and Image Size Budget Gate (Build #2)

Cause:

Appended "pandas==2.2.3" to "requirements.txt" to simulate accidental dependency bloat.

Observed Behaviour:

- "Build Multistage Image" succeeded and produced "j07-multistage-ci:2".
- "Image Size & Hardening Gate" measured approximately 300 MB against the 180 MB ceiling.
- The size gate failed with exit code "1".
- "Smoke Test" was skipped.
- "post { failure }" handled "docker logs j07-test-2 || true" without secondary errors.
- "post { cleanup }" removed "j07-multistage-ci:2" and pruned dangling builder layers.

Resolution:

Reverted the commit using:

git revert --no-edit HEAD

Pushed the revert to "main" and verified that Build #3 completed successfully.

11. Important Concepts Learned

- Structuring multi-stage Dockerfiles using separate "builder" and "runtime" stages.
- Removing compilers, headers, and build tools from production images.
- Transferring compiled Python dependencies through "/opt/venv".
- Enforcing automated image-size budgets using "docker image inspect -f '{{.Size}}'".
- Validating security requirements through compiler-absence and non-root execution checks.
- Using "COPY --chown" for layer-efficient file ownership.
- Running Flask applications through Gunicorn.
- Pruning untagged intermediate Docker layers using "docker image prune -f".
- Integrating image hardening checks into Jenkins CI pipelines.

12. Interview Questions and Answers

Q1: How do multi-stage Docker builds reduce both deployment latency and security risk?

Multi-stage builds separate build-time dependencies, such as "gcc", headers, and package caches, into an intermediate "builder" stage. Only the required runtime artifacts are copied into a minimal "runtime" image.

Smaller images transfer faster across registries and cluster nodes during scaling. Removing compilers and build tools also reduces the container's attack surface and prevents attackers from using those tools inside a compromised container.

Q2: Why must the builder and runtime stages use the same base Python version when copying "/opt/venv"?

A Python virtual environment depends on the interpreter version and shared library paths available when it was created.

Copying "/opt/venv" into a runtime image with a different Python version or incompatible system libraries can break interpreter references and native C extensions.

Using the same Python base version and compatible operating-system environment helps maintain runtime compatibility.

Q3: Why is "COPY --chown=appuser:appuser app.py ." preferred over "COPY app.py ." followed by "RUN chown -R appuser:appuser /app"?

"COPY --chown" sets file ownership directly during the copy operation.

Using a separate "RUN chown -R" creates another filesystem layer and can unnecessarily increase image size because the ownership changes are recorded separately. "COPY --chown" avoids that additional operation.

---

Project: J07-multistage-docker-ci
Platform: Jenkins LTS + Docker + GitHub
Category: CI/CD – Multi-Stage Docker Builds
Difficulty: Intermediate
Status: Implemented, Tested and Documented
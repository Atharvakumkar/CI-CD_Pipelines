# J04 — Java Application CI (Maven)

## 1. Pipeline Name
`J04-java-maven-ci` (Declarative Jenkins Pipeline from SCM)

## 2. Objective

Design, implement, verify, and troubleshoot a Pipeline-as-Code Continuous Integration workflow in Jenkins for a compiled Java 21 application managed by Apache Maven. The pipeline:

- Clones a Java application from GitHub.
- Verifies Java, javac, and Maven versions.
- Compiles Java source code into bytecode.
- Executes JUnit 5 automated unit tests.
- Publishes structured JUnit XML test reports into the Jenkins UI.
- Packages the application into a `.jar` artifact.
- Archives and fingerprints successful build artifacts.
- Guarantees workspace cleanup using a Jenkins `post { cleanup }` block.

## 3. Problem Being Solved

Compiled JVM applications require consistent JDK versions, repeatable dependency resolution, and strict separation between test validation and binary packaging.

Parsing Surefire XML reports directly in Jenkins eliminates the need to inspect raw console logs to diagnose test failures.

Gating `archiveArtifacts` inside `post { success }` prevents broken `.jar` binaries from being archived or passed to downstream deployment stages.

## 4. Technologies Used

- **Jenkins LTS:** `jenkins/jenkins:lts` Docker container named `jenkins` with persistent `jenkins_home` volume.
- **OpenJDK 21 LTS:** Java compiler and runtime (`java`, `javac`).
- **Apache Maven 3:** Build automation and dependency management.
- **JUnit 5:** `junit-jupiter` version `5.11.3` for automated unit testing.
- **Maven Surefire Plugin:** Version `3.5.2` for generating XML test reports.
- **Maven JAR Plugin:** Version `3.4.2` for packaging the application into an executable `.jar`.
- **Git & GitHub:** Pipeline script management through SCM.
- **WSL2 (Ubuntu) & Docker:** Development and container environment on Windows 11.

## 5. Architecture

```text
Developer (WSL2)
       |
       | git push
       v
GitHub Repository
(pom.xml, src/main/, src/test/, Jenkinsfile)
       |
       v
Jenkins Controller (Docker)
       |
       v
Lightweight SCM Checkout
       |
       v
Stage 1: Checkout
       |
       | Verify java, javac, mvn
       v
Stage 2: Compile
       |
       | mvn -B clean compile
       v
Stage 3: Test
       |
       | mvn -B test
       | Generate Surefire XML reports
       v
Stage 4: Package
       |
       | mvn -B package -DskipTests
       | Generate executable JAR
       v
Post Block
       |
       +---- Always: Publish JUnit XML reports
       |
       +---- Success: Archive and fingerprint JAR
       |
       +---- Failure: Log failure status
       |
       +---- Cleanup: Remove target/
```

### Architecture Explanation

- **Pipeline Script from SCM:** Jenkins retrieves the `Jenkinsfile` directly from the `main` branch of GitHub.
- **Maven Build Lifecycle:** Maven executes compilation, testing, and packaging through separate pipeline stages.
- **Structured Test Reporting:** Maven Surefire generates XML reports inside `target/surefire-reports/`, which Jenkins processes using the JUnit plugin.
- **Artifact Gating:** The `.jar` artifact is archived only when the complete pipeline succeeds.
- **Post-Condition Ordering:** The `cleanup` condition executes after other post conditions, ensuring Jenkins finishes publishing test reports and archiving artifacts before deleting `target/`.
- **Artifact Fingerprinting:** Jenkins records an MD5 fingerprint of the archived `.jar` to help track artifacts across builds and downstream pipelines.

### Important Maven and Jenkins Decisions

- **Batch Mode (`-B`):** Disables interactive Maven output and makes Jenkins console logs cleaner.
- **Avoiding Duplicate Tests (`-DskipTests`):** Prevents the unit test suite from executing again during the Package stage.
- **Safe JUnit Publishing (`allowEmptyResults: true`):** Prevents a missing Surefire XML report from causing a secondary failure when compilation stops before tests execute.
- **Guaranteed Cleanup (`post { cleanup }`):** Ensures generated build files are removed after all other post-build operations finish.

## 6. Prerequisites

- Running Jenkins LTS container (`jenkins`).
- OpenJDK 21 (`java`, `javac`) installed in the Jenkins execution environment.
- Apache Maven 3 (`mvn`) installed in the Jenkins execution environment.
- Jenkins JUnit plugin installed.
- Public GitHub repository named `J04-java-maven-ci`.
- Repository containing:

```text
J04-java-maven-ci/
├── pom.xml
├── .gitignore
├── Jenkinsfile
├── README.md
└── src/
    ├── main/
    │   └── java/
    │       └── com/
    │           └── cicd/
    │               └── OrderCalculator.java
    └── test/
        └── java/
            └── com/
                └── cicd/
                    └── OrderCalculatorTest.java
```

## 7. Implementation Explanation

### Key Jenkinsfile and pom.xml Concepts

- **Standard Maven Project Structure:** Application source code is stored inside `src/main/java/`, while automated tests are stored inside `src/test/java/`.
- **Java Version Configuration:** The Maven compiler plugin uses `release 21` to compile the application for Java 21.
- **JUnit 5 Integration:** The `junit-jupiter` dependency enables modern Java unit testing.
- **Maven Surefire Plugin:** Generates machine-readable XML reports inside `target/surefire-reports/`.
- **Maven JAR Plugin:** Packages the application into `j04-java-maven-ci-1.0.0.jar` with the manifest entry `Main-Class: com.cicd.OrderCalculator`.
- **Structured Test Reporting:** Jenkins publishes test results using the `junit` pipeline step.
- **Artifact Archiving:** `archiveArtifacts` stores the generated `.jar` in Jenkins.
- **Artifact Fingerprinting:** `fingerprint: true` enables artifact traceability.
- **Post Block:** Uses `always`, `success`, `failure`, and `cleanup` to manage reporting, archival, and workspace cleanup.

## 8. Execution Instructions

1. Open Jenkins at `http://localhost:8080`.
2. Create a new **Pipeline** job named `J04-java-maven-ci`.
3. Navigate to **Pipeline → Definition**.
4. Select **Pipeline script from SCM**.
5. Set SCM to **Git**.
6. Enter the repository URL:

   `https://github.com/<your-username>/J04-java-maven-ci.git`

7. Set the Branch Specifier to `*/main`.
8. Set Script Path to `Jenkinsfile`.
9. Click **Save**.
10. Click **Build Now**.
11. Open **Console Output** and verify:
    - Java and javac versions are displayed.
    - Maven version is displayed.
    - `mvn -B clean compile` completes successfully.
    - All four JUnit 5 tests pass.
    - Jenkins publishes the JUnit test results.
    - `j04-java-maven-ci-1.0.0.jar` is generated and archived.
    - Artifact fingerprinting completes.
    - The `target/` directory is removed during cleanup.

## 9. Successful Execution Evidence

### Build #1 — Initial Successful Build

- Jenkins pipeline executed successfully.
- Java source code compiled successfully.
- All four JUnit 5 tests passed.
- Jenkins published the test results.
- `j04-java-maven-ci-1.0.0.jar` was archived and fingerprinted.
- Workspace cleanup completed.
- Final status: `Finished: SUCCESS`.

### Build #2 — Intentional Unit Test Failure

- Introduced an intentional logic bug in `OrderCalculator.applyTax()`.
- Modified the function to subtract tax instead of adding it.
- Verified that the JUnit test detected the incorrect calculation.
- Jenkins skipped the Package stage.
- No `.jar` artifact was archived.
- Final status: `Finished: FAILURE`.

### Build #3 — Successful Recovery

- Reverted the intentional logic bug.
- Executed the pipeline again.
- All four JUnit 5 tests passed.
- Jenkins published the test results.
- The `.jar` artifact was archived and fingerprinted.
- Final status: `Finished: SUCCESS`.

**Screenshots to Attach:**
- Jenkins Stage View.
- Successful Build Console Output.
- Failed Build Console Output.
- Jenkins Test Result page.
- Test Result Trend.
- Archived Build Artifacts.
- Final successful Build Console Output.

## 10. Failure Scenarios and Troubleshooting

### Scenario 1: Container DNS Resolution Failure During Maven Installation

**Cause:**

Docker Desktop's internal DNS forwarder (`192.168.65.7`) failed to resolve `deb.debian.org` inside the Jenkins container after a restart.

The terminal displayed:

```text
Temporary failure resolving 'deb.debian.org'
```

**Observed Behaviour:**

- Maven installation could not retrieve packages.
- DNS resolution failed inside the Jenkins container.
- Package installation could not proceed.

**Resolution:**

- Verified that DNS resolution was working on the WSL2 host.
- Configured public DNS resolvers (`8.8.8.8` and `1.1.1.1`) in `/etc/resolv.conf` inside the Jenkins container.
- Verified DNS resolution for `deb.debian.org` and `github.com`.
- Successfully completed the Maven installation.

### Scenario 2: Intentional Unit Test Failure and Artifact Gating (Build #2)

**Cause:**

Modified `OrderCalculator.applyTax()` to subtract tax instead of adding it.

Incorrect calculation:

```java
1.0 - taxRatePercent / 100.0
```

**Observed Behaviour:**

- Compile stage completed successfully.
- Test stage failed.
- `appliesTaxAccurately` expected `118.0` but received `82.0`.
- Jenkins published the test results, showing one failure and three passes.
- Package stage was skipped.
- No `.jar` artifact was archived.
- `post { cleanup }` still removed the `target/` directory.
- Jenkins marked the build as `FAILURE`.

**Resolution:**

Reverted the broken commit using:

```bash
git revert --no-edit HEAD
git push origin main
```

Build #3 completed successfully after the intentional logic bug was reverted.

## 11. Important Concepts Learned

1. Pipeline-as-Code using Jenkins Pipeline Script from SCM.
2. Maven lifecycle phases: `clean`, `compile`, `test`, and `package`.
3. Java compilation and bytecode generation using OpenJDK.
4. Dependency management using Maven and `pom.xml`.
5. Automated unit testing using JUnit 5.
6. Structured test reporting using Maven Surefire XML reports.
7. Jenkins JUnit plugin integration.
8. Artifact packaging and archiving using `archiveArtifacts`.
9. Artifact fingerprinting using `fingerprint: true`.
10. Jenkins Declarative `post` execution order.
11. Difference between `post { always }` and `post { cleanup }`.
12. Artifact gating and regression recovery using `git revert`.

## 12. Interview Questions and Answers

### Q1. Why put `rm -rf target` in `post { cleanup }` instead of `post { always }`?

In a Declarative Jenkins pipeline, `always` executes before the other post conditions, whereas `cleanup` executes after all other post conditions.

Deleting `target/` inside `always` could remove the generated `.jar` and Surefire XML reports before Jenkins has archived the artifact and published the test results.

Therefore, `post { cleanup }` is the appropriate location for workspace cleanup when other post conditions still need generated files.

### Q2. Why pass `-DskipTests` in the Package stage when we already ran `mvn test`?

Maven's `package` lifecycle phase normally executes preceding lifecycle phases, including tests.

Passing `-DskipTests` prevents the test suite from executing a second time during packaging while still allowing Maven to create the `.jar` artifact.

This avoids unnecessary duplicate test execution.

### Q3. Why set `allowEmptyResults: true` on the Jenkins `junit` step?

If the Compile stage fails, Maven never reaches the Test stage, so Surefire XML reports might not exist.

Without `allowEmptyResults: true`, the JUnit publishing step could generate another error because the expected XML files are missing.

Setting it to `true` allows Jenkins to continue processing the post-build actions without masking the original compilation failure.

---

**Project:** J04 — Java Application CI (Maven)  
**Platform:** Jenkins  
**Category:** Continuous Integration / Pipeline as Code  
**Difficulty:** Beginner  
**Status:** Implemented, Tested and Documented
# OpenMRS autotests

Automated API and UI tests for the OpenMRS Reference Application. The suite
covers workflows including authentication, patient management, encounters,
orders, medications, appointments, laboratory tests, queues, and vitals.

The project uses Java 17, Maven, JUnit 5, Rest Assured, Selenide, and AssertJ.
Docker Compose provides OpenMRS, MariaDB, Selenoid, and a containerized test
runner. Allure, Surefire, and Swagger Coverage provide test results and API
coverage reports.

## Prerequisites

- Docker Engine or Docker Desktop with Linux containers and Docker Compose v2.
- At least 8 GB of memory available to Docker; 12 GB is recommended.
- Bash (Git Bash or WSL on Windows).
- Network access to pull container images and Maven dependencies.
- Available ports 80, 3306, 4444, and 8080.

The Docker-based pipeline does not require Java or Maven on the host.

## Getting started

1. Create a `.env` file in the repository root. The current repository does not
   include the `.env.example` referenced by the startup script, so `.env` must
   be created before running it. At minimum, configure these Compose variables:

   ```dotenv
   OMRS_DB_HOST=db
   OMRS_DB_NAME=openmrs
   OMRS_DB_USER=openmrs
   OMRS_DB_PASSWORD=<test-database-password>
   MYSQL_ROOT_PASSWORD=<test-root-password>
   SELENOID_VIDEO_OUTPUT_DIR=<absolute-host-path-to-infra-video>
   ```

   Use values appropriate for an isolated test environment. Set the video
   directory to the absolute host path for `infra/video`. Keep `.env` and
   credentials out of version control; never use production data.

2. From the repository root, start the stack and run the suite:

   ```bash
   bash infra/run-tests.sh
   ```

The script pulls the configured browser images, starts MariaDB, restores the
bundled test snapshot into an empty database, starts OpenMRS and Selenoid, and
runs the Maven suite. Existing OpenMRS databases are preserved. By default,
already-running application services are restarted.

To keep existing services running without restarting them:

```bash
bash infra/run-tests.sh --skip-restart
```

Run a single test class:

```bash
MAVEN_ARGS='-Dtest=LaboratoryApiTests' bash infra/run-tests.sh --skip-restart
```

To check Java style with a local Maven installation:

```bash
mvn --batch-mode checkstyle:check
```

## Configuration

Compose reads the root `.env` file. The runner also supports settings such as
`API_BASE_URL`, `API_VERSION`, `ADMIN_USERNAME`, `ADMIN_PASSWORD`, `UI_BASE_URL`,
`UI_REMOTE`, and `OPENMRS_STARTUP_TIMEOUT_SECONDS`. The default test-runner
credentials are intended only for the bundled test environment. Application
and UI defaults, including browser timeouts, are in
`src/main/resources/config.properties`.

For CI, store the complete environment-file contents in the `ENV_FILE` GitHub
Actions secret in the `Test` environment. A repository or environment variable
is also supported, but secrets are recommended for sensitive values. Optional
Telegram notification settings are described in [the testing guide](infra/TESTING.md).

## Reports and CI

After a run, look in:

- `target/pipeline/summary.html` and `summary.md` for test results and failures.
- `target/pipeline/maven.log` for Maven output.
- `target/surefire-reports/` for JUnit reports and `target/allure-results/` for
  Allure results and attachments.
- `target/pipeline/swagger-coverage-report.html` and
  `openapi-coverage.html` for API coverage.

The [GitHub Actions workflow](.github/workflows/test-pipeline.yml) runs on pushes
to `develop` and `master`, and can also be started manually. It runs Checkstyle
and the test pipeline, uploads reports and diagnostics, and publishes an Allure
report when results are available. The workflow evaluates Swagger condition
coverage and test success-rate quality gates; a failing Maven test run still
fails the pipeline.

## Project layout

| Path | Contents |
| --- | --- |
| `src/test/java/apiTests/` | API test suites |
| `src/test/java/uiTests/` | UI test suites |
| `src/main/java/apiParts/` | API models, requests, assertions, and test helpers |
| `src/main/java/uiParts/` | Page objects, UI elements, and helpers |
| `src/main/resources/` | Test configuration |
| `infra/` | Compose files, runner scripts, database snapshot, and API contract |
| `config/` | Checkstyle configuration |

For service configuration, external environments, troubleshooting, and
cleanup instructions, see [infra/TESTING.md](infra/TESTING.md).

# TaskFlow Decision Log

## 2026-11-26 — Java 21 and Spring Boot 4.2.0

**Context:** New project used as an infrastructure lab (AWS, Terraform, Docker, Kubernetes). Spring Initializr no longer offers the 3.x line; 4.x is the current one.

**Decision:** Java 21 (LTS) with Spring Boot 4.2.0 and Maven.

**Alternatives:** Spring Boot 3.5.x (no longer in Initializr's catalog and past community support); Java 25 (newest LTS, but adoption in companies is still ramping up).

**Consequences:** Some starter and library names differ from Boot 3. Many companies still run 3.x, but the core concepts (REST, JPA, validation, actuator, testing) are the same.

## 2026-11-26 — Package by feature

**Context:** The V1 API has a single domain (tasks). The code can be grouped by layer (`controller/`, `service/`, `repository/`) or by feature (`task/`).

**Decision:** Package by feature: `com.taskflow.task` holds the entity, enum, repository, service, controller and DTOs (in `task.dto`). Cross-cutting error handling lives in `com.taskflow.error`.

**Alternatives:** Package by layer, which is common in tutorials but spreads one feature across many packages.

**Consequences:** Everything about tasks is in one place and classes can stay package-private where possible. A future feature gets its own package.

## 2026-11-26 — Task timestamp is a server-set createdAt

**Context:** The original V1 scope listed a "date" field without saying what it meant. `date` is also a reserved word in SQL.

**Decision:** The field is `createdAt` (`Instant`), set by the server when the task is first persisted and never updated. Clients cannot send it.

**Alternatives:** A client-provided `dueDate` (`LocalDate`), which adds validation rules (e.g. past dates) without adding infrastructure value.

**Consequences:** Request DTOs have no date field. A due date can be added later as a separate, optional field.

## 2026-11-26 — ProblemDetail as the error format

**Context:** The API needs a consistent JSON body for errors (validation, not found, malformed requests, unexpected failures).

**Decision:** Use Spring's `ProblemDetail` (RFC 9457). A `@RestControllerAdvice` extends `ResponseEntityExceptionHandler`, adds a field-level `errors` map for validation failures, and maps `TaskNotFoundException` to 404. Unexpected exceptions return a generic 500 without stack traces.

**Alternatives:** A custom error DTO, which is more code to maintain and not a standard.

**Consequences:** Error responses follow a public standard and Spring's own exceptions are already handled by the base class.

## 2026-11-26 — ddl-auto=create-drop for now, schema migration deferred

**Context:** Locally the app runs on in-memory H2. Production will use PostgreSQL on RDS, where the schema must survive restarts and deployments.

**Decision:** Use `spring.jpa.hibernate.ddl-auto=create-drop` for local development and tests. Schema migration (e.g. Flyway with `ddl-auto=validate`) is decided in the RDS step.

**Alternatives:** Adding Flyway from the start, which is more setup before there is a real database to migrate.

**Consequences:** Data is lost on every restart locally. This setting must not reach the RDS environment.

## 2026-11-27 — Sequential Long IDs

**Context:** Tasks use auto-increment `Long` IDs (`GenerationType.IDENTITY`). Sequential IDs are guessable, which becomes a security concern when resources belong to users.

**Decision:** Keep sequential IDs in TaskFlow.

**Alternatives:** Random UUIDs, which are not guessable but are larger and fragment indexes; time-ordered UUIDs (UUIDv7), which avoid most of the index fragmentation.

**Consequences:** Acceptable here: there is no authentication, no per-user data and no sensitive information. Gaps after deletions are expected. Revisit when authentication or sensitive data is added.

## 2026-12-08 — First EC2 deployment: Amazon Linux 2023 on t3.small

**Context:** TaskFlow V1 needs a manual deployment before automating it with Terraform.

**Decision:** Amazon Linux 2023, t3.small (x86_64, 2 GiB), default VPC, 8 GiB gp3. Security group allows SSH and 8080 only from my public IP. Host firewall (ufw) is not used; the security group is the single network control.

**Alternatives:** t3.micro (1 GiB: too tight, the JVM uses ~575 MB), Ubuntu (more familiar, fewer AWS defaults), custom VPC by hand (deferred to the Terraform phase).

**Consequences:** public IP changes on stop/start (no Elastic IP yet); the jar is built on the instance for now because uploads from my home network were too slow.

## 2026-12-09 — Flyway + validate for RDS; H2 + create-drop for local and tests

**Context:** RDS needs a schema that survives restarts and deployments, and schema changes need a reviewable history. This resolves the 2026-11-26 entry that deferred schema migration to the RDS step.

**Decision:** In the `prod` profile, Flyway owns the schema (`src/main/resources/db/migration`, starting with `V1__create_task_table.sql`) and Hibernate runs with `ddl-auto=validate`, so the app fails at startup if the entity and the schema disagree. The default profile (local development and tests) keeps in-memory H2 with `ddl-auto=create-drop` and Flyway disabled.

**Alternatives:** `ddl-auto=update`, which has no history or review of schema changes, never drops or renames columns, cannot migrate data, and produces a result that depends on the database's current state. Liquibase, which is more flexible but more verbose than plain SQL migrations. Flyway in every profile, which would test the migrations but runs PostgreSQL SQL against H2.

**Consequences:** The migration SQL is not run by the test suite, so errors surface only when the app starts against PostgreSQL. `validate` does not check column lengths, nullability or CHECK constraints, so those must be kept in sync with the entity by hand. A Testcontainers PostgreSQL test can cover this later. Adding a `TaskStatus` value now requires a migration because of the CHECK constraint on `status`.

## 2026-12-09 — RDS PostgreSQL for TaskFlow

**Context:** The `prod` profile needs a persistent PostgreSQL database reachable from the EC2 instance.

**Decision:** RDS PostgreSQL on db.t3.micro, single-AZ, 20 GiB gp3, not publicly accessible. Its security group allows 5432 only from the EC2 security group, not from IP addresses. Credentials are self-managed and live in `/etc/taskflow/taskflow.env` (owned by root, mode 600), loaded by systemd through `EnvironmentFile`; they are never in the repository. The connection uses TLS (`?sslmode=require`).

**Alternatives:** RDS-managed credentials in Secrets Manager, which rotate automatically and would break a static environment file; revisit them with an IAM role in the Terraform phase. Multi-AZ, which adds cost that a lab does not need.

**Consequences:** Verified on the instance: Flyway applied V1 on an empty database, Hibernate validation passed, and data survived a service restart. Rotating the password is a manual step (update RDS and the environment file, then restart the service). Single-AZ means no automatic failover.

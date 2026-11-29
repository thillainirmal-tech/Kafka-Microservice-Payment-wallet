# Building and verifying locally

This repository is a Maven multi-module project targeting Java 21.

## Prerequisites

- JDK 21
- Git
- No global Maven installation is required; use the included Maven Wrapper.

Confirm the active Java version before building:

```text
java -version
```

## Verify the complete project

Run this from the repository root.

### Windows PowerShell

```powershell
.\mvnw.cmd --batch-mode verify
```

### macOS or Linux

```bash
./mvnw --batch-mode verify
```

The `verify` lifecycle compiles every configured module and runs its tests. This is the same command contributors should run before opening a pull request.

## Verify one module

Use Maven's reactor options to test a module together with its required project dependencies:

```text
./mvnw --batch-mode -pl user-service -am verify
```

On Windows, replace `./mvnw` with `.\mvnw.cmd`.

Available reactor modules are:

- `user-service`
- `wallet-service`
- `Transaction-service`
- `notification-service`
- `Common-CodeBase`

Module paths are case-sensitive on macOS and Linux; use `Transaction-service` exactly as written.

## Before opening a pull request

1. Rebase or update the branch from `main`.
2. Run the full `verify` command.
3. Keep credentials, local databases, generated files, and personal data out of the commit.
4. Document any configuration or behavior change in the pull request.

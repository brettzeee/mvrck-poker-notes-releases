# Technical overview

Public v1.0.0 — engineering portfolio summary.

## Technology stack

- Python 3.15
- PySide6 Essentials and Qt Widgets
- SQLite relational persistence
- pytest automated validation
- Git and GitHub Actions continuous integration
- PyInstaller one-directory Windows packaging
- Inno Setup Windows installer

This is a summary of the design, not publication of the proprietary source.

## Architecture

```mermaid
flowchart TD
    UI[Desktop presentation] --> S[Application services]
    S --> R[Repositories]
    R --> DB[(Local SQLite database)]
    S --> P[Local preferences]
    S --> B[Local backup and import/export]
```

The presentation layer collects user input. Application services validate
operations and coordinate repositories. Repository methods use parameterized
queries and managed transactions. Schema migrations are versioned; foreign
key constraints protect relational integrity. Backup and restore workflows
are independently validated.

The classification model supports two independent optional single
assignments (archetype and playing style), and multiple behavioral tags.
Player identity is scoped by poker site.

## Validation

- 2,112 automated tests and 93 subtests passed during internal validation.
- Database benchmarks against 10,000 synthetic players met all eight
  targets during the milestone validation process. Results are specific
  to the benchmark environment, not universal performance guarantees.
- Windows internal installer tested on two devices.
- Internal v0.9.0 to v1.0.0 upgrade validated by the developer.

The maintainer reports 2,112 automated tests and 93 subtests passed,
successful internal installation on two Windows devices, an internal
v0.9.0 to v1.0.0 upgrade, production-installer checksum verification and
completion of final artifact acceptance and public download checks.
These are developer-reported results, not independent certification.

The production installer is unsigned; the public release includes source
and notice assets. The precise upstream build correspondence and embedded
notice coverage were not independently certified.

## Repository strategy

Application implementation and private development history are kept apart
from this independent product documentation repository. The
public distribution contains reviewed binaries, release documentation,
checksums and applicable third-party license/source materials, not
proprietary MVRCK application source.

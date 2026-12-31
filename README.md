<p align="center">
  <img src="assets/mvrck-wordmark.png" alt="MVRCK" width="420">
</p>

<h1 align="center">MVRCK Poker Notes</h1>

<p align="center"><strong>Your observations. Your intelligence. Your game.</strong></p>
<p align="center">A private, local-first notebook for manually authored poker observations.</p>

---

**Release status:** v1.0.0 — publicly available (December 29, 2026).

## Download

[![Download MVRCK Poker Notes](https://img.shields.io/badge/Download-v1.0.0-D4B477?style=for-the-badge)](https://github.com/brettzeee/mvrck-poker-notes-releases/releases/tag/v1.0.0)

Free proprietary software for Windows x64.

[Installer](https://github.com/brettzeee/mvrck-poker-notes-releases/releases/download/v1.0.0/MVRCK-Poker-Notes-Setup-v1.0.0.exe) · [Release assets and checksums](https://github.com/brettzeee/mvrck-poker-notes-releases/releases/tag/v1.0.0) · [User guide](docs/USER_GUIDE.md)

No account, subscription or payment required.

## A better way to remember

Reading opponents is a human skill. Remembering a large number of
personal observations shouldn't require dozens of separate text files.

MVRCK gives players a structured desktop workspace for recording,
organizing and reviewing their own notes away from active play.
It does not observe poker games, make decisions or analyze opponents
on the user's behalf.

## Features

| | |
| --- | --- |
| **Player directory** | Organize profiles by poker site and username, with search and detailed filters. |
| **Three-layer classification** | Independently assign a player archetype, playing style and multiple behavioral tags. |
| **Observation journal** | Record, revisit, edit and delete manually authored observations. |
| **Personal catalog** | Customize classifications and tags, including their visual colors. |
| **Data portability** | Preview permitted user-authored note imports and export CSV reports. |
| **Local data protection** | Create and restore local SQLite backups. |
| **Desktop experience** | Dark theme, keyboard navigation and remembered layout preferences. |

### Manual by design

- No HUD, overlay, solver or live strategic recommendations.
- No automated hand-history collection, screen scraping or opponent tracking.
- No account requirement, telemetry or cloud synchronization.
- No automatic classification or note generation.

Use MVRCK for post-session review with poker clients closed, unless the
applicable operator expressly permits the intended use. Operator policies
may restrict notes or retention even outside active gameplay.
Poker site names are organization labels, not integrations or endorsements.

## Application screenshots

### Player directory

![Player directory](docs/screenshots/playerDirectory.png)

### Player profile management

![Player editing](docs/screenshots/playerEdit.png)

### Classification management

![Classification manager](docs/screenshots/classificationManager.png)

### Advanced search

![Advanced search](docs/screenshots/advancedSearch.png)

### Backup and restoration

![Database backup and restoration](docs/screenshots/databaseBackupRestore.png)

### Manual note import

![Manual note import](docs/screenshots/importNotes.png)

## Availability

Download the official [v1.0.0 Windows installer](https://github.com/brettzeee/mvrck-poker-notes-releases/releases/download/v1.0.0/MVRCK-Poker-Notes-Setup-v1.0.0.exe) from the
[release page](https://github.com/brettzeee/mvrck-poker-notes-releases/releases/tag/v1.0.0). Windows 10/11 x64 is the initial target.
Close all MVRCK instances and make a backup of any existing notebook.
Compare the installer SHA-256 digest with the release's SHA256SUMS.txt
before running it. The installer is unsigned; Windows may show an
unknown-publisher or reputation warning. A matching checksum verifies
integrity against the published manifest, not publisher authenticity.
Do not disable Windows protections. If you cannot establish trust, stop
and contact the maintainer.

Run the installer, review the terms, and launch MVRCK from the Start menu.
No Python installation or account is required. Program files and notebook
data are stored separately; retain a separate backup before any upgrade or
uninstall. Third-party notices are available in the installed licenses
directory and the [release assets](https://github.com/brettzeee/mvrck-poker-notes-releases/releases/tag/v1.0.0).

## Project engineering

MVRCK was developed as a modular Python desktop application using PySide6
and SQLite. The application separates presentation, services, repositories
and transactional persistence. Schema migrations, validation and backup
workflows are tested independently.

| Internal candidate validation | Result |
| --- | ---: |
| Automated tests | 2,112 passed |
| Subtests | 93 passed |
| Windows devices used in validation | 2 |
| Upgrade from internal v0.9.0 to v1.0.0 | Passed |

Results are from the developer's internal validation, not independent
certification or a guarantee of compatibility with every Windows system.
See the [technical overview](docs/TECHNICAL_OVERVIEW.md) for additional detail.

## Documentation

- [User guide](docs/USER_GUIDE.md)
- [Privacy and local data](docs/PRIVACY.md)
- [Competitive integrity](docs/COMPETITIVE_INTEGRITY.md)
- [Technical overview](docs/TECHNICAL_OVERVIEW.md)
- [Version 1.0.0 release notes](docs/RELEASE_NOTES_v1.0.0.md)
- [Support](SUPPORT.md) and [security reporting](SECURITY.md)

## About the developer

**Brett Zierath** — Founder and developer, MVRCK Poker Notes.

A VoIP and ISP engineer with a background in technical troubleshooting,
systems administration and software development. MVRCK brings together
a personal interest in poker, interface design and disciplined engineering.

This repository is the independent product showcase and public distribution
hub. The application source and private development history are maintained
separately. See [NOTICE.md](NOTICE.md) regarding the proprietary product and
third-party components.

---

<p align="center"><strong>Preserve the skill. Respect the game.</strong></p>

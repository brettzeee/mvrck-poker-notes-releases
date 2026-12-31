# User guide

## Installation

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

## First launch

MVRCK opens a local notebook. A fresh notebook contains ten starter poker
site labels, an Unclassified site and one example profile, Player 1.

The example is not an actual opponent. You can edit or delete it.

## Player directory

1. Open **Players** and select **New player**.
2. Choose a poker site or leave it Unclassified.
3. Enter the username as you personally recorded it.
4. Choose an archetype and playing style if appropriate.
5. Select any relevant behavioral tags and save.

A username is scoped to its poker site. A profile can be assigned to a
known site from Unclassified when appropriate. The application prevents
certain duplicate identities and does not automatically merge profiles.

Search by username. Use filters to narrow the directory by site,
classification or tags. Change the sort order for the preferred view.

## Classifications

The three independent classification layers organize your personal assessments:

- **Archetype:** perceived player background or experience.
- **Playing style:** general manner of play as you perceive it.
- **Behavioral tags:** multiple specific tendencies you personally observed.

You may leave classifications unassigned and revise them as your understanding
changes. A label is a subjective note, not an automatically calculated statistic.

From **Classifications**, customize the available categories, tags and
colors. Deleting a classification does not delete the associated player.

## Observations

Select a player and choose **New note**. Enter your own observation and save.
Use the observation history to read, edit or delete existing entries.
Use the keyboard shortcut help in the application for available shortcuts.

Avoid sensitive identifying information, account credentials or information
you are not permitted to retain.

## Import and export

Use **Import manual notes** for appropriately permitted, personally authored
observations. Follow the dialog's template and preview, review rows and
confirm only the intended import. MVRCK does not independently authenticate
the origin of imported material.

Use **Export notes** to save a CSV report locally. Review exported contents
and remember that a spreadsheet or another application may expose private data.
Do not share opponent databases or import automated tracking data.

## Backup and restore

Use **Database backups** to create a local backup. Keep an independent copy
of important backups in a protected location. Restore only a trusted backup
of your own notebook; a restore can replace current records. Review the
confirmation and preserve a backup of current data before proceeding.

## Use responsibly

Use MVRCK outside active play with poker clients closed unless the applicable
operator expressly authorizes your use. Site labels do not imply endorsement
or permission. See [competitive integrity](COMPETITIVE_INTEGRITY.md).

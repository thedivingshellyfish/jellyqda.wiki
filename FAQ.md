## Does jellyqda upload my data anywhere?

No. jellyqda is 100 % offline: data is stored only in your local `.jellyqda` SQLite file, the interactive app binds to loopback `127.0.0.1` only, and nothing ever leaves your machine. No cloud, no uploads, no telemetry.

## Is that enough for GDPR / DSGVO?

That is the design goal: local-only storage means no third-party processors are involved in storing transcripts. You are still responsible for your own folder permissions and backups.

## What file formats can I import?

`.txt`, `.md`, `.docx` and `.pdf` (with encoding detection, stored as UTF-8). The original files are kept unchanged in an `originals/` folder next to the project file.

## Why do my codings never "drift"?

Because imported text is **frozen** at import time into `sources.frozen_text`, and codings are stored as character offsets into exactly that frozen text. Import files can change or disappear; your codings stay put.

## Where are my backups?

`qda_backup()` (and the app's red X button) write timestamped zip snapshots to a `jellyqda-backups/` folder *outside* the project folder. If the parent directory is not writable, jellyqda falls back to `<project-dir>/jellyqda-backups/` with a warning. Snapshots rotate; an auto-snapshot fires every 25 audited actions by default (configurable in `qda_open()`).

## I coded something by mistake. Is there an undo?

Yes: the app has an Undo button in the top bar, and the console API offers `qda_undo()`. Both work on top of the audit trail, which you can also export with `qda_export("audit")` for your methods section.

## Do I need RStudio?

No. The console API (`qda_*()` functions) works in any R session, and the interactive app opens in any web browser. RStudio is recommended, but not required.

## Does my interview data ever end up in the git repository?

No. `.gitignore` excludes `*.jellyqda` files, `originals/`, backups and exports, so interview data never enters version control.

## How do I cite jellyqda?

Run `citation("jellyqda")` after installation. The CITATION file in the repo has the details.

## I found a bug. What do I do?

Please open an [issue](https://github.com/thedivingshellyfish/jellyqda/issues) with a reproducible example (fake data only - never paste real transcripts). For code contributions, see the [CONTRIBUTING guide](https://github.com/thedivingshellyfish/jellyqda/blob/main/CONTRIBUTING.md); the test suite includes an offline guarantee.

## Where do I start reading code?

`R/schema.R` (the database schema) and `R/jellyqda-package.R` (package docs). Each file in `R/` starts with a header comment explaining its role.
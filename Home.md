## Welcome to the jellyqda wiki 🪼

jellyqda is a small R package for qualitative coding (QDA) of interview transcripts and field notes. It is RStudio-native, runs 100 % offline, and was built for a master's thesis: no cloud, no uploads, no telemetry.

All project data lives in one SQLite file per project (*.jellyqda). Imported text is frozen at import time, so character offsets in codings never drift. Every action is recorded in an audit trail (events table) that can be exported for the methods section.

## Why jellyqda?
* 100 % offline, local-only storage (DSGVO-friendly: no cloud, no uploads)
* Import .txt, .md, .docx, .pdf (encoding detection, UTF-8)
* Scriptable console API: everything returns tibbles, Viewer output via qda_view()
* An interactive, browser-based coding app: qda_app()
* Timestamped zip backups with rotation, outside the project folder
* Audit trail with undo: qda_export("audit") and qda_undo()
* Free forever (MIT license)

## Wiki pages
* [[Getting Started]] - install jellyqda and run your first coding session
* [[Features]] - the console API, the interactive app, exports, and customization
* [[FAQ]] - data safety, backups, citations, and more

## More documentation
* README - full project overview
* After installation: vignette("jellyqda")
* citation("jellyqda") - how to cite jellyqda in academic work
* Contributing guide
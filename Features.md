## Offline by design

- One SQLite file (`*.jellyqda`) per project holds everything: `sources`, `codes`, `codings`, `memos`, `summaries`, `events`.
- Text is **frozen** at import into `sources.frozen_text`; all codings are 1-based character offsets into that frozen text, so they can never drift.
- The interactive app serves a **loopback-only** local web UI (`127.0.0.1`) - still fully offline.
- Every mutation is logged to `events`, which powers both `qda_export("audit")` and `qda_undo()`.

## Console API (V1)

| function | job |
|---|---|
| `qda_open(path)` | open or create the project file |
| `qda_import(files)` | import txt/md/docx/pdf, freeze text |
| `qda_sources()` | list sources |
| `qda_view(source)` | transcript with segment numbers + colored codings in the Viewer |
| `qda_codes()` / `qda_code_add(label, parent)` | codebook tree |
| `qda_code_rename()` / `qda_code_delete()` | codebook maintenance (audited) |
| `qda_code(source, code, segment or start/end, memo)` | assign a code |
| `qda_codings()` / `qda_coding_delete()` | list / remove codings |
| `qda_segments(code)` | all segments per code |
| `qda_memo_add()` / `qda_memos()` | free memos |
| `qda_export(what)` | `segments` / `codings` / `codebook` / `audit` / `report` / `all` |
| `qda_backup(path, keep)` | timestamped zip, rotating, outside the project folder |
| `qda_stats()` | progress overview |
| `qda_matrix()` | code x source counts |

## The interactive app (V2): `qda_app()`

One command starts a local web UI. The layout shows all panes at once and follows the workflow logic you may know from MAXQDA (in jellyqda's own look):

| Classic QDA window | jellyqda pane in `qda_app()` | API |
|---|---|---|
| Document System | Dokumente tree + import | `qda_sources()` |
| Code System | Code System tree, colors, add/rename/delete | `qda_codes()` |
| Document Browser | mark text, colored code buttons, memo field | `qda_view()` |
| Retrieved Segments | segments of the selected code (click = jump) | `qda_segments()` |
| Memo panel | Memos: memo-marked passages + free memos, editable | `qda_memos()` |
| Code Matrix Browser | Code-Matrix: counts, SUM rows, cell intensity | `qda_matrix()` |
| Summary Grid | Summary Grid: per-cell summaries (saved, audited) | `qda_summary_set()` |

App highlights:

- **Shortcuts:** `Ctrl+1..9` assign the marked text to the n-th code button, `Ctrl+M` saves a memo.
- **Undo** button (top bar) reverts the last action via the audit trail - API: `qda_undo()`.
- **Project-wide search** that jumps to every hit in the browser.
- **Variables** (case attributes like age) per document, with filters - API: `qda_source_set_var()` / `qda_source_vars()` / `qda_source_del_var()`.
- **Re-parent codes** by dragging (cycle-safe) - API: `qda_code_move()`.
- **Flexible panes:** drag panels between columns, drag column borders to resize, layout saved in localStorage; "Layout reset" restores the default.
- **Dark mode**, help modal, progress bars per document, session resume, file drag & drop import, zoom, "Gespeichert" timestamp indicator.
- **HTML report:** `qda_export("report")` writes a standalone `exports/report_*.html` with all documents, colored codings, codebook, memos and stats.

## Customizing the look

All visuals live in the single file `R/app.R` (no build step): CSS in the `shiny::tags$style(...)` block, base theme color in `bslib::bs_theme(...)`, per-code colors via `qda_code_add(color = "#...")`. After editing: `pkgload::load_all(".")` in dev, or rebuild and restart `qda_app()`.

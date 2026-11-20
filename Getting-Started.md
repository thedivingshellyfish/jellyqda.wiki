# Getting Started

## Requirements

- R (current version)
- RStudio (recommended; `qda_view()` and the RStudio Addin use the Viewer pane)
- The `remotes` or `pak` package (once) to install from GitHub

## Install

```r
# from GitHub:
remotes::install_github("thedivingshellyfish/jellyqda")
# or:
pak::pak("thedivingshellyfish/jellyqda")

# or from a local clone (no CRAN dependency needed):
install.packages("path/to/jellyqda", repos = NULL, type = "source")

# core dependencies:
#   DBI, RSQLite, readr, stringi, officer, pdftools, tibble,
#   jsonlite, htmltools, digest, zip
# for the Shiny app (Suggests, install once):
#   shiny, bslib, colourpicker, fontawesome
```

## Your first coding session

```r
library(jellyqda)

qda_open("myproject.jellyqda")                         # open or create a project file
qda_import(c("interview_01.txt", "interview_02.docx")) # import + freeze texts (originals kept)

qda_code_add("Career path")                            # deductive start of your codebook
qda_code_add("SME", parent = "Career path")            # nested subcode

qda_view(1)                                            # transcript in the Viewer, numbered segments
qda_code(source = 1, segment = 3, code = "SME", memo = "5 years at SME")
qda_code(source = 1, start = 120, end = 340, code = "Career path") # or by offsets

qda_segments("SME")   # all passages per code
qda_codes()           # codebook tree
qda_stats()           # progress: % of material coded
qda_export("all")     # segments / codebook / audit / report as files
qda_backup()          # timestamped zip snapshot
```

Prefer coding in the app instead of the console? Just run:

```r
qda_open("myproject.jellyqda")
qda_app()   # local web UI (loopback only, still fully offline)
```

See [[Features]] for what the app can do.

## Tips

- **Back up after each session:** `qda_backup()` writes a timestamped zip to a `jellyqda-backups/` folder *outside* the project folder (the app's red X button does export + backup for you). An auto-snapshot fires after every 25 audited actions (see `qda_open()`).
- **Example data:** bundled fake transcripts (and a deliberately broken PDF) live in `inst/extdata/`.
- **End-to-end demo:** `source("demo/jellyqda-demo.R")`
- **German template script** with commented steps: `inst/examples/jellyqda-vorlage.R`
- **Data hygiene:** interview data never enters the git repository (`.gitignore` excludes `*.jellyqda`, `originals/`, backups, exports).

Stuck? Check [[FAQ]] or open an [issue](https://github.com/thedivingshellyfish/jellyqda/issues).

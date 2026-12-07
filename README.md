# Category Software

Release channel for the company-classification pipeline EXE.

The fleet does **not** normally download from here. Each machine pulls from the
internal server, because ~600 systems behind one office IP would hit GitHub's
secondary rate limits. GitHub is the versioned archive and the automatic
fallback when the internal server is unreachable.

Every release carries two assets:

| Asset | Purpose |
| --- | --- |
| `award_category_AllinOne_QA.exe` | the build |
| `version.txt` | the tag, e.g. `V2`, no trailing newline |

`version.txt` is what the launcher reads to decide whether to download, so the
two must always be published together.
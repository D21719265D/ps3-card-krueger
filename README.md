# Replication of Card and Krueger (1994)

Replication package for Problem Set 3, Empirical Methods (22MO0010), University of Zurich, HS 2026.

Group: Drenis Dakaj, Giulian Nikita Hard, Irem Sena Kaya, Jan Niklas Pfiffner.

Repository: https://github.com/D21719265D/ps3-card-krueger

Paper: Card, D., & Krueger, A. B. (1994). Minimum wages and employment: A case study of the fast-food industry in New Jersey and Pennsylvania. *American Economic Review, 84*(4), 772–793.

## Folder structure

| File | Content |
|---|---|
| `PS3_Card_Krueger.Rmd` | The only script. It reads the raw data, constructs all variables, estimates all models and produces the full report (PDF), including every table and figure. |
| `public.dat` | Original New Jersey–Pennsylvania survey data (410 restaurants, two waves), unmodified. |
| `README.md` | This file. |

## How to run

1. Download or clone the repository and keep both files in the same folder.
2. Open `PS3_Card_Krueger.Rmd` in RStudio and click **Knit**, or run `rmarkdown::render("PS3_Card_Krueger.Rmd")` in R.
3. Requirements: R (the submitted report was built with R 4.3.3, rmarkdown 2.25 and knitr 1.45) with the packages `rmarkdown` and `knitr`, and a LaTeX installation for the PDF output (for example `tinytex::install_tinytex()`). All estimations use base R (`lm()`), so no further packages are needed.

## Software and package versions

The exact versions of R, `rmarkdown` and `knitr` used to produce the submitted report are printed automatically in Appendix A.1 of the report (row "Software and version"). To check your own versions, run `getRversion(); packageVersion("rmarkdown"); packageVersion("knitr")` in R.

There is only one script, so there is no order in which scripts have to be run. No random numbers are used.

## Which code chunk produces what

| Output in the report | Code chunk in `PS3_Card_Krueger.Rmd` |
|---|---|
| Data cleaning and FTE employment | `data-prep` |
| Table 1 (replication of Table 3 in the paper) | `table3` |
| Table 2 (replication of Table 4 in the paper) | `table4-sample`, `table4-model1` to `table4-model5`, `table4-results` |
| Figure 1 (replication of Figure 1 in the paper) | `figure1-wages` |
| Figure 2 (employment before and after) | `figure2-employment` |
| Numbers in Sections 3.5 and 4.2 (GAP effects, robust standard errors) | `interpretation` |
| Table 3 (extension: controlling for initial employment) | `extension` |

## Data source

The data come from the authors' original replication package (`njmin.zip`), available on David Card's website: https://davidcard.berkeley.edu/data_sets.html (direct link: https://davidcard.berkeley.edu/data_sets/njmin.zip, accessed November 22, 2026). Only the data file `public.dat` is included here; the authors' code, codebook and survey files are not.

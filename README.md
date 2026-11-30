# Replication of Card and Krueger (1994)

Replication package for Problem Set 3, Empirical Methods (22MO0010), University of Zurich, HS 2026.

Group: Drenis Dakaj, Giulian Nikita Hard, Irem Sena Kaya, Jan Niklas Pfiffner.

Paper: Card, D., & Krueger, A. B. (1994). Minimum wages and employment: A case study of the fast-food industry in New Jersey and Pennsylvania. *American Economic Review, 84*(4), 772–793.

## Folder structure

| File | Content |
|---|---|
| `PS3_Card_Krueger.Rmd` | The only script. It reads the raw data, constructs all variables, estimates all models and produces the full report (PDF), including every table and figure. |
| `public.dat` | Original New Jersey–Pennsylvania survey data (410 restaurants, two waves), unmodified. |
| `README.md` | This file. |

## How to run

1. Download the repository and keep both files in the same folder.
2. Open `PS3_Card_Krueger.Rmd` in RStudio and click **Knit**, or run `rmarkdown::render("PS3_Card_Krueger.Rmd")` in R.
3. Requirements: R 4.6 with the packages `rmarkdown` and `knitr`, and a LaTeX installation for the PDF output (for example `tinytex::install_tinytex()`). All estimations use base R (`lm()`).

There is only one script, so there is no order in which scripts have to be run. No random numbers are used.

## Data source

The data come from the authors' original replication package (`njmin.zip`), available on David Card's website: https://davidcard.berkeley.edu/data_sets.html (accessed November 22, 2026). Only the data file `public.dat` is included here; the authors' code, codebook and survey files are not.

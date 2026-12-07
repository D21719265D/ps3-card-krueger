# Problem Set 4 — Minimum wages and employment

University of Zurich, Empirical Methods (22MO0010), HS 2026.
Based on our PS3 replication of Card & Krueger (1994).

## Preview and deploy

Open `docs/index.html` in a normal browser. It is self-contained (HTML, CSS, JS and aggregate results), works offline, and has no external libraries. To publish in the existing PS3 repository, add `docs/index.html` and `docs/build-data.js` without replacing the PS3 report or README. Keep this README_PS4.md in the repository root.

1. Open the existing GitHub repository: https://github.com/D21719265D/ps3-card-krueger
2. Upload the `docs` folder and this README_PS4.md to the main branch (do not upload the ZIP itself). If the repository already has a `docs` folder, inspect it first and merge carefully.
3. Repository Settings > Pages > Build and deployment > Source: Deploy from a branch > select the actual default branch (usually main) and `/docs` > Save.
4. Once deployment succeeds, open the exact live URL shown by GitHub Pages. It is expected to look like `https://d21719265d.github.io/ps3-card-krueger/`, but do not submit an unverified URL.
5. Test anonymously in a private browser window: switch all chart and table controls and open the solutions. Ensure the repository and the website are accessible to the TAs.
6. Submit a short PDF via OLAT with the live website link, the repository link, group members and IDs, following `StudentID_StudentID_StudentID_StudentID_PS4.pdf`. Deadline: 14 December 2026, 23:59. Use the course instructions and verify IDs yourself.

## Reproduction

The website uses the raw data and definitions in our PS3 R Markdown report. It embeds aggregate results recalculated from the original 410 rows, not individual restaurant records. The raw `public.dat` remains unchanged in the existing PS3 repository. The optional Node.js script uses the same fixed-width variable positions, sample restrictions, and OLS specifications as PS3; it also computes HC1 for each model. To refresh the embedded results from the raw dataset, run from repository root:

```sh
node docs/build-data.js public.dat
```

No npm dependencies are required. The script checks the 410/384/357 sample counts, six closures and the baseline and extension point estimates. The original R report remains the authoritative PS3 replication. The website uses approximate normal 95% confidence intervals (estimate ± 1.96 × SE), not exact t-based intervals; it scales GAP by 0.10 for interpretation. HC1 does not account for within-state correlation.

## Source and interpretation

- Card, D., & Krueger, A. B. (1994). Minimum wages and employment: A case study of the fast-food industry in New Jersey and Pennsylvania. American Economic Review, 84(4), 772–793. https://www.jstor.org/stable/2118030
- Original data: https://davidcard.berkeley.edu/data_sets.html (njmin.zip).
- PS3 code and README: existing repository above.

The public website uses a team label rather than student IDs. The group should review the wording and suggested exam questions, adapt them to the mock exam if available, verify all claims, and decide whether to display their names. AI assisted website construction, data cross-checks, and draft exam questions; the team must understand and take responsibility for the submitted content. No live hosting or GitHub upload has been performed by this package.

# Predicting Coffee Quality

A regression analysis of which measurable traits of a coffee lot are associated with its cup score, using 1,040 Coffee Quality Institute reviews.

**[Read the full report (PDF)](https://hnbohn.github.io/coffee-quality-regression/coffee-quality-report.pdf)**

![Standardized coefficients with 95% confidence intervals for altitude, moisture, and Category Two defects](figures/coefficient-plot.png)

## Key findings

- **Altitude:** each additional 1,000 m is associated with a score about 1.0 points higher.
- **Moisture:** each 0.01 increase is associated with a score about 0.06 points lower.
- **Category Two (less severe) defects:** each additional defect is associated with a score about 0.10 points lower.
- **Category One (severe) defects:** these add almost no information once the other three are included.
- **Limits of the model:** it explains only about 13% of the variability in scores, so most of what separates high- and low-scoring coffees is not captured by these variables.

## Methods

- Simple and multiple linear regression in R
- Backward elimination with partial F-tests
- Checks for multicollinearity, model assumptions, and influential points
- Robust (HC3) standard errors and a 2,000-sample bootstrap

## Files

| File | Description |
|---|---|
| `coffee-quality-report.pdf` | Finished report |
| `coffee-quality-report.Rmd` | Report text and all analysis code |
| `preamble.tex` | PDF styling |
| `figures/` | Chart shown above |

## Reproduce the report

1. Install the packages:

   ```r
   install.packages(c("rmarkdown", "bookdown", "tidyverse", "broom", "GGally", "car",
                      "leaps", "knitr", "kableExtra", "sandwich", "lmtest"))
   ```

2. Install LaTeX if needed: `install.packages("tinytex"); tinytex::install_tinytex()`
3. Knit the report:

   ```r
   rmarkdown::render("coffee-quality-report.Rmd", "bookdown::pdf_document2")
   ```

The data load from GitHub, so an internet connection is needed. The PDF uses the Georgia, Calibri, and Consolas fonts. If they are not installed, change the font names at the top of the `.Rmd` file.

## Data

Coffee Quality Institute reviews, compiled by James LeDoux in the [coffee-quality-database](https://github.com/jldbc/coffee-quality-database) repository.

## Author

Haley Bohn, Data Science and Statistics, Willamette University. This began as a final project for Advanced Linear Regression and was revised for this portfolio.

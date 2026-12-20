# Zillow Property Valuation and Model Evaluation

Team project: 77,613 raw records, property feature engineering and assessment-value regression.

## Approach
- Explored missingness, skew and property characteristics.
- Cleaned, encoded and engineered candidate predictors.
- Compared linear regression, ridge and histogram gradient boosting using dollar MAE and residual analysis.

## Recorded results
- Team final report: 77,613 rows and 55 raw columns; 73,624 modeling rows and 98 predictors.
- Team final report: histogram gradient boosting CV MAE ≈ $153,588 and test MAE ≈ $153,763, versus ≈ $177,000 for linear/ridge.

## Limitations
Metrics are reported by the team report rather than recalculated. This is assessed-value regression, not sale-probability classification. The large errors make it unsuitable for individual valuation deployment. Teammate and course permission are needed for redistributing the report.

## Files and reproduction
- [.gitignore](.gitignore)
- [README.md](README.md)
- [team_technical_report.ipynb](team_technical_report.ipynb)

Existing Zillow preparation and modeling repositories contain the underlying code/data; this is a proposed README and report cleanup.

## Provenance and disclosure
Boston University M.S. Data Science coursework. Portfolio presentation reorganized with AI assistance; original implementation and recorded analysis retained where available. Notebook-specific AI-use acknowledgments are preserved where present. Results checked against saved artifacts; notebooks not rerun end-to-end. Confirm sharing rights for coursework, course starter code, team work, and data before public distribution.

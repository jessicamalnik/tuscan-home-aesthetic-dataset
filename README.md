# Tuscan home aesthetic dataset

A transcript-derived dataset accompanying Jessica Malnik's documentary on the rise and fall of the Tuscan suburban home aesthetic in the United States.

Canonical research page: https://jessicamalnik.com/resources/tuscan-home-aesthetic/

Documentary: https://www.youtube.com/watch?v=TTOh8lLwXiY&t=34s

## What is included

- Structured entities and design elements.
- A searchable design-elements directory.
- A factual-claim source ledger.
- An outreach tracker template.
- JSON and CSV versions of the core dataset.

## Data status

This repository is a structured extraction from the documentary transcript, with revenue figures verified against SEC annual reports (FY2006).

Rows marked `Sourced - Documentary transcript` are drawn directly from the documentary. Rows marked `Verified - SEC annual report` have been cross-checked against public filings. Rows marked `Interpretive claim - Documentary` reflect the documentary's analytical conclusions and should be presented as such.

Note: The documentary references a Zillow listing comparison and Google Trends analysis. Those exports were not available for inclusion. The repository reflects only what could be sourced or verified.

## Repository structure

```text
/
├── README.md
├── LICENSE
├── METHODOLOGY.md
├── data/
│   ├── tuscan-suburbia-items.csv
│   ├── tuscan-suburbia-items.json
│   ├── design-elements-directory.csv
│   └── source-ledger.csv
└── outreach/
    └── outreach-tracker.csv
```

## Revenue note

The documentary estimated D.R. Horton's 2006 revenue at approximately $11 billion. The verified figure from their FY2006 10-K (fiscal year ended September 30, 2006) is $14.76 billion. The other three builders were within rounding distance of the documentary estimates.

## Citation

Please cite the canonical research page and link to this repository when reusing the dataset.

## Attribution

Created by Jessica Malnik. Documentary transcript supplied by the author.

## License

CC BY 4.0. See LICENSE.

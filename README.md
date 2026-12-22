# Grouped Case Study Overview

A lightweight browser dashboard for browsing grouped university case-study selections from a CSV dataset.

## Implementation

- `index.html`: the grouped overview page and table layout.
- `script.js`: fetches the CSV with Papa Parse and populates the data table.
- `style.css`: local style rules.
- `data/case_studies.csv`: source dataset.

## Run locally

The site uses JavaScript to load an adjacent CSV. Serve the directory over HTTP rather than opening the HTML file with a file URL:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000/`. Some client-side dependencies may load from CDNs and therefore require network access.

Use anonymized data when sharing or republishing an educational roster. This is a course utility, not an authenticated student-record system. The source and data schema were reviewed; browser behavior was not smoke-tested.

# Composio Toolkit Research Automation

## Overview

This project was completed as part of the Composio AI Product Ops Intern take-home assignment.

The objective was to research 100 applications and collect structured information including:

- Category
- Authentication method
- Self-serve vs. gated access
- API surface
- MCP availability
- Buildability verdict
- Evidence links

The final output is presented as an interactive HTML dashboard generated from a CSV dataset.

---

## Files

- `index.html` — Interactive dashboard
- `results.csv` — Research dataset for 100 applications

---

## How to Run

1. Clone the repository.
2. Open `index.html` in a browser, or serve the folder using a local web server if the page loads `results.csv` via JavaScript.

Example:

```bash
python -m http.server 8000
```

Then open:

```
http://localhost:8000
```

---

## Workflow

1. Research application documentation.
2. Extract structured metadata.
3. Store results in `results.csv`.
4. Perform manual verification for ambiguous cases.
5. Visualize findings in the HTML dashboard.

---

## Notes

This project combines AI-assisted research with manual verification for enterprise-specific and ambiguous integrations.
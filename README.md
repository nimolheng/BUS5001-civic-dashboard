# BUS5001 Civic Incident Dashboard

Source files and supporting artefacts for the BUS5001 Civic Incident Data Platform in Azure.

## Solution

The solution uses:

- Azure Blob Storage
- Azure Logic Apps
- Azure Storage Static Website
- HTML, CSS and vanilla JavaScript
- Chart.js

The Logic Apps workflow processes the incoming civic incident CSV, validates the records, calculates the required metrics and creates `dashboard-data.json`.

The public dashboard reads the prepared data from:

`./data/dashboard-data.json`

## Public Dashboard

https://stcivicincidents26.z44.web.core.windows.net/

## Repository Files

- `index.html` - static dashboard source code
- `architecture-diagram.png` - solution architecture diagram

## Privacy

The public dashboard only displays approved fields. `description`, `lat` and `lon` are excluded from the public recent-record output.

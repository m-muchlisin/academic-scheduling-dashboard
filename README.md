# Academic Scheduling & Operational Dashboard

**Operational Analytics · Workflow Automation · Web Application**

A daily academic information board designed for the Civil Engineering programme at Universitas Muhammadiyah Yogyakarta. The system combines a spreadsheet-based source, time-aware schedule logic and a web display.

[**View the live dashboard**](https://m-muchlisin.github.io/jadwal-kuliah/)

## Features

- Day selection and daily course schedule.
- Course status based on time in WIB (Asia/Jakarta).
- Room changes, cancellations, and academic announcements.
- Demo mode and Google Sheets / Apps Script integration.
- Full-screen display and automatic data refresh when connected.

## Architecture

```mermaid
flowchart LR
  A[Google Sheets] --> B[Apps Script JSON endpoint]
  B --> C[JavaScript processing]
  C --> D[HTML/CSS information display]
  D --> E[GitHub Pages]
```

## Data design

| Sheet | Purpose |
|---|---|
| Jadwal | Regular weekly course schedule with unique IDs |
| Perubahan | Date-specific changes by schedule ID |
| Kalender | Academic holidays and non-teaching periods |
| Semester | Active teaching dates |

## Tools

JavaScript · HTML · CSS · Google Sheets · Google Apps Script · GitHub Pages

## How to run / maintain

1. Open the public dashboard, which has a built-in demonstration mode.
2. For an authorized live dataset, prepare the four spreadsheet sheets as described in the original setup guide.
3. Create and deploy the Apps Script JSON endpoint using the dashboard's built-in setup instructions.
4. Set the endpoint in **Sumber data** on each display device. Only expose information authorized for public access.
5. Test changes, the active semester, and WIB time. A connected display refreshes data periodically.

- [Canonical source code](https://github.com/m-muchlisin/m-muchlisin.github.io/tree/main/jadwal-kuliah)
- [Complete setup and maintenance instructions](https://github.com/m-muchlisin/m-muchlisin.github.io/blob/main/jadwal-kuliah/README.md)

## Development notes

This is an AI-assisted application development project. The current running implementation is maintained in the canonical website repository above rather than duplicated here. This repository provides a recruiter-facing case study and links to the executable source. It does not contain a private spreadsheet or endpoint.

## Operational value

Centralizes updates and makes schedule information readily accessible to students and academic staff. Actual operational performance improvements have not been independently measured.

## Further information

- [Portfolio case studies](https://m-muchlisin.github.io/data-analyst/)
- [Muchlis Muchlisin, PhD](https://github.com/m-muchlisin)

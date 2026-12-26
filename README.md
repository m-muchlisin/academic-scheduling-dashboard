# Academic Scheduling & Operational Dashboard

**Operational Analytics · Workflow Automation · Web Application**

A daily academic information board designed for the Civil Engineering programme at Universitas Muhammadiyah Yogyakarta. The system combines a spreadsheet-based source, time-aware schedule logic and a web display.

[**Try the interactive portfolio demo**](https://m-muchlisin.github.io/jadwal-kuliah-demo/)

The public demo is completely isolated: synthetic schedule records, simulated date and time, no spreadsheet connection, no data-source settings, and no shared editing.

## Features

- Day selection and daily course schedule.
- Course status based on time in WIB (Asia/Jakarta).
- Room changes, cancellations, and academic announcements.
- Public demo with fixed example data and an adjustable simulated clock.
- Full-screen display.
- In the separate operational implementation: Google Sheets / Apps Script integration and automatic refresh when connected.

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

## Try the demo
1. Open the [portfolio demo](https://m-muchlisin.github.io/jadwal-kuliah-demo/).
2. Select a weekday to inspect sample classes.
3. Adjust the simulation time to see course status change, or reset the demo.
4. Try full-screen mode.

The demo reads only embedded, fictional schedule records. It does not expose a spreadsheet URL, read browser-stored operational settings, or call any spreadsheet API.

- [Demo source code](https://github.com/m-muchlisin/m-muchlisin.github.io/tree/main/jadwal-kuliah-demo)

## Operational access

The operational dashboard is maintained separately. Only authorized university administrators should have spreadsheet editing permission; a public demo visitor cannot change its shared data. Keep Google Sheets sharing restricted and grant editor access only to designated administrators. The operational spreadsheet and endpoint are not included in this repository.

## Development notes

This is an AI-assisted application development project. The demo is maintained in the website repository above instead of duplicating source. This repository provides a recruiter-facing case study and a link to the isolated demo. It does not contain a private spreadsheet or endpoint.

## Operational value

Centralizes updates and makes schedule information readily accessible to students and academic staff. Actual operational performance improvements have not been independently measured.

## Further information

- [Portfolio case studies](https://m-muchlisin.github.io/data-analyst/)
- [Muchlis Muchlisin, PhD](https://github.com/m-muchlisin)

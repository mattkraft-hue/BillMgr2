# BCBA Billing Tracker

A mobile-optimized web app for BCBA behavior analysts to track billing time with clients using Indiana's waiver system.

![iOS-style interface](https://img.shields.io/badge/style-iOS-007AFF) ![GitHub Pages](https://img.shields.io/badge/deploy-GitHub%20Pages-green)

## Features

- **Account Management** — Create account, sign in, password reset. All data is user-scoped.
- **Client Management** — Add clients with Medicaid ID, diagnosis, waiver type, authorization numbers, and monthly unit budgets.
- **Billing Records** — Log sessions with Indiana waiver service codes (97151–97158, H0031, H2014, H2019, T1024), auto-calculate units using the 8-minute rule.
- **Budget Tracking** — Visual progress bars showing monthly unit usage per client vs. authorized budget.
- **File Attachments** — Upload and store PDFs, images, and documents attached to each billing record.
- **Excel Import/Export** — Export monthly billing data and budget summaries to `.xlsx` files. Import records from Excel.
- **Full Data Backup** — Export/import complete JSON backups of all data.
- **Modern iOS Design** — Native iOS-style interface with blur effects, smooth animations, and mobile-optimized controls.

## Supported Indiana Waiver Codes

| Code | Service | Provider |
|------|---------|----------|
| 97151 | Behavior Identification Assessment | BCBA |
| 97152 | Behavior ID Support Assessment | Technician |
| 97153 | Adaptive Behavior Treatment Protocol | Technician |
| 97154 | Group Adaptive Behavior Treatment | Technician |
| 97155 | Adaptive Behavior Treatment w/ Protocol Modification | BCBA |
| 97156 | Family Adaptive Behavior Guidance | BCBA |
| 97157 | Multiple Family Group Guidance | BCBA |
| 97158 | Group Treatment w/ Protocol Modification | BCBA |
| H0031 | Mental Health Assessment | BCBA |
| H2014 | Skills Training & Development | Technician |
| H2019 | Therapeutic Behavioral Services | BCBA |
| T1024 | Service Plan Development | BCBA |

## Deploy to GitHub Pages

1. Create a new GitHub repository
2. Upload all files (`index.html`, `manifest.json`, `README.md`) to the repository root
3. Go to **Settings → Pages**
4. Under "Source", select **Deploy from a branch**
5. Choose the `main` branch and `/ (root)` folder
6. Click **Save**
7. Your app will be live at `https://yourusername.github.io/your-repo-name/`

## How Data Storage Works

This app stores all data locally in your browser using **IndexedDB**:

- **No server required** — Works entirely offline after first load
- **User-scoped** — Each account only sees their own data
- **Persistent** — Data survives browser restarts
- **Private** — No data leaves your device

> **Important:** Since data is stored in the browser, clearing browser data will erase app data. Use the **Export All Data (Backup)** feature in Settings regularly to create backups.

## Tech Stack

- Vanilla HTML/CSS/JavaScript (no build step required)
- IndexedDB for local data storage
- SheetJS (XLSX) for Excel import/export
- Web Crypto API for password hashing
- PWA manifest for home screen install

## License

MIT

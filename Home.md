# I Cheer TOR Wiki

**I Cheer TOR** is a civic-tech platform that tracks software procurement by the Bangkok Metropolitan Administration (BMA). It collects announcements from e-GP and BMA's egp2, has AI read each Terms of Reference (TOR), and summarises the scope, bidder qualifications, key dates and risk signals, so software companies can see which projects are still open and whether they qualify.

## Where to start

Read the **[System Overview](Overview)** first. It has the architecture, the overall use case diagram, the overall domain model, and a table of which feature uses which data.

Then read the feature pages. Every page follows the same structure: Purpose → Use cases → API → Sequence diagrams → Class diagram → Data (ER) → Rules → Findings.

| # | Feature | Summary |
|---|---|---|
| F1 | [Authentication & Roles](F1-Authentication-and-Roles) | Google OAuth, JWT, three-role model |
| F2 | [TOR Search & Detail](F2-TOR-Search-and-Detail) | Search, view, compare, download |
| F3 | [Data Ingestion](F3-Data-Ingestion) | Pull announcements from the e-GP RSS feed and egp2 |
| F4 | [AI Extraction](F4-AI-Extraction) | Gemini reads the TOR, numbers are validated, red flags computed |
| F5 | [Vendor Profile & Matching](F5-Vendor-Profile-and-Matching) | Company profile and eligibility check |
| F6 | [Bookmarks & Notifications](F6-Bookmarks-and-Notifications) | Bookmarks and alerts |
| F7 | [Data Quality Review](F7-Data-Quality-Review) | Correction reports, AI output review, source conflicts |
| F8 | [Admin & Monitoring](F8-Admin-and-Monitoring) | User management, audit log, pipeline health |
| F9 | [PDPA](F9-PDPA) | Consent, data export, account deletion |

## Quick start

```bash
# Backend
cd backend && npm install   # then create backend/.env following ENV_SETUP_GUIDE.md
npm run dev                 # http://localhost:3001

# Frontend (another terminal)
cd frontend && npm install && npm run dev   # http://localhost:3000

# Whole stack with Docker
docker compose up --build

# Data pipeline
docker compose --profile tools run --rm tools npm run rss -- --ingest
docker compose --profile tools run --rm tools npm run extract -- --limit=10
```

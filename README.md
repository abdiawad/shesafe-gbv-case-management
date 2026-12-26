# SheSafe — GBV Case Management System — Case Study

**Case management for a women's protection NGO in Dhoobley, Somalia**
Live in production: [shesafer.com](https://shesafer.com) · Built Aug–Sep 2026

> This repository is a **case study**. The system handles highly sensitive survivor data, so the source
> code is private and **no case data is shown anywhere** here. The only screenshot is the public sign-in page.

![Sign-in page](screenshots/sign-in.png)

## The problem

Gender-based violence (GBV) case work depends on trust. Case workers need to record intake, assess risk,
refer survivors to services and follow up — while making sure that only the right people ever see a case.
Paper files and shared spreadsheets put survivors at risk and make coordination between organisations hard.

## What I built

| Area | What it does |
|---|---|
| **Case intake and tracking** | Structured case records with automatic case numbers and status history |
| **Risk screening** | Risk assessment as part of intake, with escalation of high-risk cases to programme managers |
| **Referral service directory** | Directory of service providers, including the days each provider is available, used when referring a case |
| **Multi-organisation** | Several organisations on one system, each seeing only its own cases |
| **Roles** | Five roles, including case workers, supervisors, programme managers and administrators, each with its own access |
| **Reporting** | Programme reporting and CSV exports |
| **Concern reports** | Separate channel for reporting concerns |
| **Bilingual** | English and Somali interface |
| **Offline mode** | Installable web app with offline support for low-connectivity areas (per-organisation option) |

## Privacy and security by design

- **Database-enforced access** — PostgreSQL row-level security on every case table; an account can only
  read rows its role and organisation allow.
- **Data minimisation and retention** — rules for redacting personal information and purging closed cases
  after a retention period, with an approval flow for deletion requests.
- **Automatic sign-out** after 15 minutes of inactivity, with a warning first (works across browser tabs).
- **No self-service password reset** — a deliberate choice for a GBV setting: resets go through an administrator.
- **Safeguards against lock-out** — the system refuses to deactivate the last active administrator.
- **Privileged actions on the server only** — account management runs in a server-side function, so
  administrative keys never reach the browser.

## Architecture

```mermaid
flowchart LR
  CW[Case workers] --> APP
  PM[Programme managers] --> APP
  AD[Administrators] --> APP
  APP[Web app<br/>HTML · CSS · JavaScript<br/>offline-capable PWA] --> AUTH[Supabase Auth]
  APP --> DB[(PostgreSQL)]
  DB --- RLS[Row-level security<br/>per role and organisation]
  AD -->|create / deactivate accounts| FN[Edge function<br/>admin-users]
  FN --> AUTH
  DB --- RET[Retention and<br/>redaction jobs]
```

## Tech stack

`JavaScript` · `HTML/CSS` · `PostgreSQL (Supabase)` · `Row-level security` · `Supabase Edge Functions` · `Progressive Web App` · `i18n (EN/SO)`

## My role

Sole developer: requirements with the NGO, data model and migrations, security and privacy design,
user interface, deployment, go-live data cleanup and ongoing support.

---
Abdirahman Abdullahi Awad · [github.com/abdiawad](https://github.com/abdiawad) · Code available for review on request, subject to the client's consent.

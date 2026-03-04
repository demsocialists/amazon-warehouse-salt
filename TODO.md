# Amazon Warehouse Salt — Project TODO

System for rapidly detecting new Amazon warehouse job postings, notifying salts, and automating the application process. Built to undercut firms charging workers to be "first to apply."

---

## Reference Notes

Patterns gleaned from [an existing Amazon.jobs scraper](https://github.com/openfinesse/Amazon-Canada-Hiring) worth keeping in mind:

### Amazon.jobs URL Structure
- Listing search: `https://www.amazon.jobs/en/search?loc_query=...&country=...`
- Pagination via `&offset=N` (increments of 10)
- Individual job pages: `https://www.amazon.jobs/en/jobs/{job_id}/{slug}`

### DOM Selectors (as of early 2026, may change)
- Job cards on search results: `div.job-tile`
- Job link: `a[href*='/jobs/']`
- Title: `h3` inside card
- Location: `div.location-and-id` (pipe-delimited, location first)
- Posted date: `span.posting-date` (format: "Posted Month DD, YYYY")
- Detail page sections: `h2`/`h3` headers ("Description", "Basic Qualifications", "Preferred Qualifications") followed by sibling elements

### Deduplication Strategy
- SHA-256 hash of (description + qualifications + location) as a `content_hash`
- UPSERT on `job_id` — only flag as new when hash changes
- This prevents re-alerting on stale listings that reappear in pagination

### Selenium Setup
- Headless Chrome with `--headless=new`, `--no-sandbox`, `--disable-gpu`
- Pages need ~5s load wait (JS-rendered content)

---

## Architecture

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐     ┌──────────────┐
│   Scraper   │────▶│   Filter    │────▶│   Notifier  │────▶│  Auto-Apply  │
│  (2-5 min)  │     │ (warehouse  │     │ (Telegram / │     │  (Selenium)  │
│             │     │  + location)│     │  SMS / push)│     │              │
└─────────────┘     └─────────────┘     └─────────────┘     └──────────────┘
       │                                       │                    │
       └──────────── PostgreSQL / SQLite ──────┘────────────────────┘
```

---

## Phase 1 — Scraper + Notifications

- [ ] **Scraper core**: Selenium-based scraper for Amazon.jobs warehouse listings
  - High-frequency polling (every 2–5 minutes)
  - Filter by job category (warehouse, fulfillment, sortation) and location
  - Content hashing for dedup (borrow pattern above)
  - Store to DB with `first_seen_at` timestamp
- [ ] **Database schema**: Jobs table, users table, alerts table
  - Keep it simple — SQLite for local dev, Postgres for prod
  - Track job lifecycle: new → notified → applied → expired
- [ ] **Notification system**: Alert salts within seconds of a new posting
  - Telegram bot (lowest friction, free, supports groups)
  - SMS via Twilio as fallback
  - Include: job title, location, direct apply link
- [ ] **User registration**: Minimal — salts register with location preferences
  - Telegram chat ID + target city/region
  - No resume parsing, no ML matching — just location + job type filtering

## Phase 2 — Automated Application

- [ ] **Application flow analysis**: Reverse-engineer Amazon's warehouse application process
  - Map out the form fields, steps, and any anti-bot measures
  - Document whether it uses Amazon.jobs directly or redirects to a separate ATS
- [ ] **Profile storage**: Encrypted storage of applicant info
  - Name, contact, work authorization, availability, etc.
  - Encrypt at rest — this is PII
- [ ] **Auto-apply engine**: Selenium-based form submission
  - Pre-fill and submit applications on behalf of registered salts
  - Handle CAPTCHAs (may need human-in-the-loop fallback)
  - Retry logic for transient failures
- [ ] **Confirmation tracking**: Verify application was submitted
  - Screenshot/confirmation number capture
  - Notify the salt that their application went through

## Phase 3 — Hardening + Scale

- [ ] **Anti-detection**: Rotate user agents, proxy support, request throttling
- [ ] **Monitoring**: Alerting if the scraper breaks (DOM changes, blocks, etc.)
- [ ] **Multi-region support**: Easy config for different cities/countries
- [ ] **Admin dashboard**: Simple view of active jobs, registered salts, application status
- [ ] **CI/CD**: Automated deployment (Render, Railway, or self-hosted)

---

## Open Questions

- Does Amazon's warehouse application flow go through Amazon.jobs or a separate system (e.g., hiring events, MyJob portal)?
- What anti-bot protections exist on the application side?
- Legal considerations for automated job applications — research needed
- Should we support multiple employers beyond Amazon eventually?

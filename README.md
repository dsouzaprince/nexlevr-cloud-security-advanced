# KaveriShield — Nexlevr Cloud Security Advanced Track

This repository contains the complete deliverables for **Quest 1 (Hosting Plan for a Startup)** and **Quest 2 (Automatic Deploys and Backups)** for **KaveriShield**.

## Repository Contents

- `kaverishield_startup_hosting_plan.csv` — Spreadsheet-ready comparison of 3 costed infrastructure options across all 5 startup layers (USD & INR).
- `.github/workflows/deploy-and-backup.yml` — GitHub Actions CI/CD pipeline for GitHub Pages deployment, scheduled SHA-256 verified backups, and 6-hourly uptime alerting.
- `index.html` — Responsive, accessible Cloud Security Operations & Architecture Dashboard.
- `README.md` — End-to-end documentation for Quest 1 and Quest 2.

---

## Quest 1: Hosting Plan for a Startup

### Costed Infrastructure Options (Monthly)

| Option | Website & Frontend | Application Backend | Database | File Storage | Email | Total (USD / INR) | Ops Overhead |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Option A: Lean Managed PaaS + Object Storage (Recommended)** | Cloudflare Pages / GitHub Pages ($0–$20) | Render / Railway / Fly.io ($7–$25) | Supabase / Neon PostgreSQL ($0–$25) | Cloudflare R2 / Backblaze B2 ($0–$10) | Zoho Mail / Google Workspace + Resend ($6–$10) | **$13 – $90 / mo** (₹1,105 – ₹7,650) | **Low** (2–4 hrs/mo) |
| **Option B: Single/Dual Cloud VPS** | Nginx / Caddy on VPS + Cloudflare ($0–$5) | Hetzner / DigitalOcean VPS ($6–$18) | Self-hosted PostgreSQL / Managed add-on ($0–$15) | Local Block Volume + Offsite R2 Sync ($2–$5) | Zoho Mail + External SMTP Relay ($6) | **$14 – $44 / mo** (₹1,190 – ₹3,740) | **High** (10–20 hrs/mo) |
| **Option C: Full Cloud IaaS (AWS/GCP)** | AWS S3 + CloudFront ($5–$20) | AWS ECS Fargate / Cloud Run ($15–$50) | AWS RDS PostgreSQL ($15–$45) | AWS S3 + Versioning ($2–$10) | Amazon SES + Google Workspace ($6–$10) | **$33 – $130+ / mo** (₹2,805 – ₹11,050+) | **High** (15–30 hrs/mo) |

*(Conversion reference: 1 USD ≈ ₹85 INR. See `kaverishield_startup_hosting_plan.csv` for full layer-by-layer breakdown.)*

### Risk Matrix & Mitigations

| Risk Area | Impact | Likelihood | Mitigation |
| :--- | :--- | :--- | :--- |
| **Public Object Storage Leaks** | Critical | Medium | Enforce private buckets, pre-signed URLs, and account-wide public access blocks. |
| **Email Spoofing / Deliverability** | High | Medium | Configure SPF, DKIM, and DMARC (`p=quarantine`/`reject`), and isolate transactional domains. |
| **Database Exhaustion / Latency** | High | Medium | Enable PgBouncer connection pooling, host in `ap-south-1` (India), and run daily encrypted snapshots. |
| **Backup Corruption / Ransomware** | Critical | Low | Generate timestamped `.tar.gz` archives with SHA-256 checksums and immutable offsite retention. |
| **Cloud Bill Spikes / Egress** | Medium | Medium | Use zero-egress R2/B2 storage, set billing alarms, and avoid NAT Gateway overhead early on. |

### Recommendation
**Option A (Lean Managed PaaS + Object Storage)** is recommended for KaveriShield. It keeps monthly spend predictable ($13–$90/mo), minimizes operational overhead (2–4 hrs/mo) so engineers focus on product security, and provides built-in TLS, automated DB backups, and zero-egress object storage.

### Rollout Steps
1. **Domain & DNS:** Register domain and delegate DNS to Cloudflare with DNSSEC and strict SSL/TLS enabled.
2. **Email Security:** Provision Zoho Mail / Google Workspace + Resend; publish SPF, DKIM, and DMARC records.
3. **Storage & Database:** Create private R2/B2 buckets with versioning and provision Supabase/Neon PostgreSQL in `ap-south-1`.
4. **CI/CD & Frontend:** Deploy static/frontend assets via GitHub Pages / Cloudflare Pages and containerize the backend on Render/Fly.io.
5. **Monitoring & Backups:** Enable automated daily backups with SHA-256 verification and 6-hourly HTTP uptime alerts.

---

## Quest 2: Automatic Deploys and Backups

The workflow `.github/workflows/deploy-and-backup.yml` automates three core DevSecOps capabilities:

1. **Continuous Deployment to GitHub Pages (`deploy` job)**
   - **Trigger:** Every push to `main` (and manual `workflow_dispatch`).
   - **Pre-Deploy Checks:** Verifies `index.html` and `kaverishield_startup_hosting_plan.csv` exist, checks for basic HTML structure (`<!DOCTYPE html>`, `<title>`), and scans for accidental insecure `http://` links or hardcoded secret patterns.
   - **Publish:** Uses `actions/configure-pages`, `actions/upload-pages-artifact`, and `actions/deploy-pages` to publish the site cleanly over HTTPS.

2. **Scheduled Daily Backups with SHA-256 Verification (`backup` job)**
   - **Trigger:** Daily at `02:00 UTC` (`cron: '0 2 * * *'`) and `workflow_dispatch`.
   - **Archive & Verify:** Packages repository site/data files into a timestamped `kaverishield-backup-YYYYMMDD-HHMMSS.tar.gz`, computes its SHA-256 digest (`sha256sum`), and verifies the checksum (`sha256sum -c`) before upload.
   - **Retention:** Uploads both the `.tar.gz` archive and `.sha256` checksum file via `actions/upload-artifact` with a 30-day retention policy.

3. **Automated Uptime & Health-Check Alerting (`uptime-check` job)**
   - **Trigger:** Every 6 hours (`cron: '0 */6 * * *'`) and `workflow_dispatch`.
   - **Health Check:** Resolves the live GitHub Pages URL via the GitHub Pages API and verifies it returns HTTP `200`.
   - **Auto-Alerting:** If the site is unreachable or returns a non-200 status, the job automatically opens a labeled GitHub Issue (`uptime-alert`, `bug`) with the HTTP status code and timestamp so the team can respond immediately.

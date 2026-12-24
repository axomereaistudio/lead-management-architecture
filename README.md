# lead-management-architecture
Architecture breakdown of AXOMERE AI STUDIO's serverless lead pipeline: Turnstile, Cloudflare Workers, D1 backup + 15-min Cron retry, Resend dual emails, and Zoho CRM v8 OAuth 2.0
# Intelligent Lead Management System — Architecture Breakdown

> Live internal production lead pipeline powering [AXOMERE AI STUDIO](https://axomereaistudio.online/case-study-lead-system.html).

**Owner:** Shankol Ayyan  
**Website:** [https://axomereaistudio.online](https://axomereaistudio.online)  
**WhatsApp:** [+92 340 131 3333](https://wa.me/923401313333)  
**Email:** [axomereaistudio@gmail.com](mailto:axomereaistudio@gmail.com)

---

## Pipeline Flow

1. **Website Enquiry Form (`axomereaistudio.online`)**  
   Lightweight HTML/CSS/JS form collecting name, email, company, industry, requested service, challenge, and privacy consent—with a hidden honeypot field.
2. **Cloudflare Turnstile Verification**  
   Issues a single-use browser token validated server-side for success, authorized hostname, and expected action before any downstream step runs.
3. **Cloudflare Worker Edge API**  
   Enforces strict CORS allow-listing, payload byte caps, per-isolate IP rate limiting (`HTTP 429`), field validation, and HTML escaping.
4. **Cloudflare D1 Backup & Retry Queue**  
   Stores validated enquiries in a serverless SQLite database (D1) so temporary CRM outages never drop a lead. A scheduled **15-minute Cron Trigger** automatically retries unsynced records. Inactive backup records auto-purge after 12 months.
5. **Dual Transactional Emails (Resend)**  
   - **Internal alert:** HTML + plain-text lead brief sent to the studio inbox with `Reply-To` set to the prospect.
   - **Customer acknowledgement:** Branded confirmation email with a daily SHA-256 `Idempotency-Key` to prevent duplicate sends.
6. **Zoho CRM v8 (OAuth 2.0)**  
   Creates the lead record with an explicit `New Lead` status inside a 10-stage sales pipeline, using cached OAuth tokens with automatic refresh retry.

---

## Security & Reliability Highlights
- Zero API keys or secrets exposed in browser code (encrypted runtime secrets only)
- Strict Content Security Policy (CSP), HSTS, `X-Frame-Options: DENY`, and `nosniff` headers
- Isolated error handling with HTTP timeouts and safe logging
- Client-side honeypot + server-side Turnstile verification

---

## Tech Stack
- **Edge & Hosting:** Cloudflare Pages · Cloudflare Workers · Cloudflare D1 · Cron Triggers
- **Security:** Cloudflare Turnstile · Strict CSP & CORS
- **Email & CRM:** Resend (SPF/DKIM/DMARC) · Zoho CRM v8 (OAuth 2.0)
- **Frontend:** HTML5 · CSS3 · Vanilla JavaScript

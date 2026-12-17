# One to One — bilingual company website and CMS

One to One is an independent field-trial company for Egypt's vegetable-seed market. This is the website I built for it and the content system behind it: a public site in English and Arabic, and a private dashboard where the team edits every section, image, statistic and contact channel itself.

- Live site: https://www.oneto-one.com
- Case study: https://www.fares-dev.tech/work/one-to-one-cms

## Who it is for

The company works with international seed companies, local agents and R&D centres: it plans, runs and reports on vegetable-seed field trials rather than selling seed. Its audience reads in English or Arabic, and its content — services, market figures, partners, team — changes between seasons, not between releases. So the site had to be credible to a foreign buyer on a phone, correct in both directions, and editable by the people who own the content.

## What the site does

- A single scrolling homepage built from 16 editable sections, from the hero, services and the problem it solves through to partners, clients, market data, team, contact and footer.
- A dedicated market page and a values page beyond the homepage.
- A language switch that turns the whole site between English and Arabic, including right-to-left layout.
- A contact form whose submissions are stored in the dashboard, emailed to the team and pushed to a Telegram chat.
- A dashboard at `/dashboard` with one editor per section, an image manager, the message inbox and site settings.

## How it is built

Two independent Node applications in one repository, each with its own `package.json`:

| Layer | What it is |
| --- | --- |
| Front end | Next.js 16 (App Router), React 19, Tailwind CSS 4, Framer Motion |
| API | Node.js with Express 4, ES modules |
| Database | MongoDB through Mongoose 8 — Atlas or self-hosted, connected by `MONGO_URI` |
| Auth | A single admin account and an HTTP-only JWT cookie; no registration |
| Images | Uploaded to the API's own disk and served from there; no image CDN |
| Email | Nodemailer over SMTP, configurable from the dashboard |
| Notifications | A Telegram bot with a validated webhook, also configured from the dashboard |
| Deployment | Two Docker containers from a compose file, behind nginx with TLS on a VPS |

The public pages and the dashboard are one Next.js app, and it calls the API under `/api`. The API keeps one content document per section, holding the English and Arabic value of every field plus that section's images, and one settings document for the brand, contact details, social links, logos and notification credentials.

## The parts I would point at

**One content model, two languages.** Nothing is duplicated per language. Each field stores an English and an Arabic value; the language switch sets the document's language and direction, and each component reads the value that matches. One layout, one page to edit, two languages.

**Secrets the dashboard can set and never show again.** SMTP and Telegram credentials entered in Settings are encrypted at rest with AES-256-GCM before they are stored, and the API hands them back only as "saved". The dashboard shows an empty field reading "saved — leave blank to keep". The key is derived from `JWT_SECRET`, so rotating it invalidates the stored secrets instead of leaving them readable.

**A rebrand is a settings save.** Primary and accent colours are written into CSS variables at runtime from the settings document, so changing the palette or the logo needs no build and no deploy.

**Uploads that survive a deploy.** Images live on the API's disk, mounted as a named Docker volume, so recreating the containers does not wipe them. That is also why the API runs on a persistent host rather than serverless.

**A deployment that starts in order.** Both services carry Docker healthchecks, and the front end waits for the API to report healthy before it starts, so a cold boot does not serve a site whose API is still connecting to Mongo.

**Handover built in.** The repository carries a written wiring audit (`docs/HARDCODED-VS-DASHBOARD-AUDIT.md`) that lists, field by field, which settings the public site actually reads and which are still hardcoded, with a severity for each. It also documents the white-label path for standing the same system up for another company: new environment variables, new seed content, deploy.

## Running it locally

You need Node 18 or newer, npm, and a MongoDB connection string.

```
cp backend/.env.example backend/.env      # MONGO_URI, JWT_SECRET, ADMIN_EMAIL, ADMIN_PASSWORD
echo "NEXT_PUBLIC_API_URL=http://localhost:5000/api" > frontend/.env.local
npm install --prefix backend && npm install --prefix frontend
npm run seed --prefix backend
npm run dev
```

Then sign in at http://localhost:3000/dashboard/login. The environment variables, the Docker setup and the VPS deployment steps are documented in the repository's own README.

## Scope and deliberate limits

The system was built for one company with one editor, and that shows:

- A single admin account, with no user roles and no registration flow.
- No automated test suite in either project.
- Rate limiting and the admin cache live in memory, which suits one container and would need a shared store behind several.
- CSRF protection is an Origin check rather than a token scheme, and the session is a seven-day JWT with no revocation list.

## The code

The source is public: https://github.com/fares12358/one-to-one-project — the site and the dashboard live in that one repository.

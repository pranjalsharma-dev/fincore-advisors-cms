
# FinCore Advisors — Setup & Deployment Guide

This guide explains how to configure, run, test, and deploy
the FinCore Advisors website and its Google Sheets-powered
Content Management System (CMS).

The public website and `/admin` dashboard share a single
React/Vite deployment. Backend API endpoints run as
Vercel serverless functions.

Google Sheets credentials remain server-side and are
never exposed to the browser.

---

## 1. Prerequisites

Before setting up the project, ensure you have:

- Node.js 22.12 or later
- npm
- Git
- Google Cloud account
- Google Sheets spreadsheet
- Cloudflare account
- Vercel account (for production deployment)

---

## 2. Installation

Clone the repository:

```bash
git clone https://github.com/pranjalsharma-dev/fincore-advisors-cms.git
```

Navigate to the project directory:

```bash
cd fincore-advisors-cms
```

Install dependencies:

```bash
npm ci
```

Create a local environment configuration file.

For Linux or macOS:

```bash
cp .env.example .env.local
```

For Windows PowerShell:

```powershell
Copy-Item .env.example .env.local
```

Configure the environment variables before using
authentication, content management, or enquiry submission.

---

## 3. Environment Variables

| Variable | Description |
|---|---|
| `GOOGLE_SHEET_ID` | Google Sheets spreadsheet ID |
| `GOOGLE_SERVICE_ACCOUNT_EMAIL` | Service account email |
| `GOOGLE_PRIVATE_KEY` | Service account private key |
| `GOOGLE_CLIENT_ID` | Google OAuth web client ID |
| `ADMIN_EMAILS` | Comma-separated administrator emails |
| `SESSION_SECRET` | Random session-signing secret |
| `APP_ORIGIN` | Application origin |
| `TURNSTILE_SITE_KEY` | Cloudflare Turnstile public site key |
| `TURNSTILE_SECRET_KEY` | Cloudflare Turnstile private key |

Example configuration:

```env
GOOGLE_SHEET_ID=
GOOGLE_SERVICE_ACCOUNT_EMAIL=
GOOGLE_PRIVATE_KEY=

GOOGLE_CLIENT_ID=
ADMIN_EMAILS=

SESSION_SECRET=
APP_ORIGIN=http://localhost:5173

TURNSTILE_SITE_KEY=
TURNSTILE_SECRET_KEY=
```

### Security Guidelines

- Never commit `.env.local` or private credentials.
- Keep service account JSON keys outside the repository.
- Do not prefix private variables with `VITE_`.
- Use separate configurations for development and production.
- Use HTTPS in production.
- Rotate exposed credentials immediately.

---

## 4. Google Sheets Integration

### Configure Google Cloud

1. Visit https://console.cloud.google.com/
2. Create or select a Google Cloud project.
3. Enable the Google Sheets API.
4. Create a service account.
5. Generate a JSON key for the service account.
6. Store the downloaded key securely outside the repository.

The service account does not require project-wide Owner
or Editor permissions.

### Configure the Spreadsheet

1. Create a dedicated Google Sheet.
2. Copy its spreadsheet ID into `GOOGLE_SHEET_ID`.
3. Open the spreadsheet sharing settings.
4. Share the spreadsheet with the service account email.
5. Grant the service account Editor access.

Do not publish the spreadsheet publicly.

### Configure Credentials

Copy the following values from the service account JSON:

- `client_email` into `GOOGLE_SERVICE_ACCOUNT_EMAIL`
- `private_key` into `GOOGLE_PRIVATE_KEY`

Actual multiline private keys and keys containing
literal `\n` sequences are supported.

The spreadsheet connection must be tested after
configuration. A spreadsheet URL alone does not
provide authentication.

---

## 5. Google Administrator Authentication

The admin dashboard uses Google Identity Services
for administrator authentication.

### Configure OAuth

1. Open Google Cloud Console.
2. Configure the OAuth consent and branding screen.
3. Create an OAuth client ID.
4. Select Web application as the application type.
5. Add the authorized JavaScript origins.

Development origin:

```text
http://localhost:5173
```

Production origin:

```text
https://your-project.vercel.app
```

Replace the production example with your actual
deployment URL.

Origins must not include trailing paths.

This integration uses Google Identity Services ID tokens
and does not require a client secret or redirect handler.

If the OAuth application is in testing mode, add the
administrator account as a test user.

### Configure Administrator Access

Set the following environment variables:

```env
GOOGLE_CLIENT_ID=your-google-client-id
ADMIN_EMAILS=admin@example.com
APP_ORIGIN=http://localhost:5173
```

Multiple administrators can be configured using
comma-separated email addresses.

Only Google-verified email addresses included in the
administrator allowlist can create admin sessions.

### Generate a Session Secret

Run:

```bash
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
```

Store the generated value privately in `SESSION_SECRET`.

### Session Security

Administrator sessions use:

- Signed HttpOnly cookies
- SameSite=Strict cookies
- Secure cookies over HTTPS
- Eight-hour session expiration
- Administrator email allowlisting
- Same-origin request validation

Removing an email from `ADMIN_EMAILS` removes that
administrator's access.

Rotating `SESSION_SECRET` invalidates existing sessions.

---

## 6. Cloudflare Turnstile Configuration

Public enquiry forms use Cloudflare Turnstile
for spam and bot protection.

1. Visit https://dash.cloudflare.com/
2. Navigate to Turnstile.
3. Create a new widget.
4. Configure the application's allowed hostnames.
5. Copy the site key and secret key.

Set the environment variables:

```env
TURNSTILE_SITE_KEY=your-site-key
TURNSTILE_SECRET_KEY=your-secret-key
```

Enquiry forms submit through:

```text
/api/enquiries
```

The backend validates:

- Required form fields
- Explicit contact consent
- Same-origin JSON requests
- Turnstile verification tokens
- Matching hostnames

Enquiry submission remains unavailable when the
required Turnstile configuration is missing.

Do not use Turnstile test keys in production.

---

## 7. Running Locally

Start the development server:

```bash
npm run dev
```

Alternatively, expose the development server to
your local network:

```bash
npm run dev -- --host 0.0.0.0
```

Open the public website:

```text
http://localhost:5173
```

Open the administrator dashboard:

```text
http://localhost:5173/admin
```

Use the exact origin configured in `APP_ORIGIN`
for authentication and write operations.

Restart the development server after changing
environment variables.

Vite serves the backend API handlers through
local development middleware.

The frontend-only `npm run preview` command does
not execute those API handlers.

### Unconfigured Mode

When Google credentials are not configured:

- Public pages display starter content.
- Administrator operations require valid configuration.
- There is no authentication bypass or default password.

When Google services become unavailable, public pages
report a loading failure and display previously loaded
content or starter content.

The administrator dashboard reports connection and
save failures rather than displaying false success states.

---

## 8. Initialize the Content Management System

After configuring Google Sheets and authentication:

1. Open `/admin`.
2. Sign in with an authorized Google account.
3. Select Initialize Google Sheet.

The initialization process creates:

- `Content` spreadsheet tab
- `Enquiries` spreadsheet tab
- Six service categories
- 36 financial services
- Six sample articles
- Three draft pages
- Business configuration settings

Existing records are not overwritten during
re-initialization.

---

## 9. Administrator Dashboard

### Site Settings

Manage:

- Business information
- Contact details
- Homepage title

### Services

Administrators can manage:

- Service categories
- Individual services
- Required documents
- Service inclusions
- Frequently asked questions
- Optional HTML content

Save the corresponding category to persist changes.

### Articles

Administrators can:

- Create and edit articles
- Preview HTML content
- Save articles as drafts
- Publish articles

Published articles are available at:

```text
/blogs/<slug>
```

### Pages

Manage existing pages such as:

- About
- Privacy Policy
- Terms and Conditions

Additional published pages are accessible at:

```text
/pages/<slug>
```

Additional page links must be added to the relevant
website content manually.

### Enquiries

View successfully submitted customer enquiries
through the protected administrator dashboard.

Enquiry information is not exposed through
public content endpoints.

### CMS Scope

The dashboard manages supported content fields.

Decorative layouts, animations, static testimonials,
and other unexposed design elements remain in
React components.

The application is a content management system,
not a drag-and-drop website builder.

---

## 10. Content Security and Synchronization

HTML content is sanitized on both the server
and the client before rendering.

Supported content includes:

- Headings and paragraphs
- Lists
- Tables
- Links
- HTTPS images

Unsupported content includes:

- Arbitrary JavaScript
- Script elements
- Inline event handlers
- Embedded forms
- Unsafe links

Images must be hosted externally and referenced
using HTTPS URLs.

The application does not upload image files
directly to Google Sheets.

### Content Synchronization

- Server-side content cache: 20 seconds
- Public browser refresh interval: 30 seconds
- Published changes generally appear within one minute
- Successful admin saves update the editor immediately

---

## 11. Data Storage Architecture

Google Sheets acts as the application's lightweight
content and enquiry storage layer.

### Content Tab

| Column | Purpose |
|---|---|
| A | Content type |
| B | Record ID |
| C | Serialized JSON content |
| D | Updated timestamp |
| E | Editor email |

Content uses an append-only storage model.

The latest row for a content type and record ID
represents its current state.

Deleted records are represented using tombstones.

### Enquiries Tab

| Column | Purpose |
|---|---|
| A | Enquiry ID |
| B | Submission timestamp |
| C | Serialized enquiry data |

Google Sheets writes use RAW input mode to prevent
submitted content from being evaluated as formulas.

Do not rename the required tabs or manually modify
their stored JSON records.

### Storage Limitations

This architecture is intended for small content-driven
websites with limited administrative concurrency.

Current limitations include:

- Last-write-wins concurrent editing
- No transactional conflict resolution
- Growing append-only content history
- Google Sheets API quotas
- Spreadsheet cell size restrictions
- Maximum serialized content record of 45,000 characters
- Serverless hosting usage limits

Periodically back up and archive historical data while
retaining the latest record and deletion tombstones.

For larger workloads, consider migrating to a
dedicated database.

---

## 12. Testing and Validation

### Code Quality

Run ESLint:

```bash
npm run lint
```

### Backend and API Tests

```bash
npm test
```

The API test suite covers:

- Authentication and session cookies
- Administrator allowlisting
- Content initialization
- Draft and published content filtering
- HTML sanitization
- Service updates
- Request validation
- Enquiry privacy
- Backend write failures

External Google and Turnstile responses are mocked
during automated API testing.

### Production Build

```bash
npm run build
```

The generated frontend build is stored in:

```text
dist/
```

### End-to-End Tests

```bash
npm run test:e2e
```

Playwright tests cover public website routes
and administrator editing workflows using
controlled API responses.

The existing Playwright configuration defaults
to `/usr/bin/chromium`.

For Windows or another operating system, configure
`CHROMIUM_PATH` to an installed Chromium-compatible
browser executable.

Windows PowerShell example:

```powershell
$env:CHROMIUM_PATH = "C:\path\to\chrome.exe"
npm run test:e2e
```

Replace the example path with your actual browser path.

Automated tests do not replace live integration testing
with Google Sheets, Google authentication, Turnstile,
and Vercel.

---

## 13. Deploying to Vercel

### Import the Repository

1. Visit https://vercel.com/new
2. Connect your GitHub account.
3. Import the `fincore-advisors-cms` repository.
4. Select the project root as the root directory.

### Build Configuration

| Setting | Value |
|---|---|
| Framework Preset | Vite |
| Install Command | `npm ci` |
| Build Command | `npm run build` |
| Output Directory | `dist` |
| Node.js Version | 22.12+ compatible version |

The repository includes routing and deployment
configuration in `vercel.json`.

### Environment Configuration

Navigate to:

Vercel Dashboard > Project > Settings > Environment Variables

Add all required environment variables privately.

Set the production application origin:

```env
APP_ORIGIN=https://your-project.vercel.app
```

Use the actual deployed HTTPS origin.

Do not use localhost as the production origin.

Update the Google authorized JavaScript origins
and Cloudflare Turnstile hostnames accordingly.

Redeploy the application after updating
environment variables.

### Custom Domain

When configuring a custom domain:

1. Add the domain to the Vercel project.
2. Configure DNS as instructed by Vercel.
3. Update `APP_ORIGIN`.
4. Update Google authorized origins.
5. Update Cloudflare Turnstile hostnames.
6. Update social and structured metadata in `index.html`.
7. Redeploy and verify the application.

The public website and administrator dashboard
share the same deployment domain.

---

## 14. Production Verification Checklist

Before considering the deployment ready:

- [ ] Public website loads successfully
- [ ] Responsive layouts work on mobile and desktop
- [ ] Google authentication works
- [ ] Unauthorized users cannot access protected APIs
- [ ] Google Sheets connection is successful
- [ ] Content initialization completes successfully
- [ ] Service updates persist correctly
- [ ] Published articles appear on the public website
- [ ] Draft articles remain private
- [ ] Enquiry submission works
- [ ] Turnstile rejects invalid verification tokens
- [ ] Enquiries appear in the protected dashboard
- [ ] No private credentials are exposed
- [ ] Lint checks pass
- [ ] API tests pass
- [ ] Production build succeeds
- [ ] End-to-end tests pass

---

## 15. External Services

The application integrates with:

- Google Sheets API
- Google Identity Services
- Google OAuth services
- Cloudflare Turnstile
- Google Fonts
- Unsplash
- Vercel serverless functions

Required server-side service domains include:

```text
sheets.googleapis.com
oauth2.googleapis.com
www.googleapis.com
challenges.cloudflare.com
```

Package installation requires access to the npm registry.

Keep TLS verification and package integrity
checks enabled.

---

## 16. Troubleshooting

| Issue | Recommended Action |
|---|---|
| Google Sheets access denied | Verify service account permissions |
| Google sign-in fails | Check OAuth client ID and authorized origins |
| Administrator access denied | Verify the ADMIN_EMAILS allowlist |
| Session validation fails | Check SESSION_SECRET and APP_ORIGIN |
| Enquiry submission fails | Verify Turnstile keys and hostnames |
| Content changes are delayed | Allow time for cache refresh |
| Playwright cannot launch | Configure CHROMIUM_PATH |
| Environment changes not applied | Restart Vite or redeploy on Vercel |
| Production API unavailable | Verify Vercel routing and configuration |

---

## Developer

**Pranjal Sharma**

Technical Operations Analyst | Computer Science Graduate

- GitHub: https://github.com/pranjalsharma-dev
- LinkedIn: https://www.linkedin.com/in/pranjal-sharma-6ba4a8242

---

For the project overview, features, technology stack,
and architecture, refer to [README.md](README.md).


# FinCore Advisors

A financial services website built with React and Vite, featuring an integrated admin dashboard, Google Sheets-based content management, Google authentication and serverless APIs.

**Live Demo:** [fincore-advisors-cms.vercel.app](https://fincore-advisors-cms.vercel.app)

![React](https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB)
![Vite](https://img.shields.io/badge/Vite-646CFF?logo=vite&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![Node.js](https://img.shields.io/badge/Node.js-339933?logo=node.js&logoColor=white)
![Google Sheets](https://img.shields.io/badge/Google_Sheets-34A853?logo=googlesheets&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?logo=vercel&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?logo=playwright&logoColor=white)

## About the Project


FinCore Advisors is a full-stack web application designed for financial advisory and professional service businesses. The project combines a public-facing website with a content management system that allows administrators to update services, articles, website pages and business information without changing the source code.

Instead of using a traditional database, the application uses Google Sheets to store content and customer enquiries. The backend runs on Vercel serverless functions, which handle authentication, content management, request validation and external API integrations.

## Features

### Public Website
- Responsive design for desktop and mobile devices
- Financial service categories and detailed service pages
- Dynamic blogs, articles and FAQs
- Business information and contact pages
- Customer enquiry forms with spam protection
- Automatic content refresh and starter content fallback

### Admin Dashboard
- Google sign-in with administrator email allowlisting
- Manage service categories, services and FAQs
- Create, edit and publish articles
- Manage draft and published pages
- Update business information and contact details
- View customer enquiries
- Initialize and manage Google Sheets content
- HTML content editing and preview

### Security
- Server-side Google identity verification
- Signed HttpOnly session cookies with eight-hour expiration
- Same-origin request validation
- Server-side and client-side HTML sanitization
- Cloudflare Turnstile verification for enquiry forms
- Protected administrative endpoints
- Private credentials stored in server environment variables

## Tech Stack

| Category | Technology |
| --- | --- |
| Frontend | React, JavaScript, HTML, CSS |
| Build Tool | Vite |
| Backend | Node.js, Vercel Serverless Functions |
| Data Storage | Google Sheets API |
| Authentication | Google Identity Services |
| Spam Protection | Cloudflare Turnstile |
| Testing | Node.js Test Runner, Playwright |
| Code Quality | ESLint |
| Deployment | Vercel |
| Version Control | Git, GitHub |

## Architecture

```mermaid
flowchart TD
    A[Website Visitors] --> B[React Website]
    C[Administrators] --> D[Admin Dashboard]
    D --> E[Google Authentication]
    E --> F[Vercel Serverless APIs]
    B --> F
    D --> F
    F --> G[(Google Sheets)]
    F --> H[Cloudflare Turnstile]
    G --> I[Website Content]
    G --> J[Customer Enquiries]
```

The frontend communicates with serverless API endpoints to retrieve and update content. Google Sheets credentials remain on the server, and administrative operations require an authenticated session. Public enquiry submissions are validated using Cloudflare Turnstile before being stored.

## Getting Started

### Prerequisites

- Node.js 22.12 or later
- npm
- Git
- Google Cloud account
- Google Sheets spreadsheet
- Cloudflare account

### Installation

Clone the repository and install the dependencies:

```bash
git clone https://github.com/pranjalsharma-dev/fincore-advisors-cms.git
cd fincore-advisors-cms
npm ci
```

Create a `.env.local` file using `.env.example` as a template, provided a local configuration does not already exist.

Configure the following environment variables:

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

Refer to [SETUP.md](SETUP.md) for detailed instructions on configuring Google Sheets, authentication and Cloudflare Turnstile. Never commit private credentials or `.env.local` to the repository.

Start the development server:

```bash
npm run dev
```

- Website: http://localhost:5173
- Admin dashboard: http://localhost:5173/admin

Without Google configuration, the public website displays starter content while administrative editing remains unavailable.

## Project Structure

```text
fincore-advisors-cms/
├── api/                    # Serverless API endpoints
├── server/                 # Backend logic and authentication
├── src/                    # React frontend
├── public/                 # Static assets
├── tests/                  # API tests
├── e2e/                    # Playwright browser tests
├── .env.example            # Environment variable template
├── .gitignore
├── package.json
├── package-lock.json
├── vite.config.js
├── vercel.json
├── playwright.config.js
├── eslint.config.js
├── index.html
├── SETUP.md
└── README.md
```

## Content Management

Administrators can manage website content through the `/admin` dashboard. Changes are stored in Google Sheets and reflected on the public website without requiring a new deployment.

The spreadsheet contains two main tabs:

- **Content:** Stores services, articles, pages, business settings and content history.
- **Enquiries:** Stores customer enquiry records and submission timestamps.

Content follows an append-only storage model where the latest record represents the current state. Deleted records are represented using tombstones. Spreadsheet writes use RAW input mode to prevent submitted values from being interpreted as formulas.

## Testing

The project includes API tests and Playwright end-to-end tests covering authentication, content management, request validation, HTML sanitization, enquiry privacy and error handling.

```bash
npm run lint
npm test
npm run build
npm run test:e2e
```

External Google and Turnstile responses are mocked during API testing. Browser tests use controlled API responses to validate public routes and admin workflows. Live integration testing is still required before production use.

See [SETUP.md](SETUP.md) for Playwright browser configuration.

## Deployment

The project is configured for deployment on Vercel using the included `vercel.json` file.

| Setting | Value |
| --- | --- |
| Framework | Vite |
| Install Command | `npm ci` |
| Build Command | `npm run build` |
| Output Directory | `dist` |

Import the repository into Vercel, configure the environment variables, update the Google authorized origins and Turnstile hostnames, and deploy the application.

Detailed deployment instructions are available in [SETUP.md](SETUP.md).

## Design Decisions

Google Sheets was chosen as a lightweight storage solution for a small business website. Using serverless functions reduces infrastructure maintenance, while Google authentication removes the need to maintain a separate password database.

This approach is suitable for smaller content-driven websites. Larger workloads may require a dedicated database, better concurrent editing support and more advanced access controls.

## Future Improvements

- Role-based access control
- Dedicated database integration
- Media upload and management
- Content revision and restoration
- Enquiry analytics and reporting
- CI/CD pipeline
- Expanded accessibility and performance testing

## Author

**Pranjal Sharma**

Technical Operations Analyst | Computer Science Graduate

[GitHub](https://github.com/pranjalsharma-dev) · [LinkedIn](https://www.linkedin.com/in/pranjal-sharma-6ba4a8242)

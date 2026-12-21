# Orbi

“I want to fly from Cairo to Rome next Friday and come back on Sunday.”

That's the idea behind Orbi. Type the trip in one go, it asks about anything missing and looks up flights through Duffel. You can save the search and track price drops too.

Checkout uses Stripe in test mode. You won't get a real ticket here.

## What's in the app

- **Search:** conversational input, structured trip parameters, clarification, Duffel search and normalized offers.
- **Checkout:** offer selection, passenger details, Stripe payment intents, webhooks and booking-state handling.
- **Accounts:** authentication, profiles, recovery and multi-factor authentication support.
- **Price alerts:** tracked searches, price-drop checks and notification adapters.
- **Tests:** unit/API tests under `src/__tests__` and browser scenarios under `e2e`.

Here's [what still needs work](docs/product-quality/README.md).

## Technology

| Layer | Implementation |
| --- | --- |
| Application | Next.js 16, React 19, TypeScript |
| Data | PostgreSQL, Prisma |
| Authentication | Auth.js / NextAuth |
| Flight search | Duffel |
| Search interpretation | OpenAI-compatible client configured for Zhipu |
| Checkout | Stripe |
| Testing | Vitest, Testing Library, Playwright |
| Optional services | Upstash Redis, Resend, Twilio, Sentry |

## Local setup

Prerequisites: Node.js 22, npm, a dedicated PostgreSQL development database, and your own development provider accounts for external integrations.

```sh
git clone https://github.com/youssefsaiid21-a11y/orbi.git
cd orbi
cp .env.example .env
# Edit .env with your local database URL and development settings.
npm ci
npx prisma migrate deploy
npm run dev
```

Open <http://localhost:3000>. Generate an authentication secret with `openssl rand -base64 32`. See `.env.example` for other settings. Migrations affect the configured database; use a dedicated local database.

Use sandbox/test credentials for flight and payment development. A sandbox is an external service, not an offline mock. Do not use live booking credentials during a code review.

## Validation

```sh
npm run lint
npx tsc --noEmit
npm test
npm run build
```

For browser tests, configure an appropriate test environment, run `npx playwright install chromium`, then `npm run test:e2e`. Integration/smoke tests may contact external services when credentials are supplied; keep those separate from an offline review.

## Repository map

```text
src/app/          Pages and API routes
src/components/   Search, offers, checkout and account UI
src/lib/          Provider adapters and shared services
src/__tests__/    Unit and API tests
prisma/          PostgreSQL schema and migrations
e2e/             Browser scenarios
docs/            Architecture and product-quality notes
scripts/         Local administration and integration checks
```

## Further reading

- [Architecture](docs/ARCHITECTURE.md)
- [Security](SECURITY.md)
- [Contributing](CONTRIBUTING.md)
- [Known product-quality work](docs/product-quality/README.md)

Live credentials, personal data and local databases do not belong in Git. Third-party assets and services retain their respective licensing and terms.

# Keyhold

API

_Buy and sell property directly, with the money held in escrow until the deal closes._

Keyhold is a peer-to-peer property marketplace. This repository is the NestJS backend: it owns listings, buyer and seller connections, offers and deal milestones, Stripe-funded escrow, identity verification, disputes and the admin tooling behind them. It serves a REST API under `/api`, publishes an OpenAPI document that the [Keyhold web app](https://github.com/Hckerson/keyhold-web) generates its request types from, and stores everything in PostgreSQL through Prisma.

## Features

- Property listings with images, saved properties, saved searches and nearby lookup
- Buyer and seller connections, messaging with attachments, and viewings (in person, virtual or open house)
- Offers with counter-offers, contingencies and per-deal milestones with document upload
- Escrow funded through Stripe, with release and refund, plus a Stripe webhook for transactions
- Identity verification (KYC) via uploaded identity documents and phone verification
- Disputes with evidence, user flags, suspensions, reviews and an audit log
- Concierge tiers, services and requests for sellers who want assisted deals
- Email, SMS and bridged voice contact through SMTP and Twilio, Google Calendar sync, notifications and a double opt-in newsletter
- Email and password auth plus Google and Facebook sign-in, issuing RS256 JWTs in a session cookie

## Stack

- NestJS 11, TypeScript, Express
- PostgreSQL with Prisma 7 (`@prisma/adapter-pg`)
- Passport JWT with RS256 keys, bcrypt
- Swagger (`@nestjs/swagger`) for the OpenAPI document and docs UI
- class-validator, class-transformer and Zod for validation
- Stripe, Cloudinary, Twilio, Nodemailer, PDFKit
- Helmet, `@nestjs/throttler` for rate limiting, Sentry for error reporting
- Jest and Supertest for tests

## Getting started

Prerequisites: Node 22.x, pnpm 10, and PostgreSQL (or the local Prisma Postgres from `pnpm db:dev`).

```bash
pnpm install                 # also runs prisma generate
cp .env.example .env         # then fill in the values below
pnpm keys:generate           # RS256 key pair for JWT_PRIVATE_KEY / JWT_PUBLIC_KEY
pnpm db:migrate              # apply migrations
pnpm db:seed                 # optional seed data
pnpm start:dev
```

The API listens on port 5000 by default with every route under `/api`, so the health check is [localhost:5000/api/health](http://localhost:5000/api/health) and the Swagger UI is [localhost:5000/api/docs](http://localhost:5000/api/docs).

Deployment (Heroku with the `Procfile` and `app.json`, plus a Dockerfile) is covered in [docs/DEPLOYMENT.md](docs/DEPLOYMENT.md).

## Environment

| Variable                     | Purpose                                                                   |
| ---------------------------- | ------------------------------------------------------------------------- |
| `DATABASE_URL`               | PostgreSQL connection string                                              |
| `JWT_PRIVATE_KEY`            | Base64 RS256 private PEM that signs tokens                                |
| `JWT_PUBLIC_KEY`             | Base64 RS256 public PEM; the web app holds this one too                   |
| `JWT_EXPIRATION`             | Access token lifetime                                                     |
| `STRIPE_API_KEY`             | Stripe secret key                                                         |
| `STRIPE_WEBHOOK_SECRET`      | Signing secret for the Stripe webhook                                     |
| `SMTP_HOST`                  | SMTP host for outbound email                                              |
| `SMTP_PORT`                  | SMTP port                                                                 |
| `SMTP_USER`                  | SMTP user                                                                 |
| `SMTP_PASSWORD`              | SMTP password or provider API key                                         |
| `EMAIL_FROM`                 | Sender address on a verified domain                                       |
| `CLOUDINARY_CLOUD_NAME`      | Cloudinary account for images and documents                               |
| `CLOUDINARY_API_KEY`         | Cloudinary API key                                                        |
| `CLOUDINARY_API_SECRET`      | Cloudinary API secret                                                     |
| `TWILIO_ACCOUNT_SID`         | Twilio account for SMS and bridged calls                                  |
| `TWILIO_AUTH_TOKEN`          | Twilio auth token                                                         |
| `TWILIO_FROM_NUMBER`         | Number Twilio sends and calls from                                        |
| `TWILIO_STATUS_CALLBACK_URL` | Public URL of the Twilio voice-status webhook                             |
| `SENTRY_DSN`                 | Sentry DSN; errors report only while set                                  |
| `SENTRY_TRACES_SAMPLE_RATE`  | Sentry trace sample rate                                                  |
| `PORT`                       | Port the API listens on                                                   |
| `TRUST_PROXY_HOPS`           | Number of proxies in front of the API, so rate limits key on the real IP  |
| `NODE_ENV`                   | Runtime environment; production enables stricter credential checks       |
| `FRONTEND_URL`               | Web app origin, used for the CORS allow-list                              |
| `COOKIE_DOMAIN`              | Parent domain for the session cookie when web and API are on subdomains   |
| `API_PUBLIC_URL`             | Public API base including `/api`, used to build OAuth redirect URIs       |
| `GOOGLE_CLIENT_ID`           | Google sign-in and Calendar client ID                                     |
| `GOOGLE_CLIENT_SECRET`       | Google client secret                                                      |
| `FACEBOOK_APP_ID`            | Facebook sign-in app ID                                                   |
| `FACEBOOK_APP_SECRET`        | Facebook app secret                                                       |
| `TOKEN_ENCRYPTION_KEY`       | 32-byte base64 key that encrypts stored Google Calendar refresh tokens    |

## Scripts

| Script                         | What it does                                                      |
| ------------------------------ | ----------------------------------------------------------------- |
| `pnpm start:dev`               | Start in watch mode (`start:debug` adds the debugger)             |
| `pnpm build`                   | Generate the Prisma client and build to `dist/`                   |
| `pnpm start:prod`              | Run the built server                                              |
| `pnpm lint`                    | ESLint with autofix over `src`, `test`, `prisma` and `scripts`    |
| `pnpm type-check`              | TypeScript check with no emit                                     |
| `pnpm format`                  | Prettier over the repo                                            |
| `pnpm test`                    | Unit tests (`test:watch`, `test:cov` for watch and coverage)      |
| `pnpm test:e2e`                | End-to-end tests                                                  |
| `pnpm openapi`                 | Build and write `openapi.json` for the web app's contract         |
| `pnpm keys:generate`           | Generate the RS256 JWT key pair                                   |
| `pnpm db:dev`                  | Start a local Prisma Postgres (`db:dev:start`, `:stop`, `:status`) |
| `pnpm db:migrate`              | Create and apply migrations in development                        |
| `pnpm db:deploy`               | Apply pending migrations (`db:status` to inspect)                 |
| `pnpm db:seed`                 | Seed the database (`db:reseed` resets first)                      |
| `pnpm db:setup`                | Apply migrations and reseed from scratch                          |
| `pnpm db:purge`                | Delete data, keeping a short list of accounts                                                 |
| `pnpm db:backfill-coordinates` | Backfill property coordinates                                     |
| `pnpm db:backup`               | Back up the database (`db:restore` to restore)                    |

## Related

- [keyhold-web](https://github.com/Hckerson/keyhold-web): Next.js frontend

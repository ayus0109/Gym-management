# Forma · Gym management

Forma helps gym owners see whose membership expires this week, follow up on unpaid dues, and issue receipts. Each owner manages one gym. Members appear in the gym’s records and don’t need accounts.

**[Open Forma on Vercel](https://gym-management-delta-ecru.vercel.app/)** · [Run locally](#run-locally) · [Architecture](#architecture) · [Deployment](#deployment)

The hosted app requires Vercel access. Once inside, choose **Explore demo** to open IronPeak Fitness Studio with sample data. Select **View sample renewals** to see which members need a follow-up.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/dashboard-dark.png">
  <img src="docs/dashboard.png" alt="Forma demo dashboard showing active members, upcoming renewals, monthly revenue in rupees, and recent payments">
</picture>

## At the front desk

| Workspace | What you can do |
| --- | --- |
| Overview | Check active memberships, upcoming expiries, overdue renewals, and revenue for the month. |
| Members | Import a CSV, search the roster, review a member’s history, or archive a record. |
| Membership plans | Set prices and durations. Existing memberships retain the terms recorded at signup. |
| Renewals | Filter by expiry date and prepare a personalized WhatsApp reminder. |
| Payments | Record cash, UPI, or bank transfers, review outstanding dues, and issue receipts. |

## Run locally

Use Node.js 22.12+ with npm and PostgreSQL 14+. The commands below assume PostgreSQL is running and `createdb` is on your path.

```sh
git clone https://github.com/ayus0109/Gym-management.git
cd Gym-management
npm ci
createdb forma
node -e "console.log(require('node:crypto').randomBytes(32).toString('base64'))"
```

Copy `.env.example` to `.env` and paste the generated key into `CREDENTIALS_ENCRYPTION_KEY`. Set both `DATABASE_URL` and `DATABASE_URL_UNPOOLED` to your local `forma` database using your PostgreSQL credentials. See [the environment template](.env.example) for the expected format.

```sh
npm run db:generate
npm run db:deploy
npm run dev
```

Open [localhost:5173](http://localhost:5173) and select **Create workspace** or **Explore demo**. Vite forwards `/api` requests to Express on port 4000. Check the [local database connection](http://localhost:4000/api/health/db) if sign-in fails.

For a sample account backed by PostgreSQL, set `DEMO_OWNER_EMAIL` and `DEMO_OWNER_PASSWORD` in `.env`, then run `npm run db:seed`. The development seed creates Northstar Fitness with four plans, a member, and a cash payment. Running it again resets that owner’s password to the configured value.

## Architecture

| Component | Implementation |
| --- | --- |
| [Web app](src/features) | React and TypeScript with Vite. The dashboard supports light and dark themes. |
| [HTTP API](server/src/routes.ts) | Express validates input with Zod and scopes gym records to the authenticated owner. |
| [Database](prisma/schema.prisma) | Prisma and PostgreSQL store gym records, membership terms, payments, and notifications. |
| [Reminder worker](server/src/worker.ts) | A separate Node.js process checks for due notifications every minute. |

The [domain logic](server/src/domain.ts) counts the start date as the first membership day and stores INR amounts in integer paise. The [authentication layer](server/src/security.ts) uses revocable sessions with HTTP-only cookies. Provider secrets are encrypted with AES-256-GCM.

### Tests and builds

```sh
npm test
npm run build
```

The [domain tests](server/src/domain.test.ts) cover expiry dates, reminder timing, phone numbers, and money conversion. To include the [gym isolation test](server/src/tenant.integration.test.ts), apply the committed migrations to a disposable PostgreSQL database with `test` in its name. Export its connection string as `TEST_DATABASE_URL` in your shell before running `npm test`. The test creates records for two gyms and checks that one owner cannot access the other’s data.

Use `npm run db:migrate` when developing schema changes. Use `npm run db:deploy` to apply existing migrations to a new database.

## Deployment

The [Vercel configuration](vercel.json) forwards `/api/*` to the Express service on Render. The [Render Blueprint](render.yaml) builds the app and applies committed migrations before startup. The live service uses **Neon PostgreSQL**.

For your own deployment, point the Vercel rewrite at your API, set `WEB_ORIGIN` to your frontend’s HTTPS origin, and supply these values through your hosting provider’s environment settings.

| Variable | Purpose |
| --- | --- |
| `DATABASE_URL` | Pooled Neon connection for application queries |
| `DATABASE_URL_UNPOOLED` | Direct Neon connection for Prisma migrations |
| `CREDENTIALS_ENCRYPTION_KEY` | Stable, base64-encoded 32-byte key shared by the API and worker |

Keep the key private and retain it across deployments so existing credentials can still be decrypted. Use `/api/health` to check the API process and `/api/health/db` to check database connectivity.

### Optional integrations

The Blueprint runs the web service only. For scheduled reminders, deploy `npm run start:worker` separately after building and configure both [providers](server/src/providers.ts) for the gym.

- **Razorpay** requires a gym’s key ID, key secret, and webhook secret. Subscribe `/api/webhooks/razorpay` to `payment_link.paid`. The API verifies signatures and deduplicates events before recording a renewal. Use test credentials during development.
- **WhatsApp Business Cloud API** requires a Meta access token, phone number ID, template language, and an approved template. The four body parameters are member name, gym name, expiry date, and payment URL, in that order. Set `WHATSAPP_GRAPH_API_VERSION` for the worker. Reminders are scheduled for 10 AM in Asia/Kolkata two days before expiry.

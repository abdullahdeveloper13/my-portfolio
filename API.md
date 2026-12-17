# Portfolio API

All responses use `{ success, data }` on success and `{ success: false, error: { code, message } }` on failure.

| Endpoint | Method | Purpose | Auth |
|---|---|---|---|
| `/api/health` | GET | API and database health | No |
| `/api/projects` | GET | Featured projects ordered for the public site | No |
| `/api/technologies` | GET | Technology toolkit | No |
| `/api/experience` | GET | Experience timeline | No |
| `/api/contact` | POST | Validate and persist a contact message; optionally notify via Resend | No, rate limited |
| `/api/admin/login` | POST | Create signed HTTP-only admin session. Body: `{ email, password }` | No |
| `/api/admin/logout` | POST | Clear admin session | Session |
| `/api/admin/stats` | GET | Database counts for the dashboard | Session |

`POST /api/contact` expects `name`, `email`, `subject`, and `message`. Validation is defined in `lib/validation.ts`; credentials and database details never enter the browser.

The contact endpoint requires a reachable PostgreSQL database configured with `DATABASE_URL` and the Prisma migrations applied. For Supabase on an IPv4-only environment, use the transaction pooler URL (port `6543`, with `pgbouncer=true`) for `DATABASE_URL`, and the session pooler URL (port `5432`) for `DIRECT_URL`. The direct database URL can be used for `DIRECT_URL` where IPv6 connectivity is available. For a local setup, copy `.env.example` to `.env`, configure both URLs, then run `npx prisma migrate deploy`. Without a database connection, the endpoint responds with `503`; server logs record the failure type. Resend notifications are optional and require `RESEND_API_KEY`.

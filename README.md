
# Flow Rhythm Insight

>A lightweight period & cycle tracker with insights, built with React + Vite and using Supabase for auth and storage.

## Table of contents

- [Project overview](#project-overview)
- [Features](#features)
- [Tech stack](#tech-stack)
- [Getting started (local)](#getting-started-local)
  - [Prerequisites](#prerequisites)
  - [Environment variables](#environment-variables)
  - [Install & run](#install--run)
- [Database & migrations](#database--migrations)
- [How auth & analytics work](#how-auth--analytics-work)
- [Inspecting user signup / login data (Supabase)](#inspecting-user-signup--login-data-supabase)
- [Recommended improvements / next steps](#recommended-improvements--next-steps)
- [Contributing](#contributing)
- [License](#license)

## Project overview

Flow Rhythm Insight is a client-first period tracking application that stores user data in Supabase and renders personalized analytics in the browser (charts, cycle predictions, mood distribution). The app is intended as a wellness companion and is not medical advice.

## Features

- User sign-up / sign-in (Supabase Auth)
- Track daily period entries (flow, mood, symptoms)
- Automatic cycle detection and cycle summaries
- Insights dashboard with charts (cycle trends, mood distribution, period length variation)
- Doctor appointment primitives and basic health-related tables (part of DB schema)

## Tech stack

- Frontend: Vite, React, TypeScript
- Styling: Tailwind CSS, shadcn (Radix) primitives
- Charts: Recharts
- Auth & DB: Supabase (Postgres + Auth + PostgREST)
- State & data: React + Context API; react-query is available for caching patterns
- Notifications: Sonner
- Build & tooling: Vite, ESLint, PostCSS

See `package.json` for exact dependency versions.

## Getting started (local)

### Prerequisites

- Node.js (v18+ recommended)
- npm or yarn
- A Supabase project (free tier is fine)

### Environment variables

Create a `.env` file at the project root (do NOT commit secrets). The client uses the public (anon) key for normal runtime operations. Example variables to set in your environment:

```bash
# Supabase public client credentials (used in browser)
VITE_SUPABASE_URL=https://your-project-ref.supabase.co
VITE_SUPABASE_ANON_KEY=eyJ...anon...

# (Only for server-side admin scripts) - keep private
SUPABASE_SERVICE_ROLE_KEY=eyJ...service_role...   # NEVER commit
```

Notes:
- In this repository `src/integrations/supabase/client.ts` currently contains a hard-coded URL and anon key. For production, replace that with environment variables and avoid committing keys.
- Client-side code must only use the anon/public key. Service role keys must live on the server only.

### Install & run

Install dependencies:

```bash
npm install
# or
# yarn
```

Run the dev server:

```bash
npm run dev
```

Build for production:

```bash
npm run build
```

Preview built app:

```bash
npm run preview
```

## Database & migrations

Database schema & SQL migrations are in the `supabase/migrations/` folder. This project expects a Supabase project with tables such as `periods`, `cycles`, `profiles`, `predictions`, `appointments`, etc. A generated types file is included at `src/integrations/supabase/types.ts` to provide typed client usage.

If you manage the DB via the Supabase CLI, you can apply migrations from your local machine using the Supabase CLI (see Supabase docs).

## How auth & analytics work

- Authentication: `src/contexts/AuthContext.tsx` uses `@supabase/supabase-js` to sign up, sign in, and listen for auth state changes. Sessions persist in localStorage.
- Period & cycle data: `src/contexts/PeriodContext.tsx` loads `periods` and `cycles` rows for the authenticated user from Supabase and performs client-side processing (cycle detection, averages, fertility estimates). It also writes/syncs cycles back to the `cycles` table.
- Dashboards: `src/components/InsightsAnalytics.tsx` consumes the `PeriodContext` and prepares arrays for Recharts (area, bar, pie). Charts are rendered with `recharts` and wrapped with `ResponsiveContainer`.

Design note: all analytics are computed client-side per user. For cross-user or heavy aggregations, consider adding SQL views, materialized views, or server-side endpoints.

## Inspecting user signup / login data (Supabase)

There are three recommended ways to inspect authentication data:

1. Supabase Dashboard (UI)
   - Go to your project at https://app.supabase.com → Authentication → Users to view registered users, emails, and timestamps.
   - Use the Authentication logs to view sign-in activity if available in your plan.

2. SQL Editor (in Supabase Dashboard)
   - Example: list auth users

```sql
SELECT id, email, aud, role, created_at, last_sign_in_at
FROM auth.users
ORDER BY created_at DESC
LIMIT 200;
```

3. Server-side admin script / Edge Function (recommended for admin UIs)
   - Use the Supabase service role key (server-only) to call admin endpoints or run SQL. NEVER expose the service role key to the browser.

Node example (server-side):

```js
import { createClient } from '@supabase/supabase-js';

const supabase = createClient(process.env.VITE_SUPABASE_URL, process.env.SUPABASE_SERVICE_ROLE_KEY);

async function listUsers() {
  const { data, error } = await supabase.auth.admin.listUsers();
  if (error) throw error;
  console.log(data);
}

listUsers();
```

## Recharts integration (how dashboards get data)

- Charts are implemented in `src/components/InsightsAnalytics.tsx` using `recharts` components: `AreaChart`, `PieChart`, `BarChart`, wrapped with `ResponsiveContainer`.
- Data comes from `usePeriodData()` (the `PeriodContext`) as arrays of objects. Each chart expects an array of objects with specific keys (e.g. `{ date: 'Oct 10', length: 28 }` for area chart, or `{ name: 'Happy', value: 5, color: '#10B981' }` for the pie chart).
- The component prepares and maps the context data into chart-friendly arrays and then renders charts with `dataKey` props to reference object keys.

## Recommended improvements / next steps

- Move heavy aggregations to SQL views or server-side endpoints (Edge Functions) for better performance and cross-user analytics.
- Add an admin-only secure UI (server-proxied) to view/export users and activity logs.
- Improve chart performance by memoizing data transforms (useMemo) and adding custom tooltip / accessibility attributes.
- Add unit tests for data transformation functions (cycle detection, mood counting).

## Contributing

Contributions and improvements are welcome. Please open an issue or PR explaining the change. For sensitive infra items (keys, migrations) coordinate carefully — do not commit secrets.

## License

MIT — see `LICENSE` (or add one) for full terms.

---

If you'd like, I can:
- Add a small `README` section describing deployment to Vercel/Netlify with env examples.
- Add a secure admin route + UI for listing users (server function + React page) behind role check.

Open an issue or ask me to implement one of the above.

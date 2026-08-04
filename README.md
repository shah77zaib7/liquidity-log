# Liquidity Log

A personal trading journal for tracking liquidity-grab setups — trades, screenshots, P&L charts, discipline scoring, and a position size calculator. Installable as a PWA.

## Stack

- **Vite + React 18 + TypeScript** (strict mode)
- **Supabase** — Postgres, Auth (Google OAuth), Storage, Edge Functions
- **Oracle** — a Claude-powered assistant that answers questions using your own trade history (backend deployed; frontend chat UI not yet wired in — see `supabase/functions/oracle`)

## Getting started

```bash
npm install
cp .env.example .env   # already contains real, safe-to-share values — see note below
npm run dev
```

```bash
npm run build      # type-checks (tsc -b) then builds to dist/
npm run typecheck  # type-check only, no build
npm run preview    # serve the production build locally
```

## Project structure

```
src/
├── main.tsx                 — entry point
├── App.tsx                  — root composition, no business logic
├── types.ts                 — shared domain types
├── constants.ts              — pairs, options, colours, checklist text
├── styles.ts                 — shared glass-morphism style objects
├── index.css                 — theme variables (light/dark), resets
├── lib/supabase.ts           — Supabase client singleton
├── hooks/
│   ├── useAuth.ts            — session lifecycle, sign-out, migration trigger
│   ├── useTrades.ts          — all trade CRUD + screenshot storage logic
│   ├── useTradeStats.ts      — derived stats (win rate, P&L, discipline score)
│   ├── useTheme.ts           — dark mode state + persistence
│   └── useToast.ts           — toast notification state
├── utils/
│   ├── trades.ts              — calcRR, fromDB mapping, colour helpers
│   └── migration.ts           — one-time localStorage → Supabase migration
└── components/
    ├── auth/                  — LoginScreen, SplashScreen
    ├── dashboard/              — Dashboard + its charts
    ├── trades/                 — NewTradeForm, TradeHistory, TradeItem
    ├── calculator/             — Calculator
    ├── ui/                     — Field, GlassCard, Toast, BackgroundOrbs
    ├── Header.tsx
    └── BottomNav.tsx

supabase/
├── migrations/                — full schema history, in order
└── functions/oracle/          — Edge Function powering the Oracle AI assistant
```

All business logic (data fetching, mutations, derived stats) lives in `hooks/`. Components are presentational and receive data via props — nothing reaches into Supabase directly except the hooks.

## Setting up your own Supabase instance

1. Create a Supabase project, then run the migrations in `supabase/migrations/` in order.
2. Enable Google as an Auth provider (Authentication → Providers).
3. Add your deployed URL to Authentication → URL Configuration → Redirect URLs.
4. Deploy the Oracle function: `supabase functions deploy oracle`.
5. Set its secret: `supabase secrets set ANTHROPIC_API_KEY=sk-ant-...`.
6. Update `.env` with your own project's URL/anon key.

## Security notes

- `VITE_SUPABASE_ANON_KEY` is the **anon/publishable key** — meant to be public. Security is enforced by Row Level Security, not by hiding this key.
- The Anthropic API key is **never** in this repo — it exists only as a Supabase Edge Function secret.
- Every table has RLS enabled — each user can only ever read/write their own rows.

## Known items

- `npm audit` reports one moderate advisory in `esbuild` (bundled inside Vite's dev server) — it only affects `vite dev` on a machine with untrusted local network access, not the production build. Fixing it requires a Vite major-version bump; left as-is pending a deliberate, tested upgrade.
- Oracle's chat UI is not yet built — the backend (Edge Function + DB schema) is live and functional, but there's no `src/components/oracle/` yet. Planned as the next milestone.

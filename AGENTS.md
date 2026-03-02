# AGENTS.md

## Cursor Cloud specific instructions

### Project overview

CleanConnect is a React 18 + TypeScript + Vite single-page application for a professional cleaning services marketplace. It uses Supabase (hosted) for auth/database and optionally OpenAI for AI-powered cleaning estimates. See `package.json` for available scripts (`dev`, `build`, `lint`, `preview`).

### Running the dev server

```
npm run dev
```

Starts on port 5173 by default. Use `--host 0.0.0.0` to expose on all interfaces.

### Environment variables

A `.env` file is required at the project root with:
- `VITE_SUPABASE_URL` – Supabase project URL (required; app will error without it)
- `VITE_SUPABASE_ANON_KEY` – Supabase anonymous key (required)
- `VITE_OPENAI_API_KEY` – OpenAI API key (optional; the booking estimation flow gracefully falls back to defaults without it)

If real Supabase/OpenAI credentials are not available, placeholder values allow the UI to render and all non-backend-dependent pages to function (Home, Services, About, Contact).

### Key caveats

- The repository ships **without** `tailwind.config.js`, `vite.config.ts`, or `tsconfig.json`. Vite and TypeScript work with defaults, but Tailwind requires a `tailwind.config.js` with `content` paths to generate utility classes. One was created during setup; if it is missing, create it with content paths `["./index.html", "./src/**/*.{js,ts,jsx,tsx}"]`.
- ESLint reports ~54 pre-existing errors (unused vars, `no-explicit-any`). These are in the existing codebase, not introduced by setup.
- The `postcss.config.js` uses the ESM `export default` syntax. If you see PostCSS errors, ensure Node >= 18.
- No automated test framework is configured (no Jest/Vitest). `npm run lint` is the only automated check.
- Auth and data features require a real Supabase project. Without it, pages that call Supabase will show errors or empty states, but the UI shell still renders.

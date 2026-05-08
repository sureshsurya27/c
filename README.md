# Chem Assess Pro

Professional chemical certification assessment workflow — React 19 + TanStack Router + Tailwind v4.

## Stack
- Vite 7 + TypeScript
- TanStack Router (file-based, in `src/routes/`)
- Tailwind v4 + Radix UI / shadcn-style components
- Zustand for state, React Query for async, react-hook-form + zod for forms
- jsPDF, xlsx, recharts for reports/exports

## Develop locally
```bash
npm install
npm run dev
```

## Build
```bash
npm run build      # outputs to dist/
npm run preview    # serves the build
```

## Live demo
Pushing to `main` triggers `.github/workflows/deploy.yml`, which builds with the right
base path and publishes the static `dist/` to **GitHub Pages**.

After the first push:
1. Go to repo **Settings → Pages**
2. Set **Source** to **GitHub Actions**
3. The workflow will publish to `https://<your-username>.github.io/<repo-name>/`

## Routes
`/`, `/login`, `/dashboard`, `/calculation`, `/checklist`, `/loa`, `/onsite`, `/report`, `/sds`

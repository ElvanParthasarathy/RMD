# RMD Portal (Unofficial Monorepo)

Full-stack NPM workspaces monorepo containing a React + Vite frontend (`client/`) and an Express + Cheerio scraper/API backend (`server/`).

Live deployment: https://rmd-rho.vercel.app

## Workspaces

- `client/`: React SPA with React Query, Framer Motion, and Lucide icons (`ThemeContext`, `Header`, `Navbar`, `BrochureModal`, ECE department data)
- `server/`: Express API with cached scrapers (`home`, `ece`, `notices`) powered by Axios & Cheerio

## Scripts

```bash
npm install
npm run dev         # Runs client and server concurrently
npm run dev:client  # Runs Vite client only
npm run dev:server  # Runs Express backend only
npm run build       # Builds workspaces
```

## License

Licensed under the [Apache License 2.0](LICENSE) (see [NOTICE](NOTICE) for required attribution) — Copyright (c) 2026 Elvan Parthasarathy.

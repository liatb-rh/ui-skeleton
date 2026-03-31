# Skeleton UI

PatternFly 6 + React 18 starter modeled after the flightctl-ui layout: npm workspaces, a webpack standalone app, optional `@skeleton/ui-kit` shared code, i18next locales, and a small Go dev proxy.

## Prerequisites

- Node.js 20+
- Go 1.22+

## Install

```bash
cd skeleton
npm install
```

## Development

Runs the Go proxy on port **3001** (default) and webpack-dev-server on **9000**. The dev server proxies `/api/*` to the proxy so the browser can call same-origin `/api/health` and `/api/version`.

```bash
npm run dev
```

Open `http://localhost:9000`.

Run the isolated UX sandbox app:

```bash
npm run dev:demo
```

Open `http://localhost:9001`.

## Production build

```bash
npm run build
npm run build:demo
```

Output: `apps/standalone/dist/` and `apps/demo/dist/`.

## Environment

| Variable | Default | Purpose |
|----------|---------|---------|
| `API_PORT` | `3001` | Port for the Go proxy |
| `DEV_PROXY_TARGET` | `http://localhost:3001` | Webpack devServer proxy target for `/api` |
| `BACKEND_URL` | _(empty)_ | If set, `/api/upstream/*` on the proxy reverse-proxies to this base URL |
| `CORS_ALLOWED_ORIGINS` | `http://localhost:9000` | Comma-separated allowed origins for the proxy |

## Layout

- `apps/standalone` — SPA shell (masthead, sidebar, react-router, sample pages, API status card).
- `apps/demo` — isolated UX playground app for designers and rapid prototypes.
- `libs/ui-kit` — shared helpers (`ErrorBoundary`, `useDocumentTitle`, `APP_TITLE`, `useTranslation` re-export).
- `libs/i18n/locales` — English strings (copied into the webpack output as `/locales/...`).
- `proxy` — Go HTTP server: `/api/health`, `/api/version`, optional `/api/upstream`.

Rename `@skeleton/*` packages and `APP_TITLE` when you fork this into a product.

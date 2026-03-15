# AGENTS.md

## Cursor Cloud specific instructions

### Project overview

Cloud Mail is a self-hosted email service built on the Cloudflare platform. It consists of two sub-projects:

| Sub-project | Path | Role | Dev port |
|---|---|---|---|
| `mail-worker` | `/workspace/mail-worker` | Backend (Cloudflare Worker, Hono, Drizzle ORM) | 8787 |
| `mail-vue` | `/workspace/mail-vue` | Frontend (Vue 3, Element Plus, Vite) | 3001 |

### Running services

1. **Backend**: `cd mail-worker && pnpm dev` — runs `wrangler dev` with local D1/KV emulation on port 8787.
2. **Frontend**: `cd mail-vue && pnpm dev` — runs Vite dev server on port 3001, proxies `/api` to `http://127.0.0.1:8787/api`.

Start the backend before the frontend. The `mail-worker/dist` directory must exist for wrangler to start (it serves static assets from there); create an empty `index.html` if needed: `mkdir -p mail-worker/dist && touch mail-worker/dist/index.html`.

### Database initialization

After starting the backend, initialize the database by calling:
```
curl http://127.0.0.1:8787/api/init/<jwt_secret>
```
The `jwt_secret` value is in `mail-worker/wrangler-dev.toml` under `[vars]`. This only needs to be done once per local database (data persists in `.wrangler/` directory).

### Non-obvious caveats

- **No ESLint or lint scripts** are configured in either sub-project.
- **Vitest config** in `mail-worker/vitest.config.js` references a non-existent `wrangler.jsonc` — the test file `test/index.spec.js` is a boilerplate template and does not test the actual application.
- **pnpm build scripts**: Both `package.json` files include `pnpm.onlyBuiltDependencies` to allow `esbuild`, `workerd`, `sharp`, `@parcel/watcher`, and `vue-demi` to run their postinstall scripts. Without this, `wrangler dev` and `vite` will not work.
- **Registration**: Default settings have registration open (`register=0`) and CAPTCHA disabled (`register_verify=1`). Allowed email domains are configured in `wrangler-dev.toml` (`domain` var).
- **Frontend build output** goes to `mail-worker/dist/` (configured via `.env.release` `VITE_OUT_DIR`).
- The `NODE_ENV=dev` warning from Vite is cosmetic and does not affect functionality.

### Build

- **Frontend**: `cd mail-vue && pnpm run build` — builds to `mail-worker/dist/`.
- **Backend deploy bundle**: `cd mail-worker && pnpm deploy` (not needed for local dev).

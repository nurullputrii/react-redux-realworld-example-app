# AGENTS.md

## Cursor Cloud specific instructions

This repo is the RealWorld "Conduit" example: a single **create-react-app** frontend
(`react-scripts@1.1.1`, React 16) that talks to a hosted REST API. There is no backend in
this repo and no database.

### Node version (important)
- `react-scripts@1.1.1` (webpack 3 era) does **not** run on the VM's default Node 22 — it hits
  `ERR_OSSL_EVP_UNSUPPORTED`/webpack hashing errors. Use **Node 10** (`v10.24.1`, installed via nvm).
- The nvm `default` alias is set to `10.24.1`, and `~/.bashrc` sources nvm, so a login shell
  (`bash -l`, and tmux terminals started with `bash -l`) already gets Node 10. Verify with `node -v`.
- If a non-login shell picks up `/exec-daemon/node` (Node 22) instead, select Node 10 explicitly:
  `source ~/.nvm/nvm.sh && nvm use 10` (or prepend `~/.nvm/versions/node/v10.24.1/bin` to `PATH`).
- The startup update script installs deps with `npm install --no-audit --no-fund --no-package-lock`
  (the repo intentionally has no lockfile; `--no-package-lock` keeps the tree clean).

### Commands (run under Node 10)
- Dev server: `npm start` — serves on **port 4100** (`BROWSER=none` to avoid launch attempts).
  Uses browser history, so routes are real paths (`/register`, `/editor`, `/article/<slug>`),
  **not** hash routes despite older README `/#/...` notation.
- Tests: `CI=true npm test` — Jest via react-scripts. The repo currently ships **no test files**.
- Lint: there is no separate lint script; ESLint runs automatically during `npm start`/`npm run build`.
- Production build: `npm run build` (outputs to `build/`, gitignored).

### Backend API (needed for login / articles / comments)
- `src/agent.js` hardcodes `API_ROOT = https://conduit.productionready.io/api`, which now
  redirects to `https://api.realworld.io/api` — **both are down** (Cloudflare 530 / error 1016).
- A working public RealWorld backend is **`https://api.realworld.show/api`** (its CORS allows
  `http://localhost:4100`). To exercise auth/CRUD end-to-end, temporarily point `API_ROOT` there,
  then revert so committed code is unchanged. (`api.realworld.build` was unreachable during setup.)
- Without a reachable backend the UI still loads, but login/register/articles will fail.
- The app loads its Bootstrap-style CSS from an external CDN referenced in `public/index.html`;
  if that CDN is unavailable the app renders unstyled but remains fully functional.

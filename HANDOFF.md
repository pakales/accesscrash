# HANDOFF

## 2026-11-28 12:05 · claude · deps/security-updates-2026-11 · temporary fresh clone
- Done: cleared all production dependency advisories. `next` 16.4.6, `react`, `react-dom` and `react-server-dom-webpack` 19.3.1, `vite` 8.4.0, `wrangler` 4.169.0, `@cloudflare/vite-plugin` 1.70.2, `vinext` 1.4.7, `@vitejs/plugin-rsc` 0.5.39, `eslint-config-next` 16.4.6; overrides `js-yaml` 4.3.2, `postcss` 8.5.34 and `sharp` 0.35.5 under `next`. `tests/rendered-html.test.mjs` gives Node an empty stand-in for `cloudflare:workers`. The `start` script now runs `vite preview`.
- Validated: `npm ci`, `npm run verify` (55 unit tests, 2 render tests) and `npm run audit:prod` (0 vulnerabilities) pass locally. `vite preview` serves `/` with 200 and the expected title.
- Open / next: nothing else is open in this repo.
- Risk: not validated on OpenAI Sites hosting. Check a preview deploy before the next production deploy. `vinext start` no longer works under plain Node, because the built worker imports `cloudflare:workers`.

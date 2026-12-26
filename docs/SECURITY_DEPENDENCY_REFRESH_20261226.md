# Security dependency refresh — 2026-12-26 (source candidate)

Base: 68e7d8d1ef4b57ea0725711e5ddde060f1b0bd11. Scope: dependency manifests only; no product/API/schema changes. React Router DOM, and its locked React Router dependency, are now 7.18.8; Vite is pinned to 8.4.6. npm audit fix without force resolved remaining transitive cross-spawn 7.1.2 and semver 6.3.2; the subsequent full audit reported 0 vulnerabilities. The Node 22 engine and existing plugin peer range accommodate the pins. Tests/build are observed locally; no live data or production claims.

GitHub Actions and Git-triggered Vercel deployment remain disabled. Preserve immutable historical security evidence and original certificates; the old physical Worker is retired and its historical certificate availability is a separate HOLD when absent. Release still requires the accepted local CI contingency, Preview/capture-to-CRM proof and owner approval.

# Portfolio upgrade notes

## Security changes in this release
- Removed the hard-coded administrator password fallback and browser-side default-password hash bypass.
- Administrator password verification now requires the backend.
- Admin password comparisons use Node's timing-safe comparison helper.
- Admin verification and password-change endpoints have an IP-based rate limit.
- CORS is restricted to the allowlist in `ALLOWED_ORIGINS`.
- Public health output no longer reports whether individual API keys are configured.
- Administrator password storage in the browser was moved from localStorage to sessionStorage and is cleared when the browser session ends.
- New admin passwords must be at least 12 characters.
- Password changes fail if the database is unavailable.
- Chat/API error responses no longer return provider exception text.
- Removed fabricated fallback visitor analytics and names.
- Gallery videos use metadata preloading rather than full preloading where applicable.
- Added a global reduced-motion CSS rule.
- CI now invokes the repository syntax check script.

## Deployment actions required
1. Configure `MASTER_PASSWORD` in Render with a strong, unique password (12+ characters).
2. Set `ALLOWED_ORIGINS` to the exact trusted origins; add local development origins only while needed.
3. Review MongoDB administrator settings. Existing database hashes are retained for compatibility; rotate the administrator password.
4. Confirm the Render service's health endpoint and the Netlify API proxy after deployment.
5. Keep secrets out of commits and rotate any credential that has ever been committed or shared.

## Remaining work
This commit is a focused hardening and quality pass, not a completed exhaustive rewrite or penetration test. The legacy SHA-256 password storage scheme, shared-password admin API model, large frontend modules, CDN-loaded Tailwind, video asset sizes, full CSP, privacy/retention controls, and browser runtime/accessibility/performance tests still need dedicated work.

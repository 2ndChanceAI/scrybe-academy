# Scrybe Academy: pre-launch security review

Date: November 8, 2026. Target: local test copy of ClassroomIO with Scrybe patches 0001 to 0007.
Only our own test copy was scanned. No live sites were touched.

## Tools run (all free)

| Tool | What it checks | Result |
|---|---|---|
| pnpm audit | Known holes in packages | 18 critical / 202 high in production packages before updates, all in ClassroomIO's packages (none in Scrybe code). See "Packages" below. |
| OSV-Scanner | Same, second database | Could not reach osv.dev from the build workspace. Run it on a laptop or in GitHub before launch. |
| Semgrep (426 rules) | Code patterns: injection, unsafe HTML, secrets | Scrybe code: **0 findings** before and after fixes. Rest of the ClassroomIO API: 52 low-level notes, mostly test files and false positives. |
| Gitleaks | Passwords or keys committed by mistake | Scrybe commits: **none**. The .env files with test secrets are not tracked by git. |
| ZAP (active scan, logged in as a student) | Live attack test on the API and Dispute Helper page | **No high-risk findings.** Medium/low: security header and CSP settings on the dashboard (dev server; recheck on the production build). |
| Hand review | Access control, data leaks, logic | 6 issues found in Scrybe code, all fixed in patch 0007 (below). |

## Access control checks (passed)

- A student cannot open admin pages (Impact, Wix Sync, adding directory listings): refused with 403.
- A student cannot read another organization's data by changing the org header: refused with 403.
- Students only see their own credit milestones and their own dispute letters.
- All database queries use parameters (no SQL built from user text).

## Issues found and fixed (patch 0007)

| # | Risk | Issue | Fix |
|---|---|---|---|
| 1 | Medium | **Wix intake key was in the URL**, so it was written to the server log on every request (confirmed in the log). Anyone who saw the logs could send course invites. | Key now goes in an `x-scrybe-key` header or a `key` field in the JSON body. URL keys are refused. Constant-time comparison, minimum 24 characters, checked before anything else. Response no longer echoes the invite link. |
| 2 | Medium | **Directory website links accepted `javascript:` and `data:` URLs.** An admin (or a hijacked admin account) could plant a link that runs code for every member who clicks it. | Server only accepts http(s) links; the page only renders http(s) links. |
| 3 | Medium | **Wix Sync could be pointed at internal addresses** (this server, the local network, cloud metadata at 169.254.169.254), and followed redirects. On a cloud host this can leak server credentials. | Saved URLs and every send are checked; private, loopback and metadata addresses are refused; redirects are not followed. |
| 4 | Low | **Credit milestone notes accepted any text**, so someone could type an account number or SSN into a note. | Notes are refused if they contain an account number, SSN, phone or email (same check as the dispute letter). |
| 5 | Low | **Error messages exposed the full validation schema** to anyone, including unauthenticated callers of the Wix intake. | One plain message is returned instead. |
| 6 | Low | **Impact CSV export** could carry spreadsheet formulas from course names into Excel. | Cells are quoted and formula characters neutralized. |

All six were re-tested after the fix (blocked URLs, header-only key, refused notes, private addresses refused).

## Packages (ClassroomIO, not Scrybe code)

Updated within ClassroomIO's allowed ranges in patch 0007: hono, @hono/node-server, axios, lodash. After updating: 16 critical / 178 high remain in production packages. The important ones:

| Package | Why it matters | Action |
|---|---|---|
| drizzle-orm 0.44 | SQL injection via unsafe identifiers (fixed in 0.45.2). Our code does not build identifiers from user input, so Scrybe routes are not exposed, but ClassroomIO code might be. | Upgrade to 0.45.2+ and run ClassroomIO's tests before launch. |
| jspdf 2.x | Several critical/high issues; used for certificates. | Upgrade to 4.2+ (major version; test certificates) or ask ClassroomIO to upgrade. |
| better-auth (seroval, h3, vitest via its dependencies) | Login library dependencies. | Update better-auth to latest before launch. |
| zod 4.2 | Memory exhaustion on oversized input (fixed in 4.6.6). | Update when ClassroomIO's other packages allow. |
| @aws-sdk (fast-xml-parser), @modelcontextprotocol/sdk, adapters | Mostly build tools or features we do not use. | Covered by a general update. |

Many of the remaining counts are in build and test tools that never reach users (vitest, rollup, vite, docs site). Best path: before deploying, pull the latest ClassroomIO, re-apply our patches, run `pnpm update`, then re-run `pnpm audit --prod`.

## Decisions for RJ

1. ~~Tutors can see every participant's credit scores.~~ **Resolved in patch 0008:** each participant now chooses (only me, progress only, or progress and scores), and staff and Wix only get what they allow.
2. Who holds the server secrets (BETTER_AUTH_SECRET, SCRYBE_WIX_KEY, database password)? Generate fresh ones for production; never reuse the test values.

## Before launch checklist

- [ ] Fresh production secrets; SCRYBE_WIX_KEY at least 32 random characters, sent from Wix as the `x-scrybe-key` header
- [ ] Pull latest ClassroomIO, re-apply patches, update packages, re-run `pnpm audit --prod`
- [ ] Upgrade drizzle-orm, jspdf, better-auth (test login and certificates after)
- [ ] Run OSV-Scanner (GitHub's Dependabot does this free on a public repo)
- [ ] Re-run ZAP against the production build on the staging site (security headers, HTTPS, cookies)
- [ ] Turn on GitHub secret scanning and Dependabot alerts on the public fork
- [ ] Optional: a second reviewer (free university or city cyber clinic)

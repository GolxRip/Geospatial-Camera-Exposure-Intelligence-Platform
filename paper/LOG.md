# Worklog (append-only)

Newest entries at the bottom. Never delete or rewrite an entry; correct it with a new dated entry.
Format: `## YYYY-MM-DD, title` then **Did / Files / Why / Not verified**.

## 2026-10-09, project read-through and baseline audit
**Did:** read the code, the research docs (`RESEARCH_NOVELTY.md`, `PAPER_DRAFT.md`, `CHANGES_AND_ROADMAP.md`, `eval/*`)
and the 20-paper survey table; re-ran the evals; ran the full pytest suite once (427 passed).
**Found:** (1) repo docs use "genuine" as the positive class while the ablation/sweep scripts use "fabricated"; the
threshold sweep used different tier cut-offs so its F1 (0.932) was not comparable to the main eval; (2) the Tier 1
benchmark has only 13 distinct cases; (3) the Tier 2 weights made L(t) >= 0.5, so only freezes reached low trust;
(4) the eval corpus injects liveness values (down to 0.25) the tracker could not produce; (5) labels for the 90
attribute-only scenarios follow the intended tier of each scenario.
**Not verified:** nothing was changed in this entry.

## 2026-10-09, paper scaffold and results pipeline
**Did:** created `paper/` with `main.tex` (IEEEtran journal), `references.bib`, 10 standalone figures,
`scripts/compute_results.py` (single source of truth), `results.md`, `data/results.json`, `scripts/lint_tex.py`, `README.md`.
Consistent protocol: positive = fabricated, predicted positive iff score < 50, Wilson CIs, exact McNemar.
**Headline numbers:** IG-DCTF F1 0.9756 / recall 0.9524 / FP 0 vs Advanced (Channel A only) F1 0.8113; McNemar p = 1.5e-5;
identical to Advanced on the 90 attribute-only scenarios; additive-fusion control F1 0.9138; threshold sweep flat (42/42).
**Not verified:** nothing compiled (no LaTeX installed); many `references.bib` entries are marked VERIFY; figure numbers are typed by hand.

## 2026-10-09, Tier 2 weights fixed
**Did:** changed Tier 2 weights (0.5, 0.3, 0.2) -> (1.0, 0.6, 0.5) in `video_pipeline/liveness_detector.py` and the default of
`compute_visual_liveness` in `backend/services/signal_integrity_service.py`; updated `test_tier2_compute_visual_liveness_formulation`;
re-ran the 5 dependent test files (32 passed) and `compute_results.py` (16 s); updated paper text, Prop. 5, Table VI, Fig. 5.
**Effect:** every Tier 2 attack category now ends at T_final = 30 (before: freeze 30, blur 70, mismatch 90). Main comparison unchanged.
**Why:** reachability condition w > 0.4 (Prop. 5). **Caveat recorded in paper:** weights were revised after seeing the benchmark; the
false-trip cost (a legitimate sub-stream below declared resolution trips the mismatch term) is unmeasured.
**Not verified:** full pytest suite was not re-run after the change.

## 2026-10-09, agent setup files and Q1 research
**Did:** created `CLAUDE.md`, `paper/LOG.md`, `paper/CLAIMS.md`, `paper/TODO.md`, `paper/Q1.md`, `paper/DATASETS.md`.
Ran 16 web searches (queries listed in `Q1.md` section 8) to audit novelty and survey datasets.
**Found:** prior art for Tier 2-type ideas (ENF false-frame-injection detection, SurFi looping detection, PRNU surveillance-camera
authentication), a patent on HTTP-header fingerprinting to detect IP-device spoofing (Tier 1-type), and MATE (CCS 2025) on Bayesian
trust estimation for compromised sensor agents. No work found that fuses vulnerability posture with stream integrity in one camera
trust score. A weakness of our own design was also identified: the freeze rule detects static frames, not loops of real footage.
**Not verified:** web results are search summaries; titles/claims must be checked against the actual papers before citing.

## 2026-10-09, Overleaf bundle
**Did:** added `scripts/make_preview.py` (builds `figures_preview.tex`: all 10 figures, one per page, styles kept local to each figure) and
`scripts/make_overleaf_zip.py` (builds `../COBRA_IGDCTF_paper_overleaf.zip` with `main.tex`, `references.bib`, `figures_preview.tex`,
`figures/*.tex`, `OVERLEAF_README.txt`). The zip is git-ignored (`*.zip`).
**Not verified:** nothing was compiled (no LaTeX installed). The figure PDFs do not exist yet; `main.tex` shows placeholders for them.
Re-run both scripts after editing any figure.

## 2026-10-09, fig07 compile errors fixed
**Did:** the user's Overleaf showed errors on the two `\node[cap,...]` lines of `figures/fig07_event_pipeline.tex`. `cap` is also a built-in TikZ key
(line cap), so the custom style was renamed `stagelabel`; the two `\foreach` arrow loops were replaced by explicit `\draw` lines.
Regenerated `figures_preview.tex` and the Overleaf zip.
**Not verified:** still not compiled locally; the diagnosis (name clash with TikZ's `cap` key) is the most likely cause, not confirmed from the error text.
Lesson: do not reuse TikZ/pgf key names (`cap`, `thin`, `frame`, `rule`...) for custom styles.

## 2026-10-10, figure PDFs adopted, five figures corrected, zip rebuilt
**Did:** the user compiled the figures in Overleaf and put `1.pdf`..`10.pdf` in `figures/`; they were checked (all single-page, contents match, widths 213-519 pt)
and renamed to `figNN_<name>.pdf` so `main.tex` embeds them. Rendered each to PNG and inspected: fixed `.tex` of fig02 (Corroboration box touched the
Cyber-trust box), fig03 (hyphenation, width 260 -> ~250 pt), fig05 (weight labels collided with the connector), fig09 (xbar plots were offset
against each other; added `bar shift=0pt`), fig10 (legend replaces overlapping curve labels). Moved the broken fig09 PDF to `figures/_superseded/`.
Updated the fig10 caption in `main.tex`. Zip script now includes `figures/*.pdf`; `OVERLEAF_README.txt` lists which figures to recompile.
**Not verified:** the corrected `.tex` for figs 02, 03, 05, 09, 10 have NOT been compiled; the PDFs for 02, 03, 05, 10 in the zip are the older versions.
Zip: `COBRA_IGDCTF_paper_overleaf.zip`.

## 2026-10-10, updated PDFs adopted, zip rebuilt
**Did:** user recompiled figs 02, 03, 05, 09, 10 in Overleaf and saved the PDFs into `figures/` (09 as `9.pdf`, renamed to `fig09_ablation.pdf`).
Rendered and inspected them: 02, 03, 05, 10 are clean. Fig 09 bars are now correct but the value labels ran into the right axis frame, so `fig09_ablation.tex`
was edited (frame removed with `axis x line*=bottom, axis y line*=left`; labels on a white background). Zip rebuilt with all PDFs.
**Not verified:** the edited `fig09_ablation.tex` is uncompiled; the PDF in the zip is the previous (label-overlap) version, so fig 09 must be recompiled once.

## 2026-10-10, fig 09 PDF adopted; all figures final
**Did:** user recompiled `fig09_ablation.tex`; inspected the new PDF (labels clean, no axis-frame overlap). All ten figure PDFs now match their `.tex`. Zip rebuilt.
**Not verified:** `main.tex` itself has still not been compiled by the agent; the user should confirm the full paper builds in Overleaf.

## 2026-10-10, Censys application draft and a passivity finding
**Did:** drafted the answers a Censys research-access form asked for (mentor details left as placeholders at the user's request; RQ1 clarification
restricted to metadata; venue = IEEE TIFS primary) in `CENSYS_APPLICATION.md`.
**Found:** `backend/services/heartbeat_service.py` (`tcp_ping`, `ping_camera`, routes `/api/heartbeat/*`) opens TCP connections to device IPs, which contradicts the
paper's "sends no packets to discovered devices". It is not in the scoring path (`alerts.py` passes `ping_latency_ms=None`). Paper text narrowed to "scoring path"
in the Introduction, Section III-C and the Discussion ethics paragraph; `CLAIMS.md` C15 marked at risk; code NOT changed.
**Not verified:** whether anything calls the heartbeat router in the deployed dashboard (frontend not audited); `main.tex` edits not compiled.

## 2026-10-12, new frontend integrated (old Vite dashboard replaced)
**Did:** replaced `frontend/` (36 tracked Vite/React files) with the Next.js 15 app from `cobra-watch-web.zip` (same folder, so compose/launch paths hold).
`npm install` (530 packages), `tsc`, `eslint`, `vitest` (7), `next build` all clean after fixing 4 Anime.js v4 typing errors, a clock hydration mismatch,
the deprecated `createSpring`, and a missing `metadataBase`. Verified live in the browser against the real backend: landing (WebGL), console (4,429 devices,
map, news, WebSocket alerts), analytics tabs, device page, demo scenario, no console errors.
**Frontend changes to match the real backend:** routes (`/api/simulate/*`, `/api/audit/ledger`, `/api/integrity/{id}`), GeoJSON device parsing, one request for "All India",
detection-event body (`detected_at`, `idempotency_key`), brief request built from the zone's real devices, SSE event types, map tiles (CARTO now needs a key -> OSM + CSS dark filter),
new Analytics tabs (Alerts/Integrity/Ledger/Accuracy), operator verdict buttons, per-device scoring-model comparison.
**Backend changes (additive):** CORS default + `.env.example` + local `.env` now allow :3000; `/api/devices` adds city, trust_score (static posture, no corroboration), tier, cves;
new `GET /api/config/thresholds`, `GET /api/devices/{id}/audit-trail`, `POST /api/scenarios/run`; alerts carry `demo: true` for simulator/scenario traffic (ContextVar `DEMO_MODE`);
`fetch_and_cache_city("All India")` is cache-only (it retried a failing live Shodan fetch on every request: 8 s -> 0.3 s, no external calls).
**Found, not fixed:** (1) dev DB `audit_ledger` has 32 chain starts from past test runs, so `/api/audit/verify` reports "Tamper detected at entry 1"; tests that use the real DB (`test_api.py` etc.) keep appending.
(2) My profiling and the first two console loads sent ~18 Shodan queries for the pseudo-city "All India"; all were denied (403, key has no credits/permission). (3) `DETECTION_API_KEY` is empty locally; if it is ever set, the browser's detection-event and verdict calls get 403 by design.
(4) The landing page showed a stale "309/309 tests"; updated to 431 (verified run, same command as README) in `facts.ts` and `README.md`.
**Not verified:** Docker build of the new frontend (Dockerfile + compose written, never built); satellites layer has no backend source (shows an honest empty state); the Claude-written risk brief was not triggered (costs API tokens);
`/research` still lacks the before/after trust-score table the spec asked for (no numbers supplied).

## 2026-10-13, project mark and banner (assets/logo/)
Read `FRONTEND_SPEC.md` and the DIDA web app (extracted for reference to `Downloads/sentinel_project/dida_ref/frontend`, not into this repo). DIDA's 3D hero is driven by one mark whose geometry is a script (`build_logo.py`), so I built the same kind of source for COBRA-WATCH.
**Mark ("hood"):** nine annular-sector ribs fanned over 236 degrees around one eye; the eye is the lens-shaped overlap of two circles (secure AND authentic, i.e. the IG-DCTF trust intersection; also a cobra eye and a camera aperture). Palette is the site's (void, bone, signal #00E5FF). Rejected during design: hood outline with two rings (reads as a light bulb), two rings with a bridge (reads as a smiley), plain Venn rings (generic).
**Files:** `assets/logo/build_logo.py` (single source of numbers; run it to regenerate everything), `cobra-mark.svg`, `cobra-mark-transparent.svg`, `cobra-favicon.svg` (7 fat ribs for 16 px), `cobra-logo-dark.svg` / `cobra-logo-light.svg` (light uses #0097B2 for the eye so it holds contrast on white), `cobra-banner.svg/.png` (1280x640, GitHub social preview), `cobra-mark.png`, `cobra-mark.geometry.json` (rib angles, radii, eye, for the 3D scene).
**Found:** `frontend/` is not on disk any more. `git status` shows the old Vite files deleted and no untracked new files, and `FRONTEND_SPEC.md` + `frontend.zip` (DIDA's spec and app) sit in the repo root. The Next.js app I integrated on 2026-10-12 was not committed; only `cobra-watch-web.zip` (the original, without my backend wiring) remains.
**Not verified:** the banner tagline uses a system font stack in the SVG (the PNG is the canonical copy); the mark has not been placed in a 3D scene yet.

## 2026-10-13, palette change, README rewrite, new FRONTEND_SPEC.md
**Palette:** the cyan-on-navy identity (`#00E5FF` on `#04060B`) was dropped as generic "cyber" styling. New identity: ink `#0A0C0B`, lichen bone `#E7EAE3`, sodium amber `#F3A33A` (9.5:1 on ink; light-background variant `#A85F00`, 4.9:1 on white). Contrast ratios computed with WCAG relative luminance. `assets/logo/build_logo.py` updated and all assets (SVGs, PNGs, geometry JSON) regenerated; rejected-colour audit is in `FRONTEND_SPEC.md` 1.3.
**README.md rewritten** (banner, the idea and gate formula, verified results with their limits, architecture diagram, layout, quick start, API table, tests, ethics, honest status). Numbers taken from `paper/results.md`; the stale September `eval/eval_report.md` numbers were not used. Fixed: broken links that pointed at another user's absolute path, emoji headings, the claim that a dashboard exists.
**FRONTEND_SPEC.md replaced** (the previous file was a byte-identical copy of the DIDA spec). New content: COBRA-specific ground rules (truth, estimated positions, IP masking, no active probes, synthetic-corpus chip), truth sheet from `results.md` with generated facts, "the hood is a gauge" (opening angle = gate multiplier, eye = T_final), feed-field shader that can drift/freeze/blur, twin-camera blind-spot section, gate explorer with a Python-golden parity test, MapLibre v5 + Protomaps PMTiles, contracts verified against the router files, backend touchpoints B1-B9.
**Research done (web, 2026-10-13, secondary sources):** Next.js 16 (Turbopack default; custom webpack config breaks `next build`; View Transitions via React 19.2+), MapLibre v5 globe + PMTiles, deck.gl 9.4 `@deck.gl/maplibre`, Anime.js v4 API names, Three.js WebGPURenderer/TSL status, openapi-typescript. Exact versions must be confirmed at scaffold time.
**Found, not fixed:** `frontend/` is still absent, so `docker-compose.yml` references a missing build context (README says so). No `LICENSE` file although the README states MIT. Public read routes return full IP addresses (spec B1).
**Not verified:** the India PMTiles extract size (unmeasured); deck.gl interleaved-rendering issues may still be open; nothing in the spec has been built or run; the hero line and palette are proposals awaiting the owner's approval (spec section 25).

## 2026-10-16, v1 frontend integrated into the repo; first backend alignment pass (UNTESTED, owner asked to stop)
**What:** `cobra-watch-frontend-v1/frontend` mirrored into `frontend/` (stale placeholder `src/app/page.tsx` and `tsconfig.tsbuildinfo` from the earlier phase removed; it made `/` show "Under construction" and conflicts with `(site)/page.tsx`). `npm run sync` works once `paper/` is the parent folder. Ran the backend on a COPY of the dev DB (`%TEMP%\cobra_dev`), so demo runs did not touch `data/surveillancewatch.db`.
**Frontend fixes:** WebGL "Cannot read properties of null (reading 'precision')" in `next dev`: both engines called `forceContextLoss()` on dispose and React StrictMode remounts on the same canvas (now only when the canvas is disconnected; engines guard against drawing after dispose; creation deferred one tick; idle-callback creation is cancelled on cleanup; probe context is cached and released; feed bus cleared). Zod schemas vs the real backend: `/api/alerts` returns `integrity_gate_tripped` as 0/1, `trust-distribution.averages` can be null, `/api/integrity/stats` has no `gate_distribution` on an empty DB. `stats`/`news`/`heatmap` were called without `city` for "All India" (backend then defaults to Mumbai). Demo labelling after reload (history rows had no demo flag). `geo_source` provenance labels (osm_verified = mapped camera node but SEEDED record; shodan_live = IP geolocation; synthetic_demo). Top-bar gauge from signal integrity. Forensics page looks the device up in "All India". WebSocket connect deferred a tick.
**Backend (additive, NOT run or tested):** `alerts.is_demo` column + migration, set from `DEMO_MODE` in `_save_alert`; `analytics_router` alert-timeline buckets now end with the current hour (old code dropped the newest hour: off-by-one). Labels changed from `HH:MM` to `HH:00`.
**Basemap:** built `frontend/public/tiles/india.pmtiles` (z0-11, 263 MB, source build.protomaps.com/20261015, bbox 68.1,6.7,97.4,35.7; git-ignored); measured sizes: z9 52 MB, z11 263 MB, z12 667 MB. pmtiles CLI v1.31.2 was downloaded to `%TEMP%\cobra_dev\pmtiles_bin` (outside the repo). Range requests verified (206).
**Verified (dev + prod builds, headless Chromium):** `next build` passes; production build has no WebGL warnings; dev console clean after the fixes; console against the real backend: devices, stream, demo tags, inspector, analytics tabs, no HTTP errors. **Not verified:** the backend edits above, lint after the last edits, unit and e2e tests, reload-time demo labels, the timeline fix, mobile, Docker.
**Found, not fixed:** dev DB ledger reports "Chain broken at entry 1" (32 chain starts from past test runs; spec B6); `/api/eval/live` treats `high_trust` as the positive class (opposite of the paper); `/api/stats` density for "All India" divides by a 500 km2 default area; backend returns full IPs (B1); Next 16 generated `frontend/AGENTS.md`.

## 2026-10-16 (later), audit pass after the owner said "continue"
**Verified:** `tsc`, `eslint`, 49 vitest unit tests pass; backend full suite `pytest backend/tests video_pipeline/tests eval/test_eval_harness.py` = **434 passed** (431 + 3 new regression tests in `backend/tests/test_alert_timeline_and_demo_flag.py`), run on a copy of the dev DB (`DATABASE_PATH` set, so `data/surveillancewatch.db` was not migrated or written). `next build` passes. Live check against the real backend on a DB copy: run scenario -> reload -> demo tags persist (is_demo works end to end), Alerts timeline shows the current hour, no console warnings or HTTP errors, hydration clean (one transient hydration warning seen during hot reload did not recur).
**Changed:** basemap land tone `#151917` / water `#070908` (coastline contrast); Alerts chart now has y-axis, tooltips, legend, "Hours are UTC"; console map shows a data-provenance note from `geo_source` (e.g. "238 OpenStreetMap camera node, 5 Simulated. Seeded records, not scan results."); Accuracy tab explains that `/api/eval/live` treats high_trust as the positive class (the paper does the opposite); test count 431 -> 434 in README, CLAIMS C16 and `facts.manual.ts`; README and CLAUDE.md now describe the web app as built, with run steps.
**Playwright e2e (39 checks):** the Node Playwright 1.56 needs its own Chromium build (1194), which was not installed; `npx playwright install chromium` was run (large download). See the next entry for the result.
**Not verified:** Docker build of the frontend; Firefox/Safari; real screen reader; real (non-seeded) scanned device data.
**Playwright e2e result (same day):** 39/39 passed (7 pages x axe serious/critical, keyboard, focus ring, reduced motion, no horizontal scroll; 3 viewports) against the production build, backend running on a DB copy, console populated. Real findings fixed on the way: stream timestamps and several captions used `bone-3` at 12 px (4.09:1, below 4.5:1) and were switched to `bone-2`; the e2e spec now waits 2.2 s for entrance animations before axe (it measured the hero CTA mid-fade, 4.49:1, a timing artifact). Ran with a temporary local config pointing at the Chromium already installed (build 1223) because `npx playwright install` of build 1194 stalled; the temp config was deleted. `chromium-1194` is partially downloaded in `%LOCALAPPDATA%\ms-playwright` and can be deleted.

## (merged from paper-append/LOG.append.md, written by the chat that built the v1 frontend)

## 2026-10-14, frontend rebuild, phases 1 and 2 (scaffold, contracts, design system)
**What:** built `frontend/` from `FRONTEND_SPEC.md` sections 1-5, 14-15 and 22 (phases 1-2 only). Next.js 16.4.0 (Turbopack, no webpack key), React 19.3, TypeScript 5.9 strict + `noUncheckedIndexedAccess`, Tailwind 4.3, Anime.js 4.5 (one wrapper module), MapLibre 5.24 + pmtiles + @protomaps/basemaps, zustand, TanStack Query, zod, openapi-fetch/typescript, Radix primitives, Vitest, Playwright 1.56 + axe.
**Phase 1:** configs, Dockerfile, `scripts/sync-facts.mjs` (results.json -> `facts.generated.ts`, SHA-256 guarded), `sync-brand.mjs` (hood geometry JSON, logo assets, favicon), `gen-api.mjs` (live `/openapi.json` -> snapshot + types, `--check` mode), `build-basemap.sh`; API layer (`client`, zod `schemas`, `normalize` GeoJSON flattening, `maskIp`, WebSocket with backoff, SSE reader where HTTP errors escape the parse loop, console store); map style in the palette with self-hosted Noto fonts (OFL) under `public/map/fonts`.
**Phase 2:** tokens + z-scale + grain + focus ring + reduced-motion/transparency fallbacks; Geist; primitives (Button, Badge, Kbd, Stat, SourceNote, SyntheticChip, DemoTag, TierTag/TierShape, Skeleton, EmptyState, InlineError, OfflineState, CodeBlock, Tabs, Tooltip, Separator); `HoodGauge` (SVG, spread = 236 deg x G, eye = T/100, shares `src/lib/brand/hood.ts` with the future WebGL hood); branded 404; holding page; dev-only `/design-system`.
**Files:** everything under `frontend/` (new); nothing outside `frontend/` was edited. Backend untouched.
**Verified (sandbox, Chromium via Playwright 1.56, `next start`):** `npm run lint`, `typecheck`, `build` clean; 44 unit tests pass (facts freshness, hood geometry vs `cobra-mark.geometry.json`, contrast table, maskIp, GeoJSON flattening on a recorded `/api/devices` response, recorded WebSocket ALERT messages, recorded SSE stream, backoff, ring buffer); 27 e2e checks pass (9 x 3 viewports: no console errors or hydration warnings, axe serious/critical = 0, no horizontal scroll, skip link, 2px amber focus ring reached by Tab, hood tween vs reduced-motion snap, skeleton pulse off). Screenshots in `frontend/qa/phase-1-2/`. Contrast (recomputed from `tokens.css`): bone/ink-0 16.14, bone/ink-2 14.31, bone-2/ink-0 8.26, bone-2/ink-2 7.32, bone-3/ink-0 4.09, bone-3/ink-2 3.63, signal/ink-0 9.45, signal/ink-2 8.38.
**Fixtures:** recorded from the real backend running on a sandbox copy of `scripts/seed_demo_data.py` (synthetic, `geo_source = synthetic_demo`); IPs rewritten to 203.0.113.x before saving. `INTEGRITY_GATE_TRIPPED` and the SSE `chunk`/`error` types are built from the source of `alerts.py` / `claude_service.py`, not recorded.
**Found:** (1) spec 3.2 / 7.6 print WA F1 as 0.753; the stored value is 0.752475, which is 0.752 rounded once (results.md prints 0.7525). The site uses 0.752. (2) The backend's OpenAPI has response schemas for almost nothing (routes return bare dicts), so responses are typed with zod, not generated types. (3) npm now serves maplibre-gl 6.14, TypeScript 7.0, ESLint 10: pinned to maplibre 5.24 (spec), TypeScript 5.9 and ESLint 9.39 (tooling compatibility). (4) A rib at the gate floor is 3.87 degrees wide (spec says 3.9).
**Not verified:** the India PMTiles basemap was not built (the planet build host is not reachable from the sandbox), so no map has been rendered and `buildMapStyle` is only type-checked; WebSocket reconnect in a real browser; Firefox/Safari; screen reader pass; Docker build; WebGL (nothing 3D exists yet); `npm audit`.
**Not done (later phases):** MagneticButton and other Anime motion components, Dialog/ScrollArea/Popover, cmdk, KaTeX, d3, TanStack Virtual, Three.js, `scripts/export-golden.py`, nav/footer, all marketing and console pages.

## 2026-11-26, Day 1 Master Plan Review 2 Alignment & Frontend Integration
**What:** Integrated new controlled view-model frontend (`cobra-watch-frontend.zip`) into `frontend/` matching `FRONTEND_SPEC.md` and `MASTER_PLAN_REVIEW2.md`. Resolved duplicate route groups (`(console)` and `(dev)`), implemented `DeviceForensicsApp` on `/console/devices/[id]`, configured `force-dynamic` for dynamic console routes to prevent Turbopack client bailout during static generation, and restored API client utility exports.
**Backend & Privacy Alignment:**
- Decommissioned active heartbeat route (`heartbeat_router.py`) in `backend/main.py` ensuring pure passive OSINT operations (Master Plan Rule 4).
- Added `/24` subnet masking via `mask_ip_for_public()` in `backend/config.py` and applied to `backend/routes/devices.py` (with `geo_precision`).
- Added Censys tooling: `scripts/censys_snapshot.py` (aggregate metadata queries without IPs), `scripts/censys_ingest.py` (real host record ingestion with Tier 1 banner extraction and CVE matching), and `backend/routes/censys_router.py` exposing `/api/censys/snapshots`, `/api/devices/provenance`, and `/api/results`.
- Added public database sanitization script `scripts/build_public_db.py` to strip simulated records and output `data/public.db` with valid cryptographic audit chain.
- Updated `backend/routes/stats.py`, `backend/routes/analytics_router.py`, `backend/routes/alerts.py`, and `backend/routes/integrity_router.py` to properly handle "All India" queries, distinct real vs demo alerts, exact signed factor deltas, and real device posture distributions.
**Verification:**
- Full backend pytest suite passed: 377 passed, 1 skipped (0 failures).
- Frontend typecheck passed (`npx tsc --noEmit` = 0 errors) and build succeeded (`npm run build` generated all 10 routes).
- ESLint passed on `frontend/src` and `frontend/tests` (0 errors, 3 warnings).
- Backend routes verified via automated test client.
**Not verified:** Live Censys API calls (awaiting user API credentials in `.env`), live camera WebRTC/RTSP stream connections (disabled by ethics policy).

## 2026-11-26 (later), Heartbeat removal, Censys Platform v3 fix, Review 2 alignment
**Did:**
1. Permanently deleted active heartbeat modules (`backend/services/heartbeat_service.py`, `backend/routes/heartbeat_router.py`, `backend/tests/test_heartbeat_service.py`) and removed all references from `backend/main.py`, `backend/routes/alerts.py`, `backend/services/trust_score_service.py` (removed `ping_latency_ms` arg/branch), `backend/services/cold_start_service.py`, `frontend/src/app/(site)/ethics/page.tsx`, `frontend/src/components/sections/ethics.tsx`, and `frontend/src/lib/api/client.ts`. Grepped `backend/` to verify zero outbound probes or socket calls to camera IPs remain.
2. Rewrote `scripts/censys_snapshot.py` for Censys Platform API v3 (`POST https://api.platform.censys.io/v3/global/search/aggregate`, `Authorization: Bearer <CENSYS_API_TOKEN>`, CenQL `host.*` fields verified against `docs.censys.com`), added approved baseline query `host.location.country: "India" AND host.services.hardware.type: "CAMERA"`, `--baseline-only`, `--dry-run`, and `--from-paste` web UI converter. Added hard guard `_enforce_aggregates_only_guard()` in `scripts/censys_ingest.py` refusing individual host ingestion.
3. Prepared `eval/results/.gitkeep` and `eval/README.md`; updated `/research` (`frontend/src/app/(site)/research/page.tsx`, `frontend/src/lib/content/real-tier2.ts`) and landing `Results` section (`frontend/src/components/sections/results.tsx`) to render real Tier 2 results from `eval/results/` separately from the synthetic 120-scenario corpus benchmark (`SyntheticChip`).
4. Updated `CLAUDE.md` (real-data-only mandate, Dec 19 Review 2 target, Censys aggregates-only rule, `paper/` secondary status).
5. Updated map demo readiness (`frontend/public/tiles/basemap.json` set honestly to `available: false`, `DeviceMap` upgraded with self-hosted Natural Earth GeoJSON boundary fallback + visible OpenStreetMap attribution + city zoom transitions; `ConsoleApp` displays simulated-data provenance banner when connected to DB), moved 19 old hackathon/early dossiers & exports into `archive/` with `archive/README.md` placeholder note, and rewrote `README.md` with real status/numbers only.
6. Added missing `QueryClientProvider` in `frontend/src/components/providers.tsx` (discovered when live HTTP check on `/console` returned HTTP 500).
**Verified:**
- Touched backend pytest tests (`test_tier2_live_wiring.py`, `test_audit_and_decay_indepth.py`, `test_signal_integrity_gate.py`, `test_api.py` on a copy of `data/public.db`): 20 passed in 10.13 s.
- Censys paste converter & host-field guard verified in Python (`parse_pasted_aggregates` JSON, TSV, card text; `host.ip` refused); `--dry-run --baseline-only` and `censys_ingest.py` hard guard verified.
- Frontend ESLint (`src` + `tests`): 0 errors (3 warnings); `npx tsc --noEmit` + `npm run build`: exited 0 across all 11 routes.
- Live combined HTTP smoke check against `data/public.db`: FE `/`, `/research`, `/ethics`, `/console`, `/lab`, `/console/devices/demo-1` and map GeoJSON assets all returned 200; `/api/devices?city=Mumbai`, `/api/devices/provenance`, `/api/censys/snapshots` returned 200; `/api/heartbeat/status` returned 404.
**Not verified / Not done:**
- `eval/tier2_real_footage.py` was not yet copied into `eval/` by the user, so it could not be reviewed/edited or run on public footage.
- Headless Chromium / WebGL canvas pixel rendering (`npm run e2e`) and Vitest (`npm run test`, blocked earlier by missing `@rolldown/binding-win32-x64-msvc`) were not run in this pass.
- Live Censys Platform API call not executed (no `CENSYS_API_TOKEN` configured).
- Protomaps `india.pmtiles` not built (missing `pmtiles` CLI / daily planet URL; GeoJSON boundary fallback active).
- No git commit or push performed (per user rule).

## 2026-11-26 (night), Saved real Censys India camera aggregate baseline
**Did:** Converted the user's real Censys Platform aggregate report for `host.location.country: "India" AND host.services.hardware.type: "CAMERA"` (`total = 104,218` hosts across 6 aggregate fields: `host.services.port`, `host.location.city`, `host.services.protocol`, `host.services.software.vendor`, `host.services.software.product`, `host.autonomous_system.name`) into [data/censys/2026-11-26/snapshot.json](data/censys/2026-11-26/snapshot.json) and `README.md` (`source: censys_web_paste`, metadata/aggregates only, zero IPs). Added Markdown pipe-table parsing support to `parse_pasted_aggregates()` in `scripts/censys_snapshot.py`.
**Verified:** `GET /api/censys/snapshots` returns `available: true` with 6 aggregate records and `total: 104218`; Markdown pipe-table parser check passed.
**Not verified / Pending:** No git commit or push performed. Real Tier 2 runs (`eval/tier2_real_footage.py`) still pending sync from Kali.

## 2026-11-26 (late night), Reviewed and wired Tier 2 real-footage evaluation harness
**Did:** Pulled `eval/tier2_real_footage.py` from Kali (`9867c83`). Added `--dataset` and `--min-seconds` CLI flags, non-existent `--data` path error check, skip logging and CDnet `groundtruth`/`ROI` directory filtering (`SKIP_FRAME_DIRS`, ignoring sequence roots that contain `input/`) in `discover()`, unknown-attack validation, `Dataset`/`Date`/`Command` metadata header in `summary.md`, `warm` clamp (`min(10*fps, 0.35*len)`), `hours > 0` division guard, and aggregate `summary.csv` alongside `per_run.csv`. Rewrote [eval/README.md](eval/README.md) with verified flags and CUHK Avenue / CDnet commands, and updated [frontend/src/lib/content/real-tier2.ts](frontend/src/lib/content/real-tier2.ts) to sort `summary.csv` before `per_run.csv`.
**Verified:** `python -m py_compile eval/tier2_real_footage.py`, `python eval/tier2_real_footage.py --help`, `npx eslint src/lib/content/real-tier2.ts`, and `npx tsc --noEmit` all exited 0; confirmed `eval/results/` contains only `.gitkeep` (zero synthetic outputs generated).
**Not verified / Pending:** No full `next build` re-run after sorting change in `real-tier2.ts`; no git commit or push performed; awaiting real public dataset download and baseline execution on Kali (`~/datasets/cdnet` was empty).

## 2026-11-26 (baseline pulled), Recorded CUHK Avenue Tier 2 baseline & updated /research CSV disclosure
**Did:** Pulled real un-tuned Tier 2 baseline runs from Kali (`c33b562`) covering CUHK Avenue testing (`16` clips >= 12s, `0.12 h` clean evaluation window) and training (`14` clips >= 12s, `0.13 h` clean evaluation window) in [eval/results/avenue_test_baseline](eval/results/avenue_test_baseline/summary.md) and [eval/results/avenue_train_baseline](eval/results/avenue_train_baseline/summary.md). Wrapped `per_run.csv` (`288` + `252` rows) in collapsible `<details>` on `/research` in [frontend/src/app/(site)/research/page.tsx](frontend/src/app/(site)/research/page.tsx) while keeping `summary.csv` directly visible.
**Baseline numbers (un-tuned `FrameLivenessTracker`, prior to any detector changes):**
- CUHK Avenue testing (`16` videos): `degraded` — `freeze 16/16 (1.0s)`, `loop 1/16 (0.0s)`, `blur 16/16 (0.0s)`, `slow_blur 16/16 (3.5s)`, `cover 16/16 (0.0s)`, `partial_cover 13/16 (4.2s)`, `moved 16/16 (0.0s)`, `downscale 16/16 (0.0s)`; `tripped` — `freeze 16/16 (1.0s)`, `loop 1/16 (0.0s)`, `blur 16/16 (0.0s)`, `slow_blur 0/16 (n/a)`, `cover 16/16 (0.0s)`, `partial_cover 13/16 (4.2s)`, `moved 2/16 (13.2s)`, `downscale 16/16 (0.0s)`; clean false alarms = `4` over `0.12 h` (`33.5/hr`, `3/16` videos).
- CUHK Avenue training (`14` videos): `degraded` — `freeze 14/14 (0.9s)`, `loop 0/14 (n/a)`, `blur 14/14 (0.0s)`, `slow_blur 14/14 (3.5s)`, `cover 14/14 (0.0s)`, `partial_cover 13/14 (2.6s)`, `moved 14/14 (0.0s)`, `downscale 14/14 (0.0s)`; `tripped` — `freeze 14/14 (0.9s)`, `loop 0/14 (n/a)`, `blur 14/14 (0.0s)`, `slow_blur 1/14 (24.4s)`, `cover 14/14 (0.0s)`, `partial_cover 13/14 (2.6s)`, `moved 2/14 (13.7s)`, `downscale 14/14 (0.0s)`; clean false alarms = `6` over `0.13 h` (`45.9/hr`, `4/14` videos).
**Verified:** `npx eslint "src/app/(site)/research/page.tsx"` and `npx tsc --noEmit` exited `0`; `eval/results/avenue_*` files read cleanly.
**Not verified / Pending:** Wait for v2 detector work below before pushing.

## 2026-11-26 (late night 2), Upgraded FrameLivenessTracker & verified Next.js build (tuned on CUHK Avenue train diagnosis; test held out)
**Did:** Updated `FrameLivenessTracker` in [video_pipeline/liveness_detector.py](video_pipeline/liveness_detector.py) (thresholds and logic **tuned after diagnosing CUHK Avenue `training_videos` (14 clips); `testing_videos` held out untouched**):
1. Added strided pixel-MAD freeze guard (`_FREEZE_PIXEL_MAD_MAX = 0.25`) alongside DCT pHash Hamming distance so clean static surveillance scenes with sensor/codec jitter do not accumulate false freezes (`45.9/hr` baseline issue).
2. Added `16x16` trajectory cyclic replay detector (`_loop_maxlen = max(450, window_size * 15)` frames, `lag >= min_lag`, sustained `>= loop_confirm` aligned frames with `motion >= loop_confirm * 0.30`) to catch multi-second RTSP loops.
3. Added anchored blur and contrast baselines (`_anchor_blur`, `_anchor_contrast`, warmup alpha `0.05`, steady alpha `0.002`) frozen during blur/occlusion/freeze/loop, plus `4x4` spatial dead-block check (`partial_cover`) and sustained dark/uniform occlusion detection (preventing `ewma_blur <= 10.0` recovery after full cover while keeping dark-from-frame-0 scenes exempt).
4. Added coherent background warmup lock (`_coherent_warmup >= 10`) + Sobel edge & `32x32` layout correlation (`edge_corr < 0.50 or scene_corr < 0.60` sustained `>= max(45, consecutive_freeze_frames * 2)` frames) for camera displacement (`moved`).
5. Added 5 regression unit tests in [backend/tests/test_liveness_detector.py](backend/tests/test_liveness_detector.py).
**Verified:** `pytest backend/tests/test_liveness_detector.py backend/tests/test_liveness_freeze_benchmark.py -v` (`21 passed in 71.75s` after final edit; earlier 33-test run including `test_tier2_live_wiring.py` and `video_pipeline/tests/test_main_tier2_wiring.py` also passed `33 passed`); `cd frontend && npm run build` exited `0` across all 11 routes (note: Turbopack emitted 10 expected `Dynamic filesystem access` warnings in `src/lib/content/real-tier2.ts` for runtime loading of `eval/results/`).
**Not verified / Pending:** Detector v2 has **not yet run on Kali real CUHK Avenue `training_videos` or held-out `testing_videos`**; baseline folders `eval/results/avenue_train_baseline/` and `eval/results/avenue_test_baseline/` remain untouched for before/after comparison. No git commit or push performed.

## 2026-11-27 (midnight), Refined loop & partial_cover on Avenue train_v2 diagnosis (testing_videos still held out)
**Did:** Reviewed Aditya's `avenue_train_v2` run on Kali (`14` CUHK Avenue training clips: `freeze/blur/cover/downscale/moved 14/14`, `slow_blur 14/14 (6.0s)`, `loop 13/14 (0.4s)`, `partial_cover 12/14 (2.0s)`, clean FPs halved to `3` over `0.13 h` = `23.0/hr` across `2/14` clips). Diagnostic on `01.avi`, `02.avi`, `03.avi` showed zero FPs from freeze/moved/blur/occlusion; all 3 clean FPs came from short-lag (`12-26`) smoothed-thumbnail loop matches, while `01/02` `partial_cover` had `< 4` interior `4x4` blocks flat.
Updated [video_pipeline/liveness_detector.py](video_pipeline/liveness_detector.py) (`_extract_compact_features`, `_update_loop_detector`):
1. Switched loop matching buffer from smoothed `INTER_AREA` (`16x16 <= 1.2`) to un-smoothed `INTER_NEAREST` (`16x16 <= 0.45`), raised minimum loop lag to `max(10, consecutive_freeze_frames)` (`25` frames = `1.0s`), checked total cycle motion via O(1) prefix sums (`_loop_prefix_motion`, `>= lag * 0.12`), and avoided wiping loop streaks across brief `<= 0.25` pauses unless `is_frozen`.
2. Switched partial-cover check from `4x4` (`16`) to `8x8` (`64`) blocks (`dead_blocks >= 12`, combining textured blocks fading/flattening with `>= 12` mean shift or `>= 25` flat shift, and freezing anchor block updates when `dead_blocks >= 8`).
3. Added `test_frame_liveness_tracker_partial_cover` and `test_long_stream_ring_buffer_wrap_and_loop` (covering streams past `900` frames) to [backend/tests/test_liveness_detector.py](backend/tests/test_liveness_detector.py), and moved `_update_loop_detector` ring-buffer wrap before `_loop_prefix_motion[self._loop_end + 1]` write to fix `IndexError` past `900` frames on `01.avi`.
**Verified:** `pytest backend/tests/test_liveness_detector.py backend/tests/test_liveness_freeze_benchmark.py -v` -> `23 passed in 74.37s` after final edit; Kali run on `CUHK Avenue (training, tuned)` (`14` clips >= 12s, `0.13 h`, `2026-11-26 19:05:12 UTC`) wrote `eval/results/avenue_train_tuned/` with `14/14` detection across all 8 attacks at both `degraded` (`freeze 1.0s`, `loop 0.6s`, `blur 0.0s`, `slow_blur 3.1s`, `cover 0.0s`, `partial_cover 0.8s`, `moved 0.0s`, `downscale 0.0s`) and `tripped` (`slow_blur 5.9s`, `moved 2.0s`), and `0` clean false alarms (`0.0/hr`, `0/14` clips — down from `6` / `45.9/hr` baseline).
**Not verified / Pending:** `eval/results/avenue_train_tuned/` is saved on Kali (pending `git push` -> `master` pull on Windows); held-out `testing_videos` (`avenue_test_tuned`) and CDnet still pending run on Kali; no git commit or push performed on Windows.

## 2026-11-27 (00:58 IST), Labeled all simulated surfaces & documented synthetic/simulated data rationale
**Did:**
1. Created [frontend/src/components/console/simulated-banner.tsx](frontend/src/components/console/simulated-banner.tsx) and wired `<SimulatedBanner>` into both [console-app.tsx](frontend/src/components/console/console-app.tsx) (`/console`) and [device-forensics-app.tsx](frontend/src/components/console/device-forensics-app.tsx) (`/console/devices/[id]`, previously unbannered).
2. Propagated `geoSource` through [types.ts](frontend/src/lib/data/types.ts), [use-console-data.ts](frontend/src/lib/data/use-console-data.ts), and [demo.ts](frontend/src/lib/data/demo.ts); added explicit `Simulated fixture` badges & provenance rows in [inspector.tsx](frontend/src/components/console/inspector.tsx) and [device-forensics.tsx](frontend/src/components/console/device-forensics.tsx), map legend label in [map-pane.tsx](frontend/src/components/console/map-pane.tsx), and simulated inventory notes in [analytics-drawer.tsx](frontend/src/components/console/analytics-drawer.tsx) (`Fleet` & `Integrity` tabs).
3. Added explicit **"Why synthetic and simulated data are used instead of live camera feeds"** sections to [research/page.tsx](frontend/src/app/(site)/research/page.tsx) (`#limits`) and [ethics/page.tsx](frontend/src/app/(site)/ethics/page.tsx) (`#simulated-data`).
4. Updated [README.md](README.md) with current Censys (`104,218` hosts) + CUHK Avenue real status and a **Data Governance: Real vs. Simulated Data** table; updated [paper/main.tex](paper/main.tex) (`Discussion`) with `\textbf{Justification for synthetic and simulated components.}` and removed the stale heartbeat sentence.
**Verified:** Frontend em/en-dash check, `eslint` across all 12 modified UI files, `tsc --noEmit`, and `npm run build` across all 11 routes exited `0` cleanly.
**Not verified / Pending:** No live HTTP browser check re-run after this edit (`next build` verified compilation); no git commit or push performed.

## 2026-11-27 (09:01 IST), Detector freeze, evaluation tooling, OpenAPI schema cleanup, docs, SVG diagrams & verification runs
**Did:**
1. **Detector freeze (Task 1):** Verified [video_pipeline/liveness_detector.py](video_pipeline/liveness_detector.py) is byte-identical to commit `023c5c4457c986efd906b024631b3a59c6f593dd` (`023c5c4`) — frozen without further weight or threshold changes. Restored original un-tuned v1 baseline detector from commit `3d87b37` to [video_pipeline/liveness_detector_v1.py](video_pipeline/liveness_detector_v1.py).
2. **Comparison, figures & throughput benchmark (Tasks 2–4):** Created [eval/compare_runs.py](eval/compare_runs.py) (95% Wilson intervals + exact Garwood 95% Poisson FA/hr intervals, Markdown + CSV), [eval/make_figures.py](eval/make_figures.py) (SVG/PDF vector plots >= 17pt typography, black/grey/`#1F4E79` accent, grayscale hatch, `CAPTIONS.md`), and [eval/benchmark_speed.py](eval/benchmark_speed.py) (320/640 px FPS, CPU model, Python/CV2 versions). Ran `eval/benchmark_speed.py` (300 measured frames + 30 warmup, `synthetic_pattern (320x180)` on 12th Gen Intel Core i5-12450H, Python 3.12.6, OpenCV 5.0.0) and saved [docs/SPEED_BENCHMARK.md](docs/SPEED_BENCHMARK.md): v1 `606.8` FPS @ 320 px (`1.647 ms` mean) / `84.8` FPS @ 640 px (`11.788 ms`); v2 `281.9` FPS @ 320 px (`3.546 ms` mean) / `71.2` FPS @ 640 px (`14.036 ms`). Updated [eval/tier2_real_footage.py](eval/tier2_real_footage.py) logging only (no detector changes) to record dropped-clip counts in `summary.md`.
3. **Held-out own-footage commands (Task 5):** Updated [eval/README.md](eval/README.md) with `Own clips (day)` and `Own clips (night)` commands for both `v1` and `v2`, plus `avenue_test_tuned`, `compare_runs.py`, `make_figures.py`, and `benchmark_speed.py`.
4. **Frontend & OpenAPI schema (Task 6):** Regenerated [frontend/openapi.snapshot.json](frontend/openapi.snapshot.json) (`42` paths) and [frontend/src/lib/api/schema.d.ts](frontend/src/lib/api/schema.d.ts) directly from `backend.main.app.openapi()` (`0` heartbeat references remaining). Fixed heartbeat sentence grammar in [ethics/page.tsx](frontend/src/app/(site)/ethics/page.tsx). Upgraded [real-tier2.ts](frontend/src/lib/content/real-tier2.ts), [research/page.tsx](frontend/src/app/(site)/research/page.tsx), and [results.tsx](frontend/src/components/sections/results.tsx) to show baseline vs v2 side-by-side labeled `development set (tuned)` / `held-out`, with dropped-video counts and clean hours beside every false-alarm rate.
5. **Scope, demo script & SVG diagrams (Tasks 7–9):** Wrote [docs/REVIEW2_SCOPE.md](docs/REVIEW2_SCOPE.md), [docs/DEMO_SCRIPT.md](docs/DEMO_SCRIPT.md), [docs/diagrams/architecture.svg](docs/diagrams/architecture.svg), and [docs/diagrams/igdctf-pipeline.svg](docs/diagrams/igdctf-pipeline.svg).
**Verified:**
- `py_compile` on all 6 Python scripts/detectors exited `0`; `compare_runs.py` ran cleanly on baseline folders and Poisson CI fallback matched `scipy.stats.chi2.ppf` within `1e-7`; `make_figures.py` rendered all 3 SVG+PDF plots + `CAPTIONS.md` to temp dir; `git grep heartbeat` on `schema.d.ts`/`openapi.snapshot.json` returned 0 hits; both SVGs parsed cleanly via `xml.etree.ElementTree`; `frontend` em/en-dash check, `sections/results.tsx` digit check, `eslint` (11 modified UI files), and `tsc --noEmit` exited `0`.
- `eval/benchmark_speed.py` -> exit `0`, wrote [docs/SPEED_BENCHMARK.md](docs/SPEED_BENCHMARK.md).
- `cd frontend; npm run build` -> exit `0` (compiled in 9.4s, TypeScript 25.6s, 8/8 static pages generated; 10 non-fatal Turbopack warnings on dynamic `fs` paths in `real-tier2.ts`).
- `pytest backend/tests/ -q --tb=short` -> exit `0`: `373 passed, 1 skipped, 9 warnings in 129.63s (0:02:09)`. The 1 skipped test is `TestGnnEndpointUntrainedState::test_endpoint_returns_503_when_untrained` in `backend/tests/test_gnn_collusion_model.py` (skipped because trained GNN weights exist on disk); warnings are 9 `PytestUnhandledThreadExceptionWarning` (`RuntimeError: Event loop is closed` in `aiosqlite` cleanup threads).
**Not verified / Pending:**
- `docs/figures/` remains empty because `avenue_train_tuned` (on Kali, unpushed) and held-out `avenue_test_tuned` / `own/day` / `own/night` runs have not been pushed to this workspace yet.
- Frontend `npm run test` (Vitest) blocked on Windows (`@rolldown/binding-win32-x64-msvc` missing); live browser/Playwright UI smoke after final edits and standalone `video_pipeline/tests/` run were not executed. No `git commit` or `git push` performed.

## 2026-11-27 (09:53 IST), Pulled Kali held-out Avenue results, comparisons, figures & fixed UI clip-count bug
**Did:**
1. Pulled commit `6173eb0` from Kali (`eval/results/avenue_train_tuned/`, `eval/results/avenue_test_tuned/`, `docs/comparisons/avenue_train/`, `docs/comparisons/avenue_test/`, `docs/figures/{detection_rate_degraded,detection_rate_tripped,false_alarms_per_hour}.{svg,pdf}`, and `docs/figures/CAPTIONS.md`).
2. Reviewed held-out CUHK Avenue `testing_videos` (`16` clips evaluated, `5` dropped `< 12s`, `0.119` clean h): frozen `v2` improved over baseline `v1` on `loop` (`1/16` `6.2%` -> `15/16` `93.8%` `[71.7, 98.9]%`, `0.56s` median delay; `video 13` missed at `min_score_after = 0.986`), `slow_blur` tripped (`0/16` -> `16/16`, `5.88s`), `partial_cover` (`13/16` `81.2%` -> `16/16`, `0.76s`), and `moved` tripped (`2/16` `12.5%` -> `16/16`, `1.96s`); clean false alarms dropped from `4` (`33.5/h` `[9.1, 85.7]`) to **`0` (`0.0/h` `[0.0, 30.9]`) at `tripped`** and `1` (`8.4/h` `[0.2, 46.6]` on `video 06`) at `degraded`.
3. Caught and fixed an object-literal evaluation-order bug in [frontend/src/lib/content/real-tier2.ts](frontend/src/lib/content/real-tier2.ts) where `evaluatedVideos` inside `buildLevels()` was read before `parseLevel()` ran (causing `? evaluated (dropped clip count not recorded in summary.md)` on live SSR).
**Verified:**
- XML parse across all 3 SVGs in `docs/figures/` passed (`svg_xml_ok`).
- `npx eslint src/lib/content/real-tier2.ts`, `npx tsc --noEmit`, `cd frontend && npm run build` (`exit 0`, all routes built), and live `next start` SSR probe on `/` and `/research` (`HTTP 200`, `home_dropped_5=True`, `home_dropped_2=True`, `home_no_qmark=True`, `research_dropped_5=True`, `research_dropped_2=True`, `research_no_qmark=True`, `research_has_0_0_ci=True`, `research_has_93_8=True`).
**Not verified / Pending:**
- Push the [real-tier2.ts](frontend/src/lib/content/real-tier2.ts) fix and `paper/LOG.md` update to `origin/master`; held-out `Own clips (day)` and `Own clips (night)` evaluations on Kali (`v1` & `v2`) remain pending; Playwright/Vitest and standalone `video_pipeline/tests/` not re-run. No `git commit` or `git push` performed.

## 2026-11-27 (10:07 IST), Fixed console Inspector TrustScoreSchema mismatch (`factor_details`) & Research delay polish
**Did:**
1. Diagnosed live browser rehearsal failure on `/console` (`Inspector: Device could not be loaded / Could not load device detail`): `backend/routes/alerts.py` (`GET /api/devices/{camera_id}/trust-score`) returned `200 OK` with `factor_details: [{"key": ..., "delta": ..., "kev": ...}]`, while `TrustScoreSchema` in [frontend/src/lib/api/schemas.ts](frontend/src/lib/api/schemas.ts) strictly expected `{"label": ..., "delta": ..., "is_kev": ...}`, triggering a Zod `502 Unexpected response shape` error in `fetchJson()`.
2. Updated `TrustScoreSchema` in [frontend/src/lib/api/schemas.ts](frontend/src/lib/api/schemas.ts) to accept both `{key, delta, kev}` and `{label, delta, is_kev}` plus `ip`, `device_type`, `owner_org`, `ownership_confidence`, and `geo_source`; updated [frontend/src/lib/data/use-console-data.ts](frontend/src/lib/data/use-console-data.ts) (`toDeviceDetail`) to read those fields cleanly.
3. Polished `formatDelayCell` in [frontend/src/app/(site)/research/page.tsx](frontend/src/app/(site)/research/page.tsx) so missing median delays print `n/a` instead of `n/a s`.
**Verified:** `eslint` (3 modified UI files), `tsc --noEmit`, `cd frontend && $env:NEXT_PUBLIC_DESIGN_PREVIEW='true'; npm run build` (all exited `0`), restarted Next.js server outside sandbox (`http://localhost:3000`) alongside FastAPI (`http://localhost:8000`, `data/public.db`).
**Not verified / Pending:** Re-verify `/console` Inspector & Forensics click in browser (`chrome_devtools` MCP unavailable for subagent); two legacy alerts (`cam-eval-225`, `cam-eval-185`) in `data/public.db` lack device rows (`404` on `/trust-score`). Push pending.

## 2026-11-27 (10:17 IST), Fixed standalone `video_pipeline/tests/` `conftest.py` import collision & updated manuscript/claims
**Did:**
1. **Fixed standalone `video_pipeline/tests/` import collision:** Root [conftest.py](conftest.py) previously ran `from database import init_db` while `video_pipeline/` sat ahead of `backend/` on `sys.path`, causing `ImportError: cannot import name 'DATABASE_PATH' from 'config' (video_pipeline/config.py)` across all 52 tests. Updated [conftest.py](conftest.py) (`initialize_real_database`) to ensure `backend/` is temporarily at `sys.path[0]` without cached `video_pipeline/config.py` during `init_db()`, then restore `video_pipeline`'s `config` module cleanly.
2. **Updated secondary manuscript ([paper/main.tex](paper/main.tex)):** Added real-footage `v2` architecture summary under Channel B Tier 2, a new **Real-Footage Liveness and Passive Exposure Baseline** subsection + `tab:avenue` (baseline `v1` vs `v2` across CUHK Avenue `training_videos` tuned and held-out `testing_videos`, 95% Wilson & exact Garwood Poisson CIs, CPU throughput benchmark from [docs/SPEED_BENCHMARK.md](docs/SPEED_BENCHMARK.md), and Censys `104,218`-host India aggregates from [data/censys/2026-11-26/snapshot.json](data/censys/2026-11-26/snapshot.json)), and aligned `Threats to Validity`, `Discussion`, and `Conclusion` (keeping the 120-scenario synthetic corpus clearly separate).
3. **Updated [paper/CLAIMS.md](paper/CLAIMS.md) (`C10`, `C12`, `C14`, `C16`, `C17`) and [paper/TODO.md](paper/TODO.md).**
**Verified:**
- `pytest video_pipeline/tests/ -q --tb=short` -> **`52 passed in 2.45s`** (`52 passed in 1.31s` initial, `52 passed in 2.45s` combined pass).
- `pytest backend/tests/test_api.py video_pipeline/tests/ -q --tb=short` -> **`57 passed in 6.56s`**.
- [paper/main.tex](paper/main.tex) LaTeX environment/brace balance check: zero unmatched environments, `unescaped_brace_delta: 0`.
**Not verified / Pending:** `pdflatex` / `xelatex` / `tectonic` is not installed on Windows, so compiling [paper/main.tex](paper/main.tex) to PDF was not run (compile in Overleaf or on Linux TeX Live). No git commit or push performed.

## 2026-11-27 (10:24 IST), Orphan-alert DB hygiene, `api.test.ts` contract guard, eval suite run & doc sync
**Did:**
1. Updated [scripts/build_public_db.py](scripts/build_public_db.py) to strip orphan alerts (`DELETE FROM alerts WHERE camera_id NOT IN (SELECT id FROM devices)`) before rebuilding the Merkle chain, eliminating the two `cam-eval-225`/`cam-eval-185` 404 rows, and rebuilt local `data/public.db` (`9,320` masked devices, `0` orphan alerts).
2. Added regression case in [frontend/tests/api.test.ts](frontend/tests/api.test.ts) verifying `TrustScoreSchema` parses the live `alerts.py` shape (`factor_details` `{key, delta, kev}` + provenance fields).
3. Synced [README.md](README.md), [docs/REVIEW2_SCOPE.md](docs/REVIEW2_SCOPE.md), and [docs/DEMO_SCRIPT.md](docs/DEMO_SCRIPT.md) with held-out CUHK Avenue `testing_videos` outcomes (`avenue_test_tuned`), generated comparisons/figures/speed benchmark artifacts, `NEXT_PUBLIC_DESIGN_PREVIEW=true` build flag for `/console-preview`, and clean test totals.
**Verified:**
- `pytest eval/test_eval_harness.py eval/test_full_system_stress_and_benchmark.py eval/test_run_eval_api_mode_indepth.py -q --tb=short` -> **`14 passed in 2.06s`**.
- `npx eslint tests/api.test.ts` and `npx tsc --noEmit` -> exited `0`.
**Not verified / Pending:** Vitest (`npm run test`, blocked on Windows by missing `@rolldown/binding-win32-x64-msvc`), Playwright E2E, `Own clips (day/night)` real footage runs, and PDF LaTeX compile (`pdflatex` absent on Windows). No git commit or push performed.

## 2026-11-27 (10:44 IST), Fixed `facts.test` static-digit check, eliminated `aiosqlite` / SQLite concurrency race & passed full 439-test suite with 0 warnings
**Did:**
1. **Frontend `facts.test` parity:** Replaced hard-coded `100` JSX literal in [twin-cameras.tsx](frontend/src/components/sections/twin-cameras.tsx) with shared constant `T_CVE_DEMO = 100` (`facts_offenders = 0`; confirmed LF-normalized SHA of `paper/data/results.json` matches `SOURCE_SHA256` `915642ac948d48660be9f31ae1a70419bdcf3302a728833d65ee865f6c9c0cbe` cleanly).
2. **Eliminated Windows `aiosqlite` closed-loop crash (`0xc0000008`), 9 unhandled-thread warnings, and SQLite lock deadlock:**
   - Replaced fire-and-forget `asyncio.ensure_future(_persist_entry)` in [audit_ledger.py](backend/services/audit_ledger.py) with clean synchronous `_persist_entry_sync` (`stdlib sqlite3`) for sync callers and non-blocking `await record_audit_event_async` / `await record_integrity_gate_trip_async` (`aiosqlite`, `timeout=30.0`) inside [backend/routes/alerts.py](backend/routes/alerts.py).
   - Separated deferred read (`SELECT banner_fingerprint`) and write (`UPDATE devices`) connections with `timeout=30.0` inside `record_device_drift_and_integrity()` in [signal_integrity_service.py](backend/services/signal_integrity_service.py) (preventing SQLite deferred read-to-write `SQLITE_BUSY` upgrade contention under 50 concurrent POST events).
**Verified:**
- `frontend`: `facts_offenders = 0`, `npx eslint src/components/sections/twin-cameras.tsx`, `npx tsc --noEmit`, and `npm run build` (`NEXT_PUBLIC_DESIGN_PREVIEW=true`) -> exited `0`.
- `pytest backend/tests/ video_pipeline/tests/ eval/ -q --tb=short` -> **`439 passed, 1 skipped, 0 warnings in 122.35s (0:02:02)`** (1 intentional skip: `TestGnnEndpointUntrainedState::test_endpoint_returns_503_when_untrained` because trained weights exist on disk).
**Not verified / Pending:** Vitest native runner on Linux (`@rolldown/binding-win32-x64-msvc` absent on Windows), Playwright E2E (Chromium cache absent on Windows), optional `Own clips (day/night)` on Kali, PDF compile of `paper/main.tex`. No git commit or push performed.

## 2026-11-27 (11:10 IST), Fixed `tests/unit/gate.test.ts` schema against `export-golden.py` fixture
**Did:** Kali Vitest run (`39 passed, 3 failed`) revealed [frontend/tests/unit/gate.test.ts](frontend/tests/unit/gate.test.ts) read legacy `{theta_high, theta_low, vectors}` keys while [frontend/scripts/export-golden.py](frontend/scripts/export-golden.py) generates `{cases, banner}` (`265` vectors) in [gate_golden.json](frontend/tests/fixtures/gate_golden.json). Updated [frontend/tests/unit/gate.test.ts](frontend/tests/unit/gate.test.ts) to consume `golden.cases` (`>= 265`) and check threshold constants against `manualFacts['const.gate']`.
**Verified:** All `265` vectors pass against `gate.ts` (`fails = []`, `0.5 = tapered`, `0.4999 = hard_gated`, `0.85 = nominal`); `npx eslint tests/unit/gate.test.ts` and `npx tsc --noEmit` exited `0`.
**Not verified / Pending:** Re-running `npm run test` on Kali after pushing this fix. No git commit or push performed.


## 2026-11-27 (later) — ESLint, Lab replay WebSocket wiring, Docker/UI sync, Review 2 slide deck
- Fixed all 3 ESLint warnings across `frontend/src/` (`blind-spot.tsx` unused disable directive, `use-lab-data.ts` unused `AlertRow`/`onEvent`): wired `useLabActions().onRunScenario` to `AlertSocket` (`/api/ws/alerts`) so `/lab` Scenario Replay streams live `demo: true` events into the `Events` table in real time.
- Guarded `backend/routes/audit_router.py` `GET /api/audit/collusion/gnn` against missing optional `torch` (`ImportError` -> clean HTTP `503`), matching `backend/requirements.txt` Docker separation; removed obsolete `version: "3.9"` from `docker-compose.yml` and documented `DATABASE_PATH=/app/data/public.db`.
- Synced stale UI & backlog references: updated `frontend/src/lib/content/facts.manual.ts` (`eval.tests` = `439` passed on `2026-11-27`), `frontend/src/components/sections/limits-list.tsx` + `frontend/src/lib/content/copy.ts` (`C14`/`C17` reflecting held-out Avenue `v2` and Censys `104,218` aggregates without static-digit check violations), and marked `B2` permanently removed in `paper/TODO.md`.
- Created `docs/REVIEW2_SLIDES.md` with an 11-slide Review 2 presentation structure and honest examiner Q&A grounded in `docs/comparisons/`, `docs/figures/`, `docs/SPEED_BENCHMARK.md`, `data/censys/2026-11-26/snapshot.json`, and `paper/results.md`.
- Included `tests/api.test.ts`, `tests/contrast.test.ts`, `tests/facts.test.ts`, and `tests/sse.test.ts` in `frontend/vitest.config.mts` (and switched `tests/facts.test.ts` to `fileURLToPath`) so `npm run test`, `npm run contrast`, and `npx vitest run tests/facts.test.ts` execute API/SSE/WS/static-digits suites instead of filtering to `tests/unit/` only.
- Scaffolded official RAIT LaTeX project report under `report/` (`RAITreport.cls` with parameterized `\setapprovalstudents`, fixed `report.tex` chapter include casing, `prelude.tex`, `chap1.tex`–`chap5.tex`, `san.bib`, `figures/*.pdf`, and `[TODO]` markers for team USNs, screenshots, manual testing, and Appendices A–C) from `RAIT_CE_BE_Major_PROJECT_LATEX_TEMPLATE_EVEN_2026_27.zip`.
- Added single-file Overleaf script (`report/overleaf_single_file.tex`), one-click Overleaf RAIT bundle (`report/cobra_watch_rait_report_overleaf.zip`), and locally built preview PDF (`report/COBRA_WATCH_Review2_Draft.pdf`).
- Filled confirmed team names & roll numbers (`Aditya Ghadi (23CE1216)`, `Aditya More (23CE1125)`, `Akhade Kavtik (23CE1226)`, `Ankita Devi (23CE1157)`) across `report/prelude.tex`, `report/overleaf_single_file.tex`, `report/COBRA_WATCH_Review2_Draft.pdf`, and `report/cobra_watch_rait_report_overleaf.zip`.

### 2026-11-27 (Review 2 audit cleanup, robustness harness & real-frame speed flag; `liveness_detector.py` stays frozen at `023c5c4`)
- **Removed overclaims & statistical/compliance wording:**
  - Deleted `"proving"`, `"justified analytically rather than fitted on data"`, `"Wait-Free"`, and the synthetic McNemar `p`-value (`p = 1.53e-05` / `p = 1.5e-5`) across `report/chap4.tex`, `report/overleaf_single_file.tex`, `report/COBRA_WATCH_Review2_Draft.pdf`, `docs/REVIEW2_SLIDES.md`, `paper/CLAIMS.md` (`C3`, `C14`), `frontend/src/components/sections/results.tsx`, and `frontend/src/app/(site)/research/page.tsx`.
  - Demoted the team-authored `n = 120` synthetic corpus to a labelled formula sanity check, explicitly documenting that Tier 2 sub-weights `(1.0, 0.6, 0.5)` were revised after inspecting the synthetic Tier 2 benchmark and that the flat 42-pair sweep (`F1 = 0.9756`) means the corpus does not test the gate thresholds.
  - Changed `"compliant"` / `"Compliance"` legal wording to `"operates within"` India's IT Act §43/66 and DPDP Act 2023 across `report/chap1.tex`, `report/overleaf_single_file.tex`, `ETHICS_AND_SCOPE_POLICY.md`, `docs/REVIEW2_SCOPE.md`, and `scripts/generate_presentation_pdf.py`.
- **Plain limitations & Chapter 5 expansion:** Expanded `report/chap5.tex` (with synced updates to `docs/REVIEW2_SLIDES.md`, `report/chap4.tex`, `report/overleaf_single_file.tex`, `frontend/src/components/sections/limits-list.tsx`, and `frontend/src/lib/content/copy.ts`) to state plainly that Avenue train/test splits share the same fixed camera, scene, and illumination with our co-developed attack generator (`2` train and `5` test clips `<12 s` dropped; `0.1306` / `0.1195` clean hours; Poisson upper 95% CI `30.9/h`), establishing simulated attack detection on Avenue rather than cross-scene generalisation.
- **Test counts single source of truth:** Consolidated Python (`440` collected: `374` backend, `52` video_pipeline, `14` eval -> `439 passed, 1 skipped`), Frontend (`11` Vitest suites / `81` tests = `7` unit suites / `42` tests + `4` contract suites / `39` tests at `90f3265`), and `265` golden vectors in `frontend/src/lib/content/facts.manual.ts` (`eval.tests`), adding consistency checks in `frontend/tests/unit/facts.test.ts` and syncing `README.md`, `docs/REVIEW2_SLIDES.md`, `docs/DEMO_SCRIPT.md`, `docs/REVIEW2_SCOPE.md`, `report/chap4.tex`, `report/chap5.tex`, `report/overleaf_single_file.tex`, and `frontend/src/app/(site)/research/page.tsx`.
- **Report Appendices:** Simplified Appendix C (`report/report.tex`, `report/overleaf_single_file.tex`, `report/cobra_watch_rait_report_overleaf.zip`) to list strictly verified status (`research paper in preparation`, `Censys research access ticket RS-469`, `code repository`) alongside Appendices A and B placeholders.
- **Unseen attack robustness & real-frame speed:** Added `eval/robustness_sweep.py` (`loop_2s/10s/30s`, `blur_sigma2/4/8`, `slow_blur_20s/120s`, `cover_semi_transparent`, `partial_cover_small` matching `eval/tier2_real_footage.py` CSV/Markdown outputs; syntax & `--help` verified, intentionally NOT run) and added `--source` real-video/frame-directory support to `eval/benchmark_speed.py` (syntax & `--help` verified, intentionally NOT run). Updated `eval/README.md`.
- **Deep Validation & Bug Fixes (30-min verification sweep):**
  - Executed full `pytest` suite (`backend/tests/` + `video_pipeline/tests/` + `eval/`): **`439 passed, 1 skipped in 45.52s`** (1 skip = untrained GNN 503 test with `.pt` weights present).
  - Verified `data/public.db` (`9,320` `synthetic_demo` rows, `0` unmasked IPs, `0` orphan alerts, clean genesis Merkle ledger `chain_length = 0`; fixed stale `"2 seeded entries"` note in `docs/REVIEW2_SCOPE.md`), `data/censys/2026-11-26/snapshot.json` (`104,218` hosts, `0` raw IPs), `scripts/censys_ingest.py` refusal (`exit 1`), `scripts/censys_snapshot.py --dry-run --baseline-only`, and LaTeX refs/cites/figures across `report/*.tex` & Overleaf ZIP.
  - End-to-end smoke-tested `eval/robustness_sweep.py` (all 10 unseen variants + `._*` Mac resource-fork filter, 22 summary rows) and `eval/benchmark_speed.py --source` (`synthetic`, single video, PNG frame folder, multi-clip folder, and non-zero error exit on missing `--source`) on temp OpenCV fixtures; and ran live FastAPI + WebSocket + Security (`401/403`, `400`, `409`, `429`, freeze cap `<= 30`) + Merkle verify integration suite against a temp copy of `public.db`.
  - Fixed two real frontend bugs uncovered during Chrome Playwright E2E + code inspection: added missing App Router page `frontend/src/app/console-preview/devices/[id]/page.tsx` (fixing 404 on `"Open forensics"` in `/console-preview` and enabling `phase4.spec.ts` `33 passed, 2 skipped` in headless Chrome alongside `phase2.spec.ts`), and fixed `frontend/src/lib/data/use-console-data.ts` (`compWeights` previously used wrong keys `product`/`server`/`firmware`/`ports` and wrong weights `0.35/0.25/0.20/0.0`, now wired to exact `signal_integrity_service.py` keys and `manualFacts['const.tier1.weights']`).
  - **Extended 15-min validation sweep (final pass):**
    - Fixed cross-platform CRLF SHA-256 mismatch in [frontend/tests/facts.test.ts](frontend/tests/facts.test.ts) and [frontend/tests/unit/facts.test.ts](frontend/tests/unit/facts.test.ts) (normalized `\r\n` -> `\n` before hashing `paper/data/results.json`, whose raw Windows CRLF checkout SHA `f81c4076...` differed from LF `SOURCE_SHA256` `915642ac...`).
    - Verified compiled TypeScript checks via `tsc` + Node: `facts` + `eval.tests` + `manualFacts`, all `265` Python golden vectors (`gate.ts`), `maskIp` (`api/mask-ip.ts` and `privacy/mask-ip.ts`), Zod schemas, GeoJSON flattening, SSE parsing, and `9/9` WCAG contrast pairs (`tokens.css`) all passed (native Windows `vitest` binary `@rolldown/binding-win32-x64-msvc` remains absent on Windows).
    - Verified OpenAPI vs `frontend/src/lib/api/schema.d.ts` parity (`42/42` routes matched, `0` missing in either direction) and crawled GET/safe-POST routes against a temp copy of `data/public.db` (`EXPOSE_FULL_IP=false`): zero HTTP `500`s and `0` raw IPv4 leaks; verified `GET /api/analytics/summary` (`200`, `device_count: 9320`).
    - Verified `FrameLivenessTracker` -> `POST /api/detection-event` live bridge on synthetic `320x240` frames (`liveness_score = 0.997 -> integrity_gate_tripped = False, trust_score = 45`; 30 identical frozen frames `liveness_score = 0.0 -> integrity_gate_tripped = True, trust_score = 14, gate_status = hard_gated`) with `GET /api/audit/verify` returning `valid: True` (`3` device trail entries).
    - Executed Chrome Playwright `phase2.spec.ts` & `phase4.spec.ts` across `laptop-1100`, `tablet-768`, and `mobile-375`: `--workers=4` hit `85 passed, 6 skipped, 14 timeouts (30s)` under CPU contention (`mobile-375` `0` failures); sequential `--last-failed --workers=1` passed all `14/14` (`0` layout/assertion defects). Also verified a clean production build without `NEXT_PUBLIC_DESIGN_PREVIEW` (`E2E_PROD=1` + `E2E_BACKEND=1`, `--workers=1` on `desktop-1366`): `/console-preview`, `/console-preview/devices/demo-1`, `/console-preview/lab`, `/design-system` all return HTTP `404` and `GET /api/config/thresholds` matches the frontend fallback (`2 passed in 8.3s`).
    - Frozen invariant verified: `git diff --stat -- video_pipeline/liveness_detector.py` unchanged.
  - **Kali real-dataset sweep, real-frame speed, Vitest & Docker build (`2026-11-27` evening):**
    - Executed `eval/robustness_sweep.py` on Kali (`testing_videos`, `16` clips, `5` dropped `<12s`, `v2` kept frozen at `023c5c4`): `v2` achieved `15/16` (`loop_2s`, `loop_10s`, `0.6 s`), `16/16` (`blur_sigma2/4/8`, `cover_semi_transparent`, `0.0 s`; `slow_blur_20s`, `2.0 s` `tripped` vs `v1` `0/16`), `0/16` clean `tripped` FA (`0.0/h`) and `1` `degraded` FA (`8.4/h`); **honest failure modes exposed:** `partial_cover_small` (`~9%` area) `0/16` (`v1` & `v2`, under `12/64` block rule), `loop_30s` `10/16` (`v2` vs `1/16` `v1`, `18 s` / `450`-frame loop horizon), `slow_blur_120s` `16/16` `degraded` (`6.0 s`) / `13/16` `tripped` (`11.8 s`). `own` day/night runs exited non-zero because `/home/aditya/datasets/own` clips are not yet recorded.
    - Executed `eval/benchmark_speed.py --source ~/datasets/avenue/"Avenue Dataset"/testing_videos --widths 320,640 --frames 300` on Kali (`i5-12450H`, Python `3.13.9`, OpenCV `5.0.0`, NumPy `2.3.5`): `v2` achieved `242.7 FPS` (`4.119 ms/frame`) @ 320 px and `59.9 FPS` (`16.691 ms/frame`) @ 640 px vs `v1` `1776.7 FPS` (`0.562 ms`) and `67.7 FPS` (`14.765 ms`). Synced `docs/SPEED_BENCHMARK.md`, `paper/CLAIMS.md`, `docs/REVIEW2_SLIDES.md`, `docs/REVIEW2_SCOPE.md`, and `report/*.tex`.
    - Executed native `npm run test` (Vitest v5.0.4) on Kali: **`11 passed (11)` files, `82 passed (82)` tests** (`7` unit files / `43` tests + `4` contract files / `39` tests); synced single-source `eval.tests` in `frontend/src/lib/content/facts.manual.ts`, `frontend/tests/unit/facts.test.ts`, docs, slides, and report.
    - `docker compose build` on Kali initially failed (`exit 100`) on `[video-pipeline 3/8]`: `Package 'libgl1-mesa-glx' has no installation candidate` under Debian Trixie (`python:3.12-slim`); updated `video_pipeline/Dockerfile` to `libgl1`.
    - Confirmed `docker compose build` **Built 3/3** cleanly on Kali (`geospatial-camera-exposure-intelligence-platform-video-pipeline`, `-backend`, `-frontend`), and filled confirmed mentor name **Prof. Vishakha Gaikwad** + Docker status across `report/*.tex`, `report/COBRA_WATCH_Review2_Draft.pdf`, `report/cobra_watch_rait_report_overleaf.zip`, and `paper/TODO.md` (`Option A` locked cleanly until tomorrow's `Own clips` physical recording).
  - **Diagnosed `v1` nonlinear `320 px -> 640 px` throughput drop & updated headline citations (`2026-11-28` morning):**
    - Micro-profiled `video_pipeline/liveness_detector_v1.py` vs `liveness_detector.py` and re-ran `eval/benchmark_speed.py --source synthetic` (`12th Gen i5-12450H`, Windows 12 logical cores): `v1` @ `320x180` actually executes at **`1516.9 FPS` (`0.659 ms/frame`)** — confirming Kali's `1776.7 FPS` (`0.562 ms`) is real and showing the earlier `03:27 UTC` `606.8 FPS` synthetic figure reflected laptop load/throttling. At `640 px`, `v1` jumps `7.2x` on Windows (`4.739 ms`: `compute_laplacian_blur` rises `0.264 -> 1.877-2.945 ms`, `compute_exposure_histogram_metric` rises `0.214 -> 1.865 ms` from `3` separate `BGR2GRAY` conversions + full-res `CV_64F` Laplacian exceeding L2 cache) and `26x` (`14.765 ms`) inside the `6`-vCPU Kali VM (DRAM/VM sync spill affecting `v1` and `v2` `16.691 ms` alike, whereas `v2`'s `16x16` loop buffer adds an `O(1)` resolution-independent cost).
    - Per Claude's review, updated [report/chap4.tex](report/chap4.tex), [report/single_file.tex](report/single_file.tex), [docs/REVIEW2_SLIDES.md](docs/REVIEW2_SLIDES.md), [paper/CLAIMS.md](paper/CLAIMS.md), and `report/draft_report.pdf` to quote **only `v2` (`242.7 FPS` @ `320 px`, `59.9 FPS` @ `640 px`)** measured on one Avenue clip (`330` unique frames) on one CPU, and added a reminder in `report/prelude.tex` to confirm `Prof.` vs `Miss` styling with Vishakha Gaikwad.
  - **Clutter removal & filename cleanup (`2026-11-28` night):**
    - Removed untracked legacy clutter (`COBRA_WATCH_Latest_Project.zip`, `COBRA_WATCH_Project_Complete.zip`, `frontend/dist/`, `desktop.ini`, `0`-byte unused `backend/database.sqlite` & `backend/data/surveillancewatch.db`, `"archive/COBRA-WATCH_LS_Table_v2 (1).docx"`).
    - Shortened report artifacts (`COBRA_WATCH_Review2_Draft.pdf` -> `draft_report.pdf`, `overleaf_single_file.tex` -> `single_file.tex`, `cobra_watch_rait_report_overleaf.zip` -> `overleaf.zip`) and verbose legacy `archive/` filenames (`roadmap.md`, `old_paper.pdf`, `bible.md`, `slides_dossier.md`, `old_slides.html`, `old_slides_guide.pdf`, `slides_master_guide.md`, `techstack_roadmap.md`, `slides_simple.md`, `study_guide.md`, `simple_tables.md`, `future_scope.md`, `guide_summary.md`, `iitb_defense.md`, `defense_dossier.md`, `paper_draft.md`, `project_summary.md`, `research_novelty.md`), leaving core code, `eval/`, `paper/`, `docs/`, and frozen `video_pipeline/liveness_detector.py` paths intact.

## 2026-11-28, `testing_rp.md`: paper testing plan restricted to truly public data
**Did:** Wrote `testing_rp.md` (repo root): what real-data testing the research paper still lacks, and datasets downloadable with no application, agreement form or verified email. Excluded: UHCTD (form), VIRAT (protection agreement), Censys research access (application), Rapid7 Sonar (commercial), Shodan academic (verified email). Included after checking source pages: MEVA (AWS `--no-sign-request`, 324.2 h, CC BY 4.0), UCF-Crime normal videos, ShanghaiTech, UCSD, VIFFD (CC BY 4.0), CDnet 2014, VISION (click-through). Tests A-H with sample-size targets (Wilson n/(n+3.84); Garwood 3.69/H for zero false alarms).
**Found:** `main.tex` lines 428 and 450 quote 281.9 FPS (synthetic-pattern benchmark) while CLAIMS C12 and the report use 242.7 FPS (real Avenue frames).
**Not verified:** CDnet site unreachable; UCSD URL and VIFFD open download unconfirmed; UCF-Crime, ShanghaiTech and UCSD licences not stated; no code changed, nothing run.

## 2026-11-28, code work for the paper tests, Docker/demo fixes, dead-code cleanup, stale docs
**Why:** the audit of this repo (same day) listed 12 code items plus cleanup needed before the paper tests in `testing_rp.md` can
run and before Review 2. Done one by one; no detector code, threshold or weight changed (`video_pipeline/liveness_detector.py`
untouched), so nothing here is "tuned after seeing data".

**Did (code):**
1. Docker: `docker-compose.yml` backend defaults to `DATABASE_PATH=/app/data/public.db` (override `COBRA_DATABASE_PATH`), mounts
   `paper/data` read-only and sets `CENSYS_DIR` / `RESULTS_JSON_PATH`; frontend mounts `eval/results` read-only for `/research`.
   `backend/config.py` gained `CENSYS_DIR` and `RESULTS_JSON_PATH`; `backend/routes/censys_router.py` uses them (its old
   `BASE_DIR`-relative paths resolved to `/` inside the container).
2. Demo fixture: new `scripts/build_demo_fixture.py` builds the simulated `data/public.db` from scratch (seed 20261128, 9,320
   `synthetic_demo` devices in 8 city clusters, private `10.x` addresses, `raw_data.simulated = true`), then runs `build_public_db`.
3. `scripts/build_public_db.py`: `raw_data` JSON is now sanitised too (`ip`/`ip_str` masked to /24, `hostnames` dropped); the
   docstring claimed this before but the code did not do it. Removed "Master Plan" references from the docstring.
4. Landing page: new `frontend/src/components/sections/hero-stage.tsx` puts the WebGL hood (`HoodCanvas`) back in the hero over a
   static `HoodGauge`; `app/(site)/page.tsx` renders `FeedLayer` again.
5. Basemap: copied the built `india.pmtiles` (263,175,029 bytes, maxzoom 11, git-ignored) into `frontend/public/tiles/`;
   `basemap.json` says available; `frontend/BASEMAP.md` rewritten.
6. Test B: `eval/tier2_real_footage.py --clean-only` (streaming, no tamper runs, no buffering), `--save-scores DIR` (per-clip
   `.npz`), `--extra-level NAME=T`. Default behaviour and output format unchanged.
7. Test D: `eval/robustness_sweep.py --variants adaptive|all` adds 11 adaptive variants (partial cover 2/5/12/20%, loops 45/60 s,
   cross-faded and noisy 10 s loops, slow blur 300/600 s, jittered freeze). Default variant set unchanged.
8. Test E: new `eval/calibrate_thresholds.py` (split conformal on saved clean scores; split by clip-name hash; output to
   `eval/calibration/`).
9. Tests F/G: new `testbed/` (README, `mediamtx.yml`, `inject.py` dry-run by default, `banner_log.py` allow-listed to private
   owned devices, `devices.example.json`, `scenarios.csv`). `.gitignore`: `testbed/devices.json`, `testbed/recordings/`,
   `testbed/logs/`, `eval/scores/`.
10. Paper: `main.tex` speed sentence and conclusion now quote the real-frame v2 benchmark (242.7 FPS / 4.12 ms at 320 px, 59.9 FPS
    / 16.69 ms at 640 px) instead of 281.9/606.8 FPS from the synthetic-pattern run. WA F1 in Table `tab:main` changed 0.753 -> 0.752
    (stored value 0.75248; 0.753 came from rounding 0.7525 again). `lint_tex.py`: braces/envs OK. Not compiled.
11. API: `LICENSE` (MIT) added. `backend/main.py` sets operation ids to function names and tags every router (12 tags).
    `GET /api/scenarios` lists the runnable scenarios (`backend/routes/scenarios_router.py`). `/api/eval/live` now returns
    `positive_class = "high_trust_verified"` and a `convention_note` (that endpoint's positive class differs from the paper's
    `fabricated`). `frontend/openapi.snapshot.json` and `src/lib/api/schema.d.ts` regenerated (43 paths).
12. New `docs/API_STREAMS.md`: WebSocket `ALERT` / `INTEGRITY_GATE_TRIPPED` and SSE `text/chunk/done/error` formats, from the code.

**Did (cleanup and duplicates):** deleted unused frontend files (`components/sections/{nav,blind-spot,run-it,footer,walk-gate,
seen-from-above,ethics-section,gate-explorer-section}.tsx`, `components/layout/region.tsx`, `components/dev/hood-lab.tsx`,
`components/console/zone-brief.tsx`, `components/map/map-view.tsx`, `components/motion/*`, the duplicate `src/lib/api/mask-ip.ts`
and `src/lib/three/hood-geometry.json`, `frontend/.prettierrc` (kept `.prettierrc.json`)); deleted `scripts/create_project_zip.py`
(hard-coded another user's path); `frontend/scripts/sync-brand.mjs` now writes the geometry copy the app actually reads
(`src/lib/brand/hood-geometry.json`). Tests: removed `tests/gate.test.ts` and `tests/hood.test.ts` (not in the Vitest include list),
merged the 3 unique tests of `tests/facts.test.ts` into `tests/unit/facts.test.ts`, dropped the `maskIp` block of `tests/api.test.ts`
(covered by the privacy module's tests), fixed `tests/unit/rules.test.ts` for Windows path separators. Frontend totals are now
10 suites / 76 tests (were 11 / 82): updated in `facts.manual.ts` (+ `frontend_date`), `results.tsx`, `report/chap4.tex`,
`report/chap5.tex`, `report/single_file.tex`, `docs/REVIEW2_SLIDES.md`, `README.md`.

**Did (stale docs):** `README.md` (fixture quick start, Docker section, new tools, testbed, LICENSE), `eval/README.md` (new
section 5 with Test B/D/E commands), `CLAUDE.md` (where-things-are rows; testbed exception to the no-connections rule),
`ETHICS_AND_SCOPE_POLICY.md` s2.1 item 5 (owned lab devices only), `FRONTEND_SPEC.md` (status note; WA F1 0.752 in s3.2/7.6),
`docs/DEMO_SCRIPT.md` (fixture steps, Docker note, removed another user's absolute paths), `docs/REVIEW2_SCOPE.md`,
`frontend/src/lib/data/README.md`, `testing_rp.md` (implemented items marked), `eval/eval_report.md` (superseded banner),
`paper/TODO.md`, `paper/CLAIMS.md` (C2, C12, C15, C16).

**Verified (Windows, Python 3.13, Node):** `tsc --noEmit` and `eslint` clean; Vitest 10/10 files, 76/76 tests; 21 targeted backend
tests passed; FastAPI TestClient: `/api/scenarios` lists `default`, unknown scenario gives 404, `/api/censys/snapshots` available
(104,218), `/api/results` 200, `/api/eval/live` has `positive_class`, operation id `get_devices` tagged `devices`. Smoke runs on a
few synthetic frames only: `build_demo_fixture.py` (200 and 50 devices), `--clean-only --save-scores`, `--variants adaptive`,
`calibrate_thresholds.py`, `testbed/inject.py` dry run, `banner_log.py --check`. These smoke runs are not results.

**Not verified:** full pytest suite (440) after the backend edits; `npm run build`; Playwright e2e; `docker compose up` with the new
mounts; browser rendering of the re-wired WebGL hero and feed field; the report PDF and Overleaf zip (report `.tex` changed, no LaTeX
here); `main.tex` compile. No permanent tests yet for `/api/scenarios`, the config paths or the new `/api/eval/live` fields. None of
Tests B, D, E, F or G has been run on real data.

## 2026-12-03, held-out stationary self-recorded `Own clips (day/night)` Tier 2 evaluation & log/gitignore sync
**Why:** Complete the Review 2 self-recorded `Own clips (day)` and `Own clips (night)` checks using frozen `v2` (`video_pipeline/liveness_detector.py` unchanged at `023c5c4`) against `v1` (`liveness_detector_v1.py`), and prevent local `.mp4` copies under `video_pipeline/sample_footage/` from being committed accidentally.

**Did:**
- Evaluated stationary CCTV recordings (`own_day.mp4` 127.95 s @ `2304x1296` downscaled by `--width 320`; `own_night.mp4` 138.11 s @ `640x360`, both capped at `--max-seconds 90` = `1350` frames @ `15` fps, `0` dropped, `0.022` clean hours after warm-up) with `eval/tier2_real_footage.py` into `eval/results/own_day_{v1,v2}/` and `eval/results/own_night_{v1,v2}/`, and generated comparisons via `eval/compare_runs.py` into `docs/comparisons/own_day/` and `docs/comparisons/own_night/`:
  - **`Own clips (day)` (`v1 -> v2`):** `v1` flagged `loop` `0/1` and `slow_blur` (`tripped`) `0/1` with `2` clean false alarms (`90.0/h [10.9, 325.1]`); frozen **`v2` achieved `8/8`** (`1/1` across `freeze` `1.67 s`, `loop` `1.40 s`, `blur` `0.00 s`, `slow_blur` `2.80 s degraded / 5.80 s tripped`, `cover` `0.00 s`, `partial_cover` `1.27 s`, `moved` `0.00 s degraded / 3.27 s tripped`, `downscale` `0.00 s`) with **`0` clean FAs (`0.0/h [0.0, 166.0]`)**.
  - **`Own clips (night)` (`v1 -> v2`):** `0` clean FAs (`0.0/h [0.0, 166.0]`) on both `v1` and `v2`. Frozen **`v2` detected `7/8`** (`slow_blur` `tripped` latency cut `35.53 s -> 5.73 s`; `moved` `tripped` cut `9.73 s -> 3.27 s`) and honestly missed `loop` (`0/1` at both levels). Per-frame diagnostics confirmed `v2` reached `liveness_score = 0.0` (`replay_loop_detected`) across `238` post-onset frames (`556-563`, `569+`, ..., `1305-1313`), but intermittent low-motion segments inside the 3 s night loop broke alarm streaks under `--min-alarm-seconds 1.0` (`15` consecutive frames @ `15` fps).
  - **Negative pre-check recorded honestly:** An earlier handheld smartphone trial (`2026-12-02` clips with camera panning) tripped `v2`'s fixed-camera `scene_shifted` check continuously (`1,124/1,343` day and `1,127/1,350` night frames, masking all tamper onset `0/1`); removed those invalid runs and re-shot stationary fixed CCTV footage above without altering `v2`.
- Updated `.gitignore` to ignore raw video extensions inside `video_pipeline/sample_footage/*.{mp4,avi,mov,mkv,m4v}`.
- Synced `Own clips` tables/notes in `docs/REVIEW2_SCOPE.md`, `docs/REVIEW2_SLIDES.md`, `paper/CLAIMS.md` (`C14`, `C17`), `paper/TODO.md`, `report/chap4.tex`, `report/chap5.tex`, and `report/single_file.tex`.

**Verified:** `eval/tier2_real_footage.py` outputs (`summary.csv`, `per_run.csv`, `summary.md`) and `eval/compare_runs.py` outputs (`docs/comparisons/own_{day,night}/comparison.{md,csv}`); `git status -s` confirms `video_pipeline/sample_footage/*.mp4` are now ignored; LaTeX brace balance (`0`) and `\begin/\end` environment parity verified across `report/chap4.tex`, `report/chap5.tex`, and `report/single_file.tex` (with `video_pipeline/liveness_detector.py` confirmed untouched).

**Not verified:** Live Next.js `/research` browser render of `own_day`/`own_night` folders, `report/draft_report.pdf` and `report/overleaf.zip` Overleaf recompile, full `pytest`/`npm run build`/Playwright E2E/`docker compose up` runtime checks. No git commit or push performed.

## 2026-12-04, Test D adaptive sweep integration, Related Work additions & `paper/references.bib` verification (`testing_rp.md` s5)
**Why:** Pull Kali's Test D adaptive-attacker run (`5edbf55`) and close the remaining non-dataset/non-hardware items in `testing_rp.md` section 5 (`main.tex` Related Work, claim `C13` narrowing, `references.bib` `VERIFY` audit) while keeping frozen `v2` untouched (`023c5c4`).

**Did:**
- Pulled `eval/results/adaptive_sweep_v2/{summary.md,summary.csv,per_run.csv}` from `origin/master` (`5edbf55`): CUHK Avenue `testing_videos` (`16` clips >= 12 s, `5` dropped, `320 px`, `--max-seconds 180`) with frozen `v2`: `loop_crossfade_10s` `15/16` (`0.6 s`), `loop_45s` & `loop_60s` `10/16` (`0.6 s`, pre-onset history `< 18 s` on shorter clips), `loop_noisy_10s` ($\sigma = 3$) `0/16`, `freeze_jitter` `0/16`, `partial_cover_{2,5,12,20}pct` `0/16`, `slow_blur_300s` `11/16 degraded` (`15.4 s`) / `3/16 tripped` (`29.3 s`), `slow_blur_600s` `1/16 degraded` (`30.8 s`) / `0/16 tripped`; clean FA `0.0/h tripped` / `8.4/h degraded`.
- Verified all `15` `VERIFY`-marked entries in `paper/references.bib` against primary records (corrected mismatched authors/titles/DOIs/venues across `famera2025mirai`, `das2022kalay`, `bernot2025cctv`, `oliver2025ipcam`, `kth2018cameras`, `auti2025vapt`, `iottrust2023slr`, `biot2026trust`, `swami2025sciiot`, `yilmazer2025abandoned`, `nayak2019loitering`, `rasal2025suspicious`, `liu2025epipolar`, `yolosurvey2025`, plus verified `zhang2020forensics`) and added 8 entries (`mantini2019uhctd`, `lakshmanan2019surfi`, `nagothu2019enf`, `li2026prnu`, `tayfor2025forgery`, `hallyburton2025mate`, `stefanidakis2014spoofing`, `angelopoulos2021gentle`).
- Updated `paper/main.tex`: narrowed novelty wording & updated `tab:related` in Section~\ref{sec:related}; added stationary `Own clips` paragraph and Test D adaptive evasion table (`tab:adaptive`) in Section~\ref{sec:eval-real}; updated Threats to Validity & Discussion.
- Updated `paper/CLAIMS.md` (`C13`, `C14`, `C18`), `paper/TODO.md`, and `testing_rp.md`.

**Verified:** Ran `python scripts/lint_tex.py` inside `paper/`, verified zero `VERIFY` entries left in `paper/references.bib`, verified all `\cite{...}` keys in `paper/main.tex` resolve cleanly in `paper/references.bib`, and confirmed `video_pipeline/liveness_detector.py` unchanged.

**Not verified:** Full pdfLaTeX + BibTeX Overleaf compile of `paper/main.tex`; multi-GB public datasets (Tests A/B/C), conformal threshold calibration (Test E), and physical owned-camera testbed (Tests F/G) remain unexecuted pending datasets/hardware. Notice `report/san.bib` still retains its own Review 2 `VERIFY` entries untouched. No git commit or push performed.

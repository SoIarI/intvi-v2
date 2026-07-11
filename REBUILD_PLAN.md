# Visit Intelligence Rebuild Plan (intvi-v2)

This repo is the full rebuild of Visit Intelligence (`github.com/SoIarI/Intvi`), consolidating three separate planning docs written in that repo — `REBUILD_PLAN.md` (backend migration), `FRONTEND_TECHSTACK_PLAN.md` (frontend stack), `APPIFY_PLAN.md` (PWA/native) — into one execution plan.

The old repo stays live and deployed (`soiari.github.io/Intvi/`) throughout this work — this is a from-scratch rebuild in a new repo, not an in-place migration, so the current app keeps working for the team the whole time. Cut over only once this repo reaches parity.

**Status: planning only. Do not start Phase 1 implementation work until explicitly confirmed.**

## Current state of the app being replaced

- Single `index.html` file, vanilla JS, `localStorage`-only (~20 storage keys), no auth, name-string joins instead of ids, ~4000+ lines.
- Deployed statically on GitHub Pages ("legacy" build, serves the repo root directly).
- Sibling app Visit Agent (`github.com/SoIarI/visitagent`) is a separate, smaller field-capture tool that will eventually write directly into the same backend this rebuild connects to.

## Target stack

- **Frontend**: Vue 3 (Composition API) + Vite + Pinia (state) + Vue Router.
- **Backend**: Supabase (the `team-suite` project) — schema already defined in `phase-0-prompt.md`/`0001_init_schema.sql` in the old repo (`people`/`zones`/`outlets`/`visits`/`assignments`/`attendance`/`leave_requests`/`candidates`/`departments`/`leave_types`/`onboarding_template`), extended in Phase 5 below for features that schema doesn't cover yet.
- **Deployment**: GitHub Actions build → GitHub Pages, replacing the old repo's "serve root directly" legacy Pages setup.
- **PWA**: `vite-plugin-pwa` once the Vite shell exists; native wrapper (Capacitor) deferred until a concrete need shows up.

## Why rebuild in a new repo rather than in place

The id-based rewrite (name-string joins → `person_id` etc.), the framework migration, and the backend migration are each individually substantial. Doing all three at once in-place risks a long stretch of a broken or half-working app for a team that depends on it daily. A fresh repo lets the old app keep running unmodified as the fallback the whole time, and lets the rebuild be validated module-by-module before any cutover decision.

## Phase 0 — Reference material (done)

- Schema + RLS already defined (`phase-0-prompt.md`, `0001_init_schema.sql`, both in the old repo) — apply to an actual Supabase project as the first real step here, if not already applied.
- The three planning docs already written in the old repo stay there as the historical record; this document is the working synthesis for actually building the rebuild.

## Phase 1 — Frontend + connection scaffold

- Vite project set up with Vue 3 + Pinia + Vue Router.
- Supabase JS client wired in (URL/anon key — safe to embed client-side, RLS is the actual gate, unlike a bot token).
- Real login screen (Supabase Auth), mapping the logged-in user to a `people` row via `auth_user_id`.
- No feature parity yet — this phase only proves the stack, auth, and a basic connected read/write round-trip.

## Phase 2 — Shared roster data (People, Zones, Departments, Leave Types)

- First real feature migration: read/write these against Supabase.
- This is also where the id-based rewrite has to happen for real — every place the old app matched by `person === name` needs `person_id` here from day one. This rebuild has no legacy name-string code to carry over, so build it right from the start rather than "migrating" a pattern that was already a known compromise.
- Validates the Pinia store + Supabase pattern every later module reuses.

## Phase 3 — Outlets + Visits (the Visit Agent connection point)

- Outlet matching ported from the old app's `findMatchingOutlet` — exact normalized-name match, not fuzzy — critical so this app and a rebuilt Visit Agent can't create duplicate outlets writing to the same table.
- Import Visits / Review Queue rebuilt on top of Supabase writes instead of `localStorage`.
- Once this lands (and whenever Visit Agent's own rebuild reaches its equivalent phase), the two apps are genuinely connected: a visit Visit Agent submits shows up here with no manual paste step.

## Phase 4 — Remaining Phase-0-schema modules

- Zone-based Shift Roster (`assignments`), Attendance, Leave Requests — schema already supports all three as-is from Phase 0.

## Phase 5 — Schema extension for everything Phase 0 didn't cover

- New tables needed for features the old app grew after the original schema was written: shift types/shift assignments/weekly shift defaults (HR clock-in timings), tasks, day reports.
- Decisions needed here, not just new tables: `software_colors` (probably a settings JSON column, not its own relational table), `telegram_config` (a credential — needs its own RLS-locked admin table, or stays client-local; it doesn't just get copied into a shared table as-is), Day Logger data (personal timesheet-like — decide whether it belongs in the shared backend at all).
- Every remaining view from the old app — HR's sub-tabs, Software Dominance (including its inline color pickers), Day Logger, Settings, Intern Summary (including its downloadable report with daily breakdown), Outlets (filters, pagination, CSV export) — gets rebuilt here as Vue components/Pinia stores against this now-complete schema.

## Phase 6 — PWA

- `vite-plugin-pwa`: manifest + service worker once Vite exists — can start as early as Phase 1, doesn't need to wait for later phases, since it's about the app shell, not per-module data.
- Icon/mark: doesn't exist anywhere for this app yet — a real design task, not a config detail.
- Offline data strategy (cached reads, queued writes) built module-by-module, in the same pass as each module's Phase 2-5 migration — not bolted on afterward. Priority order by actual field risk: Clock In/Out and visit logging first; zone drawing, CSV export, and Settings last (inherently desktop, inherently connected).

## Phase 7 — Cutover

- Once every module is at parity and confirmed working end-to-end against real Supabase data, this repo becomes the live app. The old repo's Export/Import JSON Backup feature is the one-time seed mechanism for pushing any team member's still-local data into the shared backend before cutover.
- The old repo (`Intvi`) stays archived/read-only afterward rather than deleted, as the historical record of the original build and its planning docs.

## Phase 8 (optional, later) — Native wrapper

- Capacitor, only once Phase 6 is solid, and only if a concrete feature needs a capability a PWA can't cover (background GPS, biometric login, reliable native push, camera). Real ongoing cost (store fees, review lag, a per-platform build pipeline) — don't start this speculatively.

## Ground rules

- **No half-migrated state within a phase** — each phase leaves the rebuild fully working end-to-end for what it covers before the next one starts.
- **Match the old app's actual, verified behavior**, not how a feature "should" work in the abstract — the exact-normalized-name outlet matching, the weekly-shift-default-with-override model for Clock In/Out, and the filter/pagination/CSV export patterns on Outlets are all real, already-shipped decisions worth preserving, not blank-slate redesigns.
- **No added scope** — this is a rebuild of what exists (plus PWA installability), not an opportunity to add unrelated new features. New feature requests during the rebuild get evaluated on their own merits, same as they would against the old app.

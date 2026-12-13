# Project memory

## Product intent & audience

- "Mini Cookies" Agency Admin Portal + Creator (Model) Portal — internal admin tool plus a creator-facing portal for a talent/creator agency; not public-facing.
- All 9 Admin sections complete: Dashboard, Statistics, Payouts, Schedule, Staff, Onboarding, Competitions, Library, Tasks.
- Model Portal complete: all 9 routes built — onboarding, streaming, off-platform, subscriptions, settings, competitions, credentials, library, meetings.
- `/model-overview` is the per-creator admin summary page: displays every item, setting, note, payout detail, and uploaded file a model enters anywhere in the Model Portal, for the selected model, with live sync on saves, cross-tab `storage` events, and window focus.
- **Post-audit `/model-overview` coverage (zero-omission standard):** identity/onboarding/bio, equipment/toys/space/outfits, boundaries & geo-blocks, streaming schedule + platform setups, full platform-folder content vault (browse/preview/download), off-platform activity & fan calls (including per-call notes), subscriptions/PPV/custom orders, financials/payouts/goals, notes/ideas/meetings/competitions, credentials/logins/2FA, and a collapsible **Raw Model Record Inspector** card listing every raw key/value stored for the model across snapshot + localStorage — future-proofs against unmapped fields.
- Audit fixes: model identifier binding normalized (records always attach to the exact selected model); agency revenue entries from admin Statistics now render; competition pills show real competition titles instead of ID fragments; fan-call notes visible on admin side.
- `/model/credentials` ("Credentials Vault"): 5 Quick Links tiles (Streaming Logins, Off-Platform & Social Logins, Subscription Page Logins, Verification & 2FA Status, Security & Access Notes). Masked entries with Show/Hide/Copy; never store actual secrets in memory.
- `/model/competitions` reads shared competitions data; persists joined state, reward claims, strategy notes; no fabricated runs/rankings/winners.
- `/model/library`: header + instant search + 6 Quick Links tiles; 15 pre-loaded agency starter guides; resource cards; full-screen mobile reader; local `.txt` download; Save/Bookmark persisted.
- `/model/meetings`: schedule sheet with Meeting Type/Platform pills, date/time pickers; Upcoming/Past tabs; Reschedule/Mark Completed/Cancel actions.
- Model drawer has a "Viewing as" creator selector pill (Dashboard roster, defaults to Guest empty state). Drawer label for `/model/settings` is `Settings & Preferences`.
- Strictly no fabricated data — user-created records start zero/empty; derived figures from real data only.

## Brand personality & voice

- Minimalist, modern dark-mode SaaS aesthetic; crisp and understated rather than decorative.
- Wordmark "Mini Cookies." with the trailing period accented in pink.

## Visual design & UX direction

- Palette: pure black (#000000) canvas; elevated cards #0A0A0A / #111111 with thin subtle borders; deep pink (#FF1493) accent for active states, primary actions, highlights, pills, progress bars; white primary text; muted gray (#888888) secondary labels. Design system must not be altered.
- **Model Portal UX standard:** mobile-first, single-column centered layout, generous padding; body 16–18px, headings 22–26px bold; buttons/inputs/cards ≥48–56px tall; no dense tables or tiny text.
- **Quick Links action-tile pattern** (off-platform, subscriptions, settings, competitions, credentials, library): header + 2-col (mobile) / 3-col (desktop) grid of dark tiles with rounded colored icon badges, bold title, 1-line subtitle; tiles open dedicated sub-views with `← Back` header. Strictly group items by platform/category/status in sub-views.
- Top header: Menu toggle + wordmark left; `Admin`/`Model` role switcher pill + Logout right. Shared left drawer with pink active highlight; hosts "Snapshot data" controls (Export/Import Snapshot JSON, Reset to Repo Snapshot).
- Admin page pattern: pink primary + secondary config action → filter bar → KPI row → breakdown/ledger cards → detail drawer/modal. `/model-overview` follows the `/statistics` card-grid UI (filter/selector bar, KPI tiles, clean card grid — no scattered drawers or extra sub-pages).
- Platform rosters: Streaming = Stripchat, Chaturbate, MyFreeCams + 2 optional; Off-Platform = WhatsApp, Telegram, Snapchat + 2 optional; Subscription = OnlyFans, Fansly + 2 optional; optional names sync via shared `minicookies_platform_config` key.
- `/model/subscriptions`: 6 tiles — Subscription Vault, Scripts & PPV Flows, Custom Fan Orders, Feed & Promo Ideas, Page Notes & Rules, My Ideas.
- `/model/settings`: 5 tiles — My Profile & Bio, Payout Method & Details, Equipment/Toys & Space, Privacy & Content Boundaries, Notifications & App Preferences; big pink save buttons with saved-confirmation feedback.
- `/model-overview` Content Vault card: grouped Category (Streaming/Off-Platform/Subscriptions) → Platform → Folder, item counts per folder, category filter pills, per-folder search, type filters (photo/video/audio/text), breadcrumbs. Previews: image render, inline video/audio players, icon-card fallback; details modal with large preview + metadata; per-item and per-folder Download buttons.

## Decisions, constraints & rationale

- Stack: Vite + React, Tailwind, lucide-react icons, `@/` alias (per `.bolt/prompt`). React Router; `/` → `/dashboard`; role gating via route-based navigation.
- **Repo-backed JSON snapshot system (current persistence layer):**
  - `src/data/projectSnapshot.json` is the primary baseline for ALL non-media project data. Zero Supabase calls, zero network requests, no `.env` references.
  - Session live updates mirrored to `localStorage` under `minicookies_*` keys (scoped per creator/preview profile); "Reset to Repo Snapshot" clears session changes back to baseline.
  - Export/Import Snapshot JSON via drawer; media previews via `URL.createObjectURL` (session-only, not snapshot-persisted).
  - Null-safe helpers (`safeTrim`, `safeArr`, `safeObj`, `[]`/`{}` fallbacks) for all field access — snapshot load, model switching, and rendering never throw; used throughout `/model-overview`.
  - Snapshot store is a shared module (`getSnapshot()` exposes `.kv` and `.tables`): admin table engine, all model-portal libraries, payout-stage/admin-notes helpers, onboarding tables read/write through it.
- **Unified vault collector:** a data-layer builder aggregates every uploaded item from all three portal vaults into one list consumed by `/model-overview`'s Content Vault card. Any new Model Portal feature must register its items with the vault builder to appear there.
- **Model identifier binding:** audit normalized model keys (`id`/`email`/`handle`/`stageName`/active-model key) so records saved in Model mode or preview always bind to the exact model on `/model-overview`.
- **Download helper:** downloads the real file for valid data URLs/live URLs; on expired session blob URLs falls back to a clean `.json` metadata record, with status feedback and zero crashes.
- **Payment/payout sync:** `/model/settings` writes payout details (method, holder name, destination/account, currency, status) in the exact key/shape `ModelStatistics.tsx` and `/model-overview` payout cards read; save gated on required fields; appears live on `/model-overview` and admin payout views.
- Dashboard (`Dashboard.tsx`) locked; creator roster (Sara, Amy) drives creator selectors. Never modify completed pages — build new features via new files + drawer/router updates; Model Portal page UIs were left untouched by the audit.
- Off-Platform Content Folder structure (exact order): L1 platform folders → L2: Morning/Daily/Night Selfies-Photos, Lifestyle Photos, Morning/Daily/Night Selfies-Videos, Lifestyle Videos, Voice Notes, then VIPs and Whales (each L3: Photos, Videos, Custom Content, Voice Notes). Coaching Description bullets + expandable `Detailed Description` per folder.
- Upload metadata rules (shared): stan…
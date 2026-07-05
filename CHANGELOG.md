# Changelog — Claude Usage Dashboard

## 1.3.5 — 2026-07-05 (rebrand release)

- Extension renamed to **Claude Usage Dashboard** across the manifest,
  all UI titles, source comments, and documentation. Package slug and
  ZIP filename now `claude-usage-dashboard`. No functional changes.
- JSON exports now identify as `claude-usage-dashboard`; imports still
  accept files exported under the old name.

## 1.3.4 — 2026-07-05 (brand icon)

- New extension icon (user-supplied artwork; master kept at
  `public/icons/source-icon.png`, excluded from the store ZIP). All four
  sizes regenerated; popup, dashboard, and options headers now show the
  real icon instead of the placeholder gradient mark.

## 1.3.3 — 2026-07-05 (header plan selector)

- Compact plan dropdown in the sidebar header (title · plan · 📊 · ⚙,
  one row, no added height). Shows the detected plan when available;
  picking a different tier is a manual override, picking the detected
  tier back returns to auto-follow. Never converted into budgets.
- The dashboard icon now reads as the advanced entry: a small
  violet-tinted pill with a dot indicator, hover lift, and an
  "Open analytics dashboard" tooltip. Settings stays plain. No paywall.
- New Ko-fi CTA styling and the custom extension icon (public/icons/)
  from the 1.3.2 refresh are included.

## 1.3.2 — 2026-07-05 (real dashboard)

- The 📊 icon now opens a working analytics page instead of a
  placeholder: top cards (detected session/weekly %, live chat tokens,
  burn rate), Today (messages tracked, estimated tokens, average per
  message, largest chat), a 7-day estimated-tokens bar chart, top-5
  largest chats, detected model usage, and exports (JSON / CSV / copy
  summary).
- Daily tracking now records message counts alongside token estimates
  (older entries migrate transparently); models seen are persisted for
  the dashboard's model-usage section.
- Honesty rules carried over: session/weekly show only detected Claude
  data, local analytics are labeled "estimated", and unavailable data
  hides its section entirely. Sections are declared behind a gating hook
  for possible Pro tiers later — everything is free.

## 1.3.1 — 2026-07-05 (compact sidebar)

- Sidebar reduced to a glance card (~half the height): one row per
  metric — `Session 19% · resets 4h 43m` over a 6px bar; `Chat 3,344
  tokens`; `Burn ~307/msg`.
- Removed from the sidebar: source line, "N left" helper text, chat
  title, model/project rows (destined for the dashboard page), Ko-fi
  subtitle. The Ko-fi row is now a single line with cup + pulsing heart.
- New analytics icon beside the gear opens a full dashboard page —
  currently a "Dashboard coming soon" placeholder that will host usage
  history, session timelines, largest chats, project/model analytics,
  exports, and alerts.

## 1.0.0 — 2026-07-05 (first public release)

The extension went through eight internal iterations before this release;
1.0.0 is the consolidation of what survived.

### Data engine (architecture verified against she-llac/claude-counter)
- **Live SSE `message_limit`** — completion streams are read for the
  freshest usage signal Claude exposes (windows `5h`/`7d`, utilization +
  reset timestamps).
- **`/api/organizations/{org}/usage`** — fetched in the page world under
  the user's own session (org from the `lastActiveOrg` cookie), refreshed
  after each sent message, on conversation change, and hourly when stale.
- **Generic response interception** — subscription tier, org and
  conversation IDs, project name, and any usage-shaped fields in JSON the
  web app already receives.
- **Model detection** — read from the `/completion` request body, the
  most reliable "current model" signal available.
- **Settings → Usage page parser** — lowest-priority fallback; progress
  bars and label-adjacent values only, never chat pages.
- Rank-aware merging (SSE > usage endpoint > interception > settings
  parse); stale data expires at its reset time and never masquerades as
  current. **No invented budgets, no fake numbers, ever.**

### Interface
- Flat, first-party-feel panel in Claude's left sidebar: Session (5h),
  Weekly, model-tier weekly (when detected), Current chat estimate, burn
  rate, model, and project. Accent color only on the meters.
- Smooth bar easing and number count-up; theme override (auto/light/dark);
  `prefers-reduced-motion` respected everywhere.
- Collapses to a mini pill on Claude's icon rail; four placement
  strategies with rate-limited re-injection; floating widget only as a
  last-resort fallback.
- Personal Ko-fi row — the extension's only promotional element.

### Removed along the way (deliberately)
- Context-window framing, invented per-plan token budgets, manual sync
  buttons, keyword-soup DOM scanning, and local estimates displayed as
  account usage. Chat token counts remain — clearly labeled estimates,
  strictly separated from account usage.

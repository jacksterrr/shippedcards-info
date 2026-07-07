
# eBay TCG Market Scanner

Private Discord-alerting system, run in a single private Discord server, that scans eBay active
listings (BIN + auction) for undervalued trading card listings across Pokémon, MTG, Yu-Gi-Oh!,
One Piece, and Digimon.

Full phased build plan: see [`docs/roadmap.md`](docs/roadmap.md).

**Status:** All 8 phases (0, 1, 1.5, 2, 3, 4, 5, 6, 7, 8) implemented and verified — the project is
feature-complete relative to the roadmap. Every eBay call funnels
through the Phase 1.5 request broker, which enforces a persistent, Pacific-time-quota-aware
daily call budget with soft-warning/throttle/hard-stop tiers. Phase 2 adds a config-driven
global filter layer (graded/language/condition/location + exclusion keyword blacklist) and
permanent deduplication: every listing is always stored raw in `listings_seen`, but each
`listing_id` is only ever evaluated against the filters once — passing listings land in
`listings_filtered` (what pricing/deal logic reads from), rejected ones are logged with a reason
in `filter_log` and re-evaluated on later scans, and previously-passed listings are skipped
entirely as duplicates. Phase 3 adds the pricing intelligence engine: a dedicated, unbiased
pricing-sample fetch (deliberately *not* sorted by price, to avoid a cheapest-listings-only
sample skewing the computed value low), IQR-based outlier trimming, quality weighting by seller
feedback and listing recency, independent graded/ungraded valuation buckets, and a persistent
`pricing_history` table with a confidence layer that flags today's value as high/medium/low
confidence based on deviation from the rolling 7-day median — every pricing run only ever sees
listings that pass the Phase 2 filter rules first. Phase 4 adds deal detection: percent/fixed/
hybrid evaluation modes (hybrid qualifies via *either* signal, so cheap groups can lean on
percentage and high-value groups can lean on absolute discount), each newly-filtered listing
compared against whichever `price` run last computed for its graded/ungraded bucket, and a
permanent `flagged_deals` record (never re-flags the same listing twice) that carries the
pricing confidence through rather than suppressing low-confidence deals outright — a "deal" that
coincided with a shaky price read is still recorded, just distinguishable from a high-confidence
one for whatever consumes it next (Discord alerting, Phase 5). Phase 5 adds the Discord bot
itself, originally as `/scan`, `/price`, `/budget`, and `/list-groups` slash commands (registered
via the `applications.commands` OAuth2 scope) that ran the exact same retrieve/filter/price/detect
logic as the CLI, via a shared `pipeline_ops.py` module extracted specifically so the two surfaces
can never drift apart. Post-Phase-8, the group_key/YAML-survey command surface was replaced with a
free-text one — see "Discord command surface" below — but the underlying `pipeline_ops` sharing
with the CLI is unchanged. Budget-tier transitions that Phase 1.5 only logged now post real embeds to
Discord via a generic `on_tier_transition` callback hook on the request broker. Deal alerting is
decoupled from deal flagging via a nullable `alerted_at` column — every scan cycle always re-checks
for any previously-flagged-but-unsent deal across every group, not just the one just scanned, so
nothing is ever silently missed even across bot restarts. Phase 6 turns this from a manually-operated tool
into the always-on system: an APScheduler-driven cycle timer (inside `bot.py` only, alongside the
slash commands — `cli.py` remains manual/one-shot) runs `price` then `search`+`detect` for every
*enabled* search group sequentially each tick, sharing one `RequestBroker` (and therefore one
budget) across the whole cycle. A pre-flight check sums the full cycle's cost against the shared
daily budget before it starts, refusing to begin a cycle it can't finish. When the budget broker
reports throttle-or-worse after a cycle, the scheduler automatically widens its own interval
(doubling, capped at a configurable ceiling) rather than continuing to fire at the same rate, and
narrows back once the tier recovers. Crash/restart safety comes for free from Phase 2 and 4's
permanent dedup: every cycle opens a fresh DB connection and a fresh `RequestBroker` that reads the
persistent SQLite call counter from scratch, so a restart mid-cycle just means the next tick starts
a clean cycle rather than resuming (or double-alerting on) a half-finished one. Scheduled cycle
results and deal alerts post to a configurable Discord channel via the same embed-building and
alert-sending code the manual `/scan` command uses (refactored to accept any object with an async
`.send()` — an interaction's followup or a channel — so the two trigger paths can never drift
apart). Phase 7 adds statistics/trend analysis: a pure read-only layer over history Phases 1/3/4
already wrote (`listings_seen`, `pricing_history`, `flagged_deals`) — no new eBay calls, zero cost
to run. `stats/engine.py` computes, per search group and per graded/ungraded bucket, the lowest
price ever seen + cheapest seller (bucketed using the *exact same* `is_graded()` heuristic Phase
2/3 already use, so the boundary can never disagree with the filter/pricing bucket), current
market value + confidence, 7-day average price, 7/30-day rolling medians, 30-day price volatility
(coefficient of variation), listing frequency, and three trend/anomaly signals — price trend
(rising/falling/stable/insufficient_data via a two-window mean comparison), market dip (current
value notably below its own 30-day median), and underpriced-cluster / over-saturation detection
(recent deal-flagging or listing-volume rate compared against its own historical baseline, using a
`split_by_recency()` helper so a genuine spike isn't muted by including itself in its own
baseline). Surfaced via `python cli.py stats <group_key>` and Discord's `/stats` command — every
detector degrades gracefully (`None`/`insufficient_data`) on thin data rather than fabricating a
misleading signal, since trend quality is naturally data-limited by calendar time, not engineering
effort. Phase 8 adds hardening: `request_broker/retry.py` layers tenacity-based retry/backoff for
*transient* eBay failures (timeouts, connection errors, 5xx responses — never 4xx) directly on top
of the existing request broker, retrying entirely *inside* a single `execute_call()` invocation so
the daily budget is charged exactly once per logical call no matter how many low-level attempts it
took; `config/validation.py` adds a second, cross-field validation pass over the fully-assembled
config (duplicate search group keys, deal-threshold/mode consistency, unrecognized `location`
values that would otherwise silently fail open) that runs automatically inside `load_config()` and
raises every problem found at once, before a single scan can go wrong from a config typo;
`logging_setup.py` now sets `diagnose=False` on every sink (so a stack trace can never leak
`client_secret`/`bot_token` into `scanner.log`) and logs a structured startup summary; and
`docs/config_schema.md` documents every `.env` variable and `search_groups.yaml` field, including
which module actually consumes each one. Verified with 131 passing tests in the final combined
sandbox run (full Phase 2-7 regression plus 34 new Phase 8 tests: retry/backoff behavior including
budget-charged-once verification, config validation unit tests, and a `load_config()` integration
test against real YAML) — zero regressions across the entire phased build.

## Environment

- Python 3.12+ (venv in `.venv/`)
- Copy `.env.example` to `.env` and fill in eBay + Discord credentials before running anything.
- Install dependencies: `pip install -r requirements.txt`
- `python main.py` — Phase 0 check: config, logging, DB, eBay auth
- `python cli.py list-groups` — show configured search groups
- `python cli.py budget` — show today's eBay API call budget usage and current tier
- `python cli.py search <group_key>` — Phase 1 manual retrieval (e.g. `charizard_holo`),
  gated by the Phase 1.5 budget broker (refuses to start if it can't afford a full scan)
- `python cli.py price <group_key>` — Phase 3 pricing sample: fetches an unbiased valuation
  sample, filters it through Phase 2's rules, and prints the computed market value + confidence
  per graded/ungraded bucket, independently budgeted from `search`
- `python cli.py deals <group_key>` — Phase 4 deal detection: runs the same retrieve+filter
  pipeline as `search` (same 2-call cost, no extra pricing call), then evaluates newly-passed
  listings against the latest `price` result and prints any flagged deals. Run `price` at least
  once first, or everything will be skipped as "no pricing data"
- `python cli.py stats <group_key>` — Phase 7 statistics/trend summary per graded/ungraded bucket
  (lowest ever seen, current value, 7d avg, rolling medians, volatility, listing frequency, trend
  direction, and all three anomaly signals). Read-only over existing history — makes no eBay call
  and costs nothing to run, any time, regardless of budget state.
- `python bot.py` — Phase 5/6 long-running process: the Discord bot (see "Discord command surface"
  below) plus the Phase 6 always-on scan cycle scheduler (default: every 60 minutes — see
  `SCAN_INTERVAL_MINUTES`). Set `SCHEDULER_ENABLED=false` in `.env` to run the bot with manual
  commands only and no automatic cycles. Set `DISCORD_ALERT_CHANNEL_ID` to receive scheduled cycle
  results and deal alerts automatically (pinging `@everyone` whenever a deal is flagged); without
  it, scheduled cycles still run and flag deals, they just aren't posted anywhere on their own.

### Discord command surface

The bot is config-free from the Discord side — no `search_groups.yaml` survey required for
one-time lookups:

- `/search <query> [graded] [grade] [language]` — one-time eBay lookup, just type a card/listing
  name (e.g. `Scraggy 138/086`). Fetches an unbiased pricing sample, computes an ad-hoc market
  value, and pings `@everyone` if any result is 15%+ below it. `graded` defaults to `false`
  (ungraded only); set it `true` to search graded copies, optionally narrowed further with `grade`
  (e.g. `PSA 10`). `language` optionally restricts results to one language; left blank, the sample
  can contain several languages at once — market value is then computed *per detected language*
  (English/Japanese/Korean/etc. — see "Language-aware pricing" below), never one figure blended
  across all of them, so each listing is only ever compared against listings of its own language.
- `/autosearch <query> [graded] [grade] [language]` — same free-text input, but persists a real
  `search_groups.yaml` entry (under a generated `games.autosearch.sets.tracked` group) so the card
  joins the hourly scheduler permanently — no bot restart needed, the running scheduler picks it up
  immediately. Runs an initial price+deal check right away rather than waiting for the next tick.
  Refuses to add an exact-duplicate query twice. Every scheduled scan for an autosearch-added card
  only considers its 10 cheapest current Buy-It-Now listings (`scan_limit: 10`, the same "top 10"
  shape `/search`'s display uses) rather than the larger sample a hand-authored group scans, so one
  tracked card can't flag dozens of deals in a single cycle.
- `/autoauction <query> [graded] [grade] [language]` — the auction equivalent of `/autosearch`:
  persists a real `search_groups.yaml` entry (under `games.autoauction.sets.tracked`) so the card's
  *auctions* get automatically re-checked every hour, posted with the same per-listing, language-
  aware market-value estimates `/auction` itself shows. No deal detection and no `@everyone` ping —
  an auction's current bid isn't a stable "asking price" a discount percentage means anything
  against, same reasoning as `/auction` itself. Tracking both a card's BIN price (`/autosearch`) and
  its auctions (`/autoauction`) at the same time is fine — they're independent.
- `/untrack <group_key>` — stop automatically tracking a card added via `/autosearch` or
  `/autoauction` (removes its entry from the relevant config subtree and permanently deletes its
  historical data; autocomplete offers both kinds of auto-tracked groups, tagging auction ones with
  `[auction]`). Live-reloads the same way `/autosearch` does — the card stops being scanned on the
  very next tick, no restart.
- `/auction <query> [graded] [grade] [language]` — the 10 ending-soonest auction listings for a
  card, with current bid, time remaining, and bid count. No deal/discount computation (auction
  prices aren't a stable "asking price" a discount percentage means anything against), but each
  listing is annotated with an estimated market value for that *specific* card — identified by
  name + card number + detected language, since a broad query like "pokemon illustration rare"
  spans many different cards, and often several languages of the same card, at once (see
  "Language-aware pricing" below).
- `/budget` — today's eBay API call budget usage and current tier.
- `/cardstats [query]` — recently checked ad-hoc card prices from `/search` and `/auction`, for
  cards with no persisted `search_groups.yaml` entry. No eBay call.
- `/pings [on|off|status]` — global on/off switch for every `@everyone` mention the bot sends
  (scheduled cycles, `/autosearch`, `/refresh`, `/search`). Persisted, survives a restart; results
  still post either way, this only silences the mention.
- `/stats <group_key>` — Phase 7 statistics/trend analysis for an already-tracked card (works for
  both hand-configured and `/autosearch`/`/autoauction`-added groups). No eBay call, no budget cost.

#### Language-aware pricing

A single search or auction result set can contain listings in several languages at once (English,
Japanese, Korean, French, German, Italian, Spanish, Chinese — detected from title keywords, same
heuristic used for the `language` filter). `/search`, `/auction`, and `/autoauction` all now bucket
listings by their own detected language before computing an estimated market value, and compare
each listing only against other listings of that same language — never a value blended across
languages. This fixes a real reported case where a Japanese auction listing's "market value" was
effectively computed from an English-dominated sample, which is exactly as misleading as comparing
two different cards against each other. `/auction`'s per-unique-card pricing treats
(name, card number, detected language) as the identity of a "unique card", so the same card in two
languages is priced independently — one extra eBay pricing-sample call per unique card+language
combination found.

Deal alerts (scheduled cycles and `/autosearch`'s initial check) batch up to 10 deals per Discord
message (Discord's own limit on embeds-per-message) with a single `@everyone` ping per batch,
rather than pinging once per deal — anything beyond a 10-deal cap per run waits for a later cycle
and is reported as a plain "N more waiting" line with no extra ping.

The original `/scan`, `/price`, and `/list-groups` commands (group-key-driven, requiring a
pre-configured `search_groups.yaml` entry) were removed in favor of the above — their job is fully
replaced by `/search` + `/autosearch` + the always-on scheduler. `cli.py`'s `search`/`price`/
`deals`/`list-groups` subcommands are untouched (a separate, dev-facing CLI surface).

See [`docs/config_schema.md`](docs/config_schema.md) for the full `.env` and
`config/search_groups.yaml` field reference (Phase 8), including the `games.autosearch` and
`games.autoauction` sections `/autosearch` and `/autoauction` each manage.

## Module layout

Matches the architecture in the roadmap:

- `scheduler/` — APScheduler-based scan timer, multi-group orchestration (Phase 6, implemented)
- `search_engine/` — eBay Browse API search/retrieval (Phase 1)
- `parser/` — listing field extraction
- `filter/` — exclusion/blacklist, dedup, language detection (Phase 2, implemented)
- `pricing/` — market value engine + shared price-trend formatting (Phase 3, implemented)
- `auction_pricing.py` — shared per-unique-card, language-scoped auction pricing logic used by
  both `/auction` and `/autoauction`, so the two can never disagree on how a "unique card" is
  identified or priced
- `deal_detector/` — deal threshold evaluation (Phase 4, implemented)
- `database/` — SQLite schema/access
- `discord_bot/` — discord.py bot + alerting (Phase 5, implemented)
- `request_broker/` — centralized API budget enforcement (Phase 1.5) + retry/backoff (Phase 8, implemented)
- `stats/` — statistics/trend analysis over historical data (Phase 7, implemented)
- `config/` — Game → Set → Search Group config + startup validation (Phase 8, implemented)
- `docs/config_schema.md` — full config field reference (Phase 8, implemented)
- `logs/` — rotating log output (gitignored)

# ⚽ `/fifa2026` — World Cup Team Monitor (a Claude Code skill)

A **[Claude Code](https://claude.com/claude-code) skill** that scaffolds — or maintains — a beautiful,
production-ready **fan dashboard for a national team at the 2026 FIFA World Cup™** (USA · Canada · Mexico,
11 Jun → 19 Jul 2026). Point it at a country, and it researches the *real* fixtures, retenants a Next.js
template, and ships a site fans actually want: **the next match, when & where, the weather there, how to get
tickets, the squad, and a TV scoreboard for the local restaurant.**

> **Reference instance:** the Uzbekistan World Cup Monitor — **[www.uzbek.fan](https://www.uzbek.fan)**.
> That's the canonical template this skill clones and re-skins.

---

## Why

National-team fans — especially diaspora communities — don't have a single, gorgeous place that answers
"when do we play, where, what's the weather, and how do I watch?" Every World Cup nation needs the same
dashboard with different data. This skill makes spinning one up a ~minutes-long, **real-data-first** job
instead of a from-scratch build, and makes it easy to keep updated *during* the tournament.

## What the generated dashboard does

One Git checkout + one Vercel project (+ optional Supabase). Surfaces:

| Area | What fans get |
|---|---|
| **Hero — "Next match"** | Big matchup, real-time **countdown**, **match-day weather**, **Buy Tickets**, and a **Follow** button |
| **Match calendar** | The group fixtures **and** the qualifying campaign — live / finished / scheduled, with scores |
| **Group standings** | Computed live from results; the team's group |
| **The Squad** | The verified **26-man roster** (caps + international goals), **grid/list views** + sorting; tap a player for a detail modal with a **live per-match World Cup stats tracker** |
| **TV / Kiosk mode** (`/kiosk`) | A chrome-less **broadcast scoreboard** for restaurants/bars: stylized team crests, **animated score + GOAL! flash**, a live **play-by-play ticker**, fullscreen |
| **Where to Watch** | Diaspora-owned **cafés, restaurants & food trucks** across the host countries, with Directions / Site / Call links — every outbound link **safety-scanned** |
| **Accounts & alerts** | Passwordless sign-in by **email magic link** (branded) or **Apple/Android passkeys**, then **follow** matches and choose **notification triggers** (1 day / 1 hour before, lineups, goals, full-time) |
| **SEO + agent-ready** | `robots.txt` (welcomes AI crawlers), `sitemap.xml`, `llms.txt`, JSON-LD structured data; Vercel Web Analytics |

Design: a dark/light **Registan / Islamic-geometric** system, fully mobile-responsive, with an `next/og`
social card. The template runs **zero-config** (`npm run dev`) — weather, magic-link (link shown on-screen),
passkeys and follows all work *before* you add any keys.

### Tech stack (of the generated app)
Next.js 16 (App Router) · React 19 · TypeScript · Tailwind v4 · `jose` (sessions) · `@simplewebauthn`
(passkeys) · `resend` (email) · `@supabase/supabase-js` (optional persistence) · **Open-Meteo** (weather,
no API key) · `next/og` · `@vercel/analytics`.

---

## Install (as a Claude Code skill)

Clone this repo into your Claude Code skills directory so the folder is named `fifa2026`:

```bash
git clone https://github.com/sardoru/fifa2026.git ~/.claude/skills/fifa2026
```

(Project-scoped install: clone into `<your-repo>/.claude/skills/fifa2026` instead.) Restart Claude Code; the
skill registers itself and is invocable as `/fifa2026`.

> **Companion template required.** The skill scaffolds from the **Uzbekistan World Cup Monitor** codebase
> (`~/uzbek-olympic-monitor`). Obtain that template first and keep it at that path, or edit the template
> path/source near the top of `SKILL.md`. (Maintainers: publish the template as a public repo and point the
> skill's "Canonical template" line at it to make this fully turnkey.)

## Use it

```text
/fifa2026 "Morocco" --slug morocco
/fifa2026 "Japan"   --slug japan --color "#BC002D"
/fifa2026 --update                # add results / advance knockout fixtures on an existing instance
```

`argument-hint`: `"Nation" --slug xx --color #HEX --nickname "..." [--update] [--deploy]`

When invoked, Claude will: **(1)** research and verify the team's real World Cup data, **(2)** scaffold from
the template (or, with `--update`, edit the live instance), **(3)** retenant the data + branding, **(4)** build
& smoke-test, and optionally **(5)** deploy to Vercel.

---

## How to adapt it to **any** team

The whole thing is data-driven. To re-target the template from Uzbekistan to, say, Morocco:

### 1. Get the real data first (non-negotiable)
Don't invent fixtures. Cross-check **≥2 of** FIFA.com / ESPN / FOX Sports / Wikipedia for:
- the **group letter** + the three group-stage opponents,
- each group match's **date, kickoff time + timezone, exact stadium, host city/country**,
- the **qualification path** (for the "Road to 2026" section) + the squad announcement.

Normalize kickoff times to **venue-local** (US media usually lists ET — e.g. "10 p.m. ET" at Estadio Azteca
is `2026-06-17T20:00:00-06:00`). Look up each stadium's **lat/lon + IANA timezone + capacity** (for weather).

### 2. Edit the data files
| File | What to change |
|---|---|
| `src/lib/data/worldcup.ts` | **The source of truth.** `TEAMS` (the nation + opponents — flag emoji + ISO-2 `code`), `VENUES` (stadiums with `tz`/`lat`/`lon`/`capacity`/`country`), `COMPETITIONS`, and `MATCHES` (3 real group fixtures with `tickets`, + real qualifying results). |
| `src/lib/data/squad.ts` | The 26-man roster (`name`/`pos`/`club`/`caps`/`goals`/`captain`) + the per-match `WC_LOG` (starts empty). |
| `src/lib/data/venues.ts` | Diaspora-owned watch-party venues (regenerate from a CSV, or set the array to `[]`). |
| `src/lib/sim.ts` | Kiosk crest colours (`TEAM_COLOR`) + an optional player-name pool for the live-ticker simulation. |

### 3. Point the "home team" at the new nation
The UI highlights the tracked team via `id.startsWith("uzb")`. **Rename that team's id to your slug and update
every reference:** `grep -rn '"uzb"\|startsWith("uzb")' src` (hits `NextMatch.tsx`, `MatchCard.tsx`,
`Standings.tsx`, `Schedule.tsx`, `match.ts`, `squad.ts`). Swap the opponent flags in
`src/app/opengraph-image.tsx`.

### 4. Rebrand
- **Colours:** the palette tokens in `src/app/globals.css` (`--accent`, `--gold`, `--lapis`, `--motif`).
- **Copy & identity:** `grep -rni "uzbek\|oq bo\|xalqaro\|world cup monitor" src` → replace title/subtitle
  (`Dashboard.tsx`), header wordmark (`Header.tsx`), `layout.tsx` metadata, `opengraph-image.tsx`,
  `emails/magicLink.ts`, `Footer.tsx`, `TeamCard.tsx`, README.
- **Clock timezone** in `Header.tsx`; **footer links** to the relevant community.

### 5. Verify, then deploy
```bash
npx tsc --noEmit && npm run build
PORT=3010 npm run dev            # smoke test
vercel link --yes && vercel env add AUTH_SECRET production && vercel deploy --prod --yes
```
Optional: `RESEND_API_KEY`/`RESEND_FROM` (real sign-in emails), Supabase (`supabase/schema.sql` + keys, to
persist follows/passkeys), `CRON_SECRET` (the notification dispatcher).

## Maintaining it *during* the tournament

This is the common path once the site is live (use `/fifa2026 --update`):
- **After a match:** set `status: "finished"` + `homeScore`/`awayScore` in `worldcup.ts`; add each player's line
  to `WC_LOG` in `squad.ts` (it flows into the player modals + the team's "WC goals" tally).
- **New knockout fixture:** add a `Match` with the real opponent, venue, kickoff and `tickets`.
- Rebuild + redeploy.

## Gotchas baked into the template
- **Weather needs no key** (Open-Meteo): live forecast within ~16 days, real **seasonal-normal** fallback for
  far dates. Finished matches hide the weather chip.
- **Passkeys** derive rpID/origin from the request host — work on localhost and any deploy domain, no config.
- **Magic-link guard:** the dev sign-in link is returned to the client **only outside production** — never
  loosen this (in prod with no email provider, sign-in is disabled rather than insecure).
- **Kickoff offsets** are baked into the ISO strings — store **venue-local**, not ET.
- **Tailwind v4:** never name a theme colour `base` (or a font-size word) — it collides with the built-in
  `text-base` utility and renders text invisible.
- **Link safety:** re-run `node scripts/scan-links.mjs` after editing venues — it flags parked/malware/broken
  outbound links.

---

## What's in this repo
- **`SKILL.md`** — the skill itself (the instructions Claude follows).
- **`README.md`** — this file.
- **`LICENSE`** — MIT.

## Credits
Built by **[Sardor Umarov](https://github.com/sardoru)** / **Xalqaro Aloqa** while building the Uzbekistan
World Cup Monitor ([www.uzbek.fan](https://www.uzbek.fan)) — Uzbekistan's first-ever World Cup. Not affiliated
with FIFA. Fixture data should always be verified against official sources.

## License
[MIT](./LICENSE).

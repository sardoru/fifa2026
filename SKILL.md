---
name: fifa2026
description: >-
  Scaffold or maintain a 2026 FIFA World Cup national-team "Monitor" dashboard — real
  fixtures, exact stadiums, venue weather, official ticket links, email magic-link +
  Apple/Android passkey fan accounts, per-match follow alerts, and a "Where to Watch"
  board of diaspora-owned venues. Based on the canonical Uzbekistan World Cup Monitor
  template (~/uzbek-olympic-monitor, Next.js 16 + Tailwind v4 + Supabase). Use when the
  user says 'fifa2026', '/fifa2026', 'World Cup monitor for {country}', 'spin up a World
  Cup dashboard', 'track {team} at the 2026 World Cup', 'update the World Cup fixtures',
  'add the {team} result', or wants to stand up / maintain a 2026 FIFA World Cup team tracker.
argument-hint: '"Nation" --slug xx --color #HEX --nickname "..." [--update] [--deploy]'
user-invocable: true
tools: Read, Write, Edit, Bash, Glob, Grep, AskUserQuestion, WebFetch, WebSearch, Task
---

# /fifa2026 — World Cup Team Monitor scaffold & maintenance

Stand up (or update) a fan dashboard for a national team at the **2026 FIFA World Cup™**
(USA · Canada · Mexico, 11 Jun → 19 Jul 2026). The deliverable fans care about: **the next
match, when & where, the weather there, and how to get tickets** — plus passwordless
accounts so the diaspora can follow matches and get alerts.

**Bias to action.** Use defaults aggressively. The ONE thing you must not guess is the
**real fixture data** — research and verify it first (see §1). Everything else has a sensible default.

> **Canonical template:** **`~/uzbek-olympic-monitor`** (the Uzbekistan World Cup Monitor —
> live at https://www.uzbek.fan). It is Next.js 16 + React 19 + Tailwind v4,
> demo-mode-first, with magic-link + WebAuthn passkeys, Open-Meteo weather (no key), and a
> Registan/Islamic-geometric design system. All tournament data lives in **one file**:
> `src/lib/data/worldcup.ts`. See its `docs/SESSION-TRANSCRIPT-2026-06-07.md` for the full build story.

---

## 0. What gets built (orient the user)

One checkout + one Vercel project (+ optional Supabase). Surfaces:

| Area | Purpose |
|---|---|
| Hero "Next match" | Big matchup + real-time countdown + match-day weather + **Buy Tickets** + Follow |
| Match calendar | Group fixtures + the qualifying campaign; live/finished/scheduled, scores |
| Group standings | Computed from results; the team's group |
| Team dossier | Qualification story + recent form |
| Where to Watch | Diaspora-owned cafés/restaurants across the host countries |
| The Squad | Verified 26-man roster (caps + intl goals), grid/list views; player modal with a live per-match WC stats tracker |
| TV / Kiosk mode | Chrome-less `/kiosk` scoreboard for restaurants — stylized crests, animated score + GOAL! flash, live play-by-play ticker |
| Auth | Email magic-link (branded) + Apple/Android passkeys; per-match follow alerts |
| SEO + agents | `robots.txt` (welcomes AI crawlers), `sitemap.xml`, `llms.txt`, JSON-LD; Vercel Analytics + Speed Insights |

The template runs **zero-config** (`npm run dev`) — weather, magic-link (link shown on-screen),
passkeys and follows all work before any keys are added.

---

## 1. Get the REAL data first (non-negotiable)

Do not invent fixtures, stadiums, kickoff times, or ticket links. Research and cross-check.

1. **Identify the team** (from args or ask). If they didn't qualify, say so and stop.
2. **Research** with `WebSearch` + `WebFetch` (or the `deep-research` skill for thoroughness).
   Confirm across ≥2 of: **FIFA.com, ESPN, FOX Sports, Wikipedia**:
   - Qualification path + the clinching result (for the "Road to 2026" section).
   - The **group letter** and the three group-stage opponents.
   - Each group match: **date, kickoff time + timezone, exact stadium, host city/country.**
   - Knockout fixtures once known (Round of 32 onward).
3. **Normalize kickoff times to venue-local.** US media usually lists **ET** — convert:
   e.g. "10 p.m. ET" at Estadio Azteca = `2026-06-17T20:00:00-06:00` (Mexico City, UTC−6).
4. **Tickets:** official hub is `https://www.fifa.com/en/tournaments/mens/worldcup/canadamexicousa2026/tickets`
   (+ FIFA Official Resale). Use it as each match's `tickets` URL unless a better per-match link exists.
5. **Stadium coordinates** (for weather) — look up lat/lon + the IANA timezone + capacity.

State your sources back to the user. If a detail can't be verified, flag it rather than guessing.

---

## 2. Scaffold (new instance) OR update (existing)

### New instance
```bash
SLUG=<country-slug>            # e.g. morocco, japan
cp -R ~/uzbek-olympic-monitor ~/${SLUG}-world-cup
cd ~/${SLUG}-world-cup
rm -rf .next .vercel node_modules
npm install
```

### Update an existing instance (e.g. add a result, advance a knockout fixture)
Skip the copy. Edit `src/lib/data/worldcup.ts` directly:
- After a match: set `status: "finished"` + `homeScore`/`awayScore`.
- New knockout fixture: add a `Match` with the real opponent, venue, kickoff, `tickets`.
Then rebuild + redeploy (§5–6). This is the common path for the Uzbekistan instance during the tournament.

---

## 3. Retenant the data — `src/lib/data/worldcup.ts`

This single file is the source of truth. Replace:
- **`TEAMS`** — the nation (set `nickname`) + opponents, with flag emoji + ISO-2 `code`.
- **`VENUES`** — host stadiums with `tz`, `lat`, `lon`, `capacity`, `country` (+ qualifying venues).
- **`COMPETITIONS`** — keep `wc-2026` (their group) + `afc-q`/confederation qualifying (rename as needed).
- **`MATCHES`** — the 3 real group fixtures (with `tickets: TICKETS_URL`) + real qualifying results.

Also retenant the sibling data files:
- **`src/lib/data/squad.ts`** — the nation's 26-man roster (name / pos / club / caps / goals / captain) and the
  per-match `WC_LOG` (starts empty; fill as matches play). Verify the roster against the official squad announcement.
- **`src/lib/data/venues.ts`** — diaspora-owned "Where to Watch" venues (regenerate from a CSV, or empty the array).
- **`src/lib/sim.ts`** — kiosk crest colours (`TEAM_COLOR`) + an optional player-name pool for the play-by-play sim.

Point the "home" highlight at the tracked team: the UI keys accent/HOME off `id.startsWith("uzb")`.
**Rename that team's id to the new slug and update every `.startsWith("uzb")` / `"uzb"` reference** —
`grep -rn '"uzb"\|startsWith("uzb")' src` covers `NextMatch.tsx`, `MatchCard.tsx`, `Standings.tsx`,
`Schedule.tsx`, `match.ts`, `squad.ts`. Also swap the opponent flags in `src/app/opengraph-image.tsx`.

## 4. Rebrand

- **Colors:** edit the palette tokens in `src/app/globals.css` (`--accent`, `--gold`, `--lapis`, motif).
  Default keeps the Registan teal/lapis/gold; swap to the nation's colors if asked.
- **Copy & identity:** `grep -rni "uzbek\|oq bo\|xalqaro\|world cup monitor"` across `src/` and replace —
  title/subtitle (`Dashboard.tsx`), header wordmark (`Header.tsx`), `layout.tsx` metadata,
  `opengraph-image.tsx`, `emails/magicLink.ts`, `Footer.tsx`, `TeamCard.tsx`, README.
- **Clock timezone** in `Header.tsx` (pick the team's most relevant host zone).
- **Where to Watch:** swap `src/lib/data/venues.ts` for diaspora-owned venues of that community
  (regenerate from a CSV the way the template did), or remove the section if none.
- **Footer links:** update the two community links.

## 5. Verify (always)

```bash
npx tsc --noEmit && npm run build
PORT=3010 npm run dev    # smoke test
```
Then screenshot the hero in light + dark + mobile (use the `browse` skill) and confirm: real
opponent/stadium/kickoff, Tickets button present, qualifying results show scores, standings = the group.
Curl `/api/weather?lat=..&lon=..&date=YYYY-MM-DD` and `/api/auth/magic/start` (must return `devLink:null` in prod).

## 6. Optional: provision & deploy

- **Vercel:** `vercel link --yes` → set **`AUTH_SECRET`** (`openssl rand -base64 32`) for production + dev →
  `vercel deploy --prod --yes`. Confirm the prod URL is public (200) and the magic-link gate holds.
- **Resend** (real sign-in emails): set `RESEND_API_KEY` + `RESEND_FROM` (verify a domain).
- **Supabase** (persist follows/passkeys across instances): create a project, run `supabase/schema.sql`,
  set `NEXT_PUBLIC_SUPABASE_URL` + `SUPABASE_SERVICE_ROLE_KEY`.
- **Cron:** `vercel.json` already schedules `/api/notifications/dispatch`; set `CRON_SECRET`.

---

## Gotchas (carried over from the build)

- **Weather needs no key.** Open-Meteo: live forecast within ~16 days, real **seasonal-normal**
  (3-yr archive average) fallback for far dates. Past/finished matches hide the weather chip.
- **Passkeys:** rpID/origin are derived from the request host — work on localhost + any deploy domain,
  no config. `RP_NAME` is display-only.
- **Magic-link auth bypass guard:** the dev link is returned to the client **only outside production**
  (`email.ts`). Never loosen this — in prod with no Resend, sign-in is disabled rather than insecure.
- **Hydration:** time-derived nodes (clock, countdown, "days") use `suppressHydrationWarning`.
- **Kickoff offsets** are baked into the ISO strings — store **venue-local**, not ET.
- **Next 16** uses `proxy.ts` (not `middleware.ts`); auth routes run `runtime = "nodejs"`, weather/OG `edge`.

## Reference instance
- Uzbekistan: `~/uzbek-olympic-monitor` · https://www.uzbek.fan · Group K
  (vs Colombia @ Estadio Azteca, Portugal @ NRG Houston, DR Congo @ Mercedes-Benz Atlanta).
- Story: `~/uzbek-olympic-monitor/docs/SESSION-TRANSCRIPT-2026-06-07.md` ·
  Obsidian: `Mobile-Brain/02-projects/uzbek-world-cup-monitor/Uzbekistan World Cup Monitor Hub.md`.

# Infra log — what was done by hand, in order

> Chronological on purpose — the one file here allowed to be a changelog.
> Companion to `README.md` in this directory (target state).

## Facts (current)

- **VM:** the gaias-choice VM (Hetzner, Helsinki). SSH
  `ssh -p 13337 -i ~/.ssh/gaia root@gaias-choice.gardenofatlantis.com`.
  Owned by the gaias-choice repo; this stack is a tenant. Since 2026-09-24
  the box also runs the Porta Pagi landing page and its public demo village
  (that repo's `deploy/infra-log.md`, "Third and fourth sites"). The demo
  hands any visitor a house's login for an hour; it sits on a compose
  network of its own with only Caddy on it, under memory, CPU, process and
  tmpfs caps, so it cannot name this stack's container or fill the disk.
- **URL:** `https://vas.mokri-potok.si` — page and `/api` from the one
  container, the whole host proxied by the gaias-choice Caddy.
- **Data:** `/srv/mokri-potok/data/potok.db` + `backups/` on the VM.
- **Image:** `ghcr.io/dennislapchenko/mokri-potok-portal-be`, tag rolled by CI into `.doco-cd.yml`.

## Timeline

### 1. Repo and Pages
- Created the public repo, enabled Pages with the GitHub Actions build type.

### 2. VM wiring (in the gaias-choice repo)
- `deploy/controller/poll.yaml`: second poll entry for this repo, 60 s. Committed
  and synced with `task doco:sync` there. **`up -d` alone does not reload the
  poll config** (the daemon reads the file at start) — a
  `docker compose restart doco-cd` in `/opt/doco-cd` was needed.
- `deploy/app/Caddyfile`: `handle /potok/*` → `potok-api:8788`. Applied by the
  owner (gaias-choice commit "feat: add potok portal temp routing"); doco-cd
  force-recreated Caddy. `GET /potok/api/status` answers 200 from the internet.

### 3. First deploy
- CI built the image (first push failed with `unknown blob` on the provenance
  attestation; `provenance: false` fixed it) and rolled `BE_TAG`. The GHCR
  package came out public without a manual flip.
- doco-cd created the `mokri-potok` project. **First boot crash-looped:** the
  image runs as `nonroot` (uid 65532) and docker had created the bind-mount dir
  `/srv/mokri-potok/data` as root 755, so SQLite could not open its file
  (`unable to open database file: out of memory (14)`). Fixed on the host with
  `chown -R 65532:65532 /srv/mokri-potok/data` + `docker restart`. A fresh VM
  needs that chown before the first deploy.
- Container healthy. The owner founded the village from the Pages URL; three
  houses exist as of 2026-09-04.

### 4. Own domain, own frontend — 2026-09-06
- The village created an A record **vas.mokri-potok.si → this VM**.
- `backend/Dockerfile` now builds the frontend and embeds it in the Go binary,
  so one container answers the API and the page. Build context moved to the
  repo root; the CI workflow rebuilds on `frontend/**` too.
- Caddy routing for the new hostname lives in the **gaias-choice** repo
  (`deploy/app/Caddyfile`, `POTOK_DOMAIN`), which owns the edge. The old
  `/potok/*` path stays for the Pages frontend until it retires.
- **Push subscriptions are bound to an origin.** Everyone who allowed
  notifications on the Pages origin must allow them again on the new domain;
  the install banner asks. Nothing warns them automatically.
- `PUSH_SUBJECT` and `WEATHER_LOCATION` are the two new env knobs.
  **2026-09-23:** the binary lost its village defaults on the way to
  `porta-pagi`. `VILLAGE_NAME`, `PUBLIC_URL` and `PUSH_SUBJECT` are required
  and set in `deploy/app/compose.yaml`; `WEATHER_LOCATION` too, since unset now
  means no panel. `POTOK_BOOTSTRAP_CODE` is `PAGI_BOOTSTRAP_CODE` (unused here:
  the code was generated on first boot).
  Same day, after the roll of `79e71b4`: `task vm:map` seeded the `parcels`
  (GURS, snapshot 2026-08-15) and `water` rows of `map_files` from
  `deploy/map/`. The map read from the database from that minute; the two
  minutes between the roll and the seed showed villagers "no map yet".
- **Recovery:** `docker exec mokri-potok-potok-api-1 /server code "<house>"`
  prints a fresh invite link for that house. Needed after the move, because a
  session lives in one browser on one origin and the origin changed.
- The GitHub Pages copy was replaced by a signpost page on the same day, so
  there is no second half-broken app answering the same database.
- **What one container costs:** a bad migration now takes the page down with
  the API, and rolling the frontend back rolls the backend with it. The trade
  bought one origin, no CORS and no version skew between page and API.

### 5. Phone sessions and push
- Likely cause of lost sessions (unconfirmed on a phone): an invite link opened
  from WhatsApp lands in WhatsApp's in-app browser and the token stays there.
- Shipped: web manifest + install banner (Android prompt, iOS Share → Add to
  Home Screen, in-app-browser warning), `navigator.storage.persist()`, service
  worker, VAPID web push with per-house kind toggles. The VAPID pair is
  generated on first `GET /api/push/key` and stored in the `settings` table —
  it is inside the nightly SQLite backup. Losing it would silently orphan
  every subscription; phones would need to re-enable.
- `PUSH_SUBJECT` (VAPID subject) defaults to `https://vas.mokri-potok.si/`;
  set it in `deploy/app/compose.yaml` if the domain moves.
- `TZ=Europe/Ljubljana` is set on the service and the binary embeds
  `time/tzdata` (distroless carries no zoneinfo). Without it a notification
  would say "tomorrow" for tonight. Change both together if the village moves.

### 6. Pages taken down — 2026-09-08
- Everyone had moved to `vas.mokri-potok.si`. The Pages site was disabled
  (`gh api -X DELETE repos/dennislapchenko/mokri-potok-portal/pages`), its
  workflow deleted, and the Pages origin dropped from `CORS_ORIGINS`; the
  compose file no longer passes that variable, and since the same day the
  backend reads none. The old `/potok/*` route
  left the gaias-choice Caddyfile: that repo's `deploy/infra-log.md`, same date.

### 7. The split — 2026-09-23
- The code moved to `github.com/dennislapchenko/porta-pagi` with its whole
  history (a merge of unrelated histories, no rewrite). This repo keeps the
  village's deploy. `compose.yaml` was pointed at `ghcr.io/dennislapchenko/
  porta-pagi` and `BE_TAG` at `sha-1fbbe4d…`, porta-pagi's first build — the
  same source as the last `mokri-potok-portal-be` build, so that roll should
  change no table. CI here is gone; `task roll -- sha-<commit>` is the release.
- **Rollback of that first roll is a hand edit**, not `task roll`: the old
  tags live under the old image name, so set `image:` back to
  `ghcr.io/dennislapchenko/mokri-potok-portal-be` in `compose.yaml` and
  `BE_TAG` to `sha-7a6f2c3…`.
- The porta-pagi package was flipped to public by the owner in the package's
  settings (there is no API for it), the anonymous pull answered 200, the cut
  was pushed and doco-cd rolled the village to
  `ghcr.io/dennislapchenko/porta-pagi:sha-1fbbe4d…` at 20:13: healthy, no
  migration in the log, `/api/status` unchanged. The VM pulls anonymously, so
  the package must stay public; the source repo stays private for now.

### 8. The calendar's migration — 2026-10-07
- Porta Pagi `2c8b0c1` brings the sky, birthdays and events that repeat.
  Its migration `029` rebuilds `event_signups`, the first migration to
  rebuild a table this village has rows in, so it was rehearsed first: last
  night's `potok-2026-10-07.db` copied off the box, the new binary's
  migrations run on the copy. Before: 6 events, 17 answers, 12 of them yes,
  last migration `028`. After: the same 6 / 17 / 12, every answer's day
  (`occurs_on`) empty and every event a one-off, last migration `029`,
  `foreign_key_check` empty, `integrity_check` ok. The copy and the
  rehearsal's log were deleted afterwards.
- The demo ran the same image first, from `d3f7fa4` the same day.
- Rolled the same evening (`51f58da`): the container came up healthy on
  `sha-2c8b0c1…` with no restart, `migrated 029_almanac_birthdays_recur.sql`
  in its log, the same 17 answers, and the sky written for 2026 and 2027
  with place `arso:Kočevje` — ARSO's point answered on the first round. Three
  eclipses seen from here: 12 August 2026 (sun, setting during it),
  28 August 2026 (moon, setting during it), 2 August 2027 (sun). Read with
  Python's sqlite3, read-only: the host has no `sqlite3` binary.

### 9. The VM's security updates and reboot — 2026-10-08
- The VM is gaias-choice's (its `deploy/infra-log.md`, § Security posture,
  owns the setup). Security updates were applied in the day, then the box
  was rebooted into the new kernel at about 12:09 UTC (14:09 here).
- The kernel booted at 12:09:27 UTC, the portal listened at 12:09:40, and
  it was reachable again at 12:09:51, once Caddy was up: the same container
  on the same tag (`sha-9d7599c…`) and the same data directory, healthy,
  `/api/healthz` ok, no migration. The moment the shutdown began is in no
  log, the box's journal does not survive a reboot, so the whole outage is
  not measured.

### 10. The map credits GURS — 2026-10-12
- GURS's general terms (CC BY 4.0) ask every map to name Geodetska uprava
  Republike Slovenije, the kind of data and its date. The note under the map
  already gives "Cadastre snapshot" and the date, so the import's source
  became "Geodetska uprava Republike Slovenije, CC BY 4.0" (it was "GURS").
- Only the parcels were imported again, the same file
  (`map-import parcels … 2026-08-15`); the water carries no credit and was
  not touched. Checked on the box: `map_files` shows the new source, the
  houses' land assignments are untouched (a separate table), the portal
  answers. The look was checked first on the demo at 375 px: two lines.

### 11. Login by house and PIN — 2026-11-03
- Porta Pagi `95d8280` replaces the pairing code with a PIN of six digits,
  chosen at the house's link, and three wrong PINs lock the house until the
  link is opened again. Its migration `030` adds `devices.pin_hash` and the
  `pin_tries` table, so it touches `devices`, which this village has rows in.
- **Not rehearsed on last night's backup**: the session that built it ran in
  a cloud container with no SSH to the VM. Rehearsed instead on a database
  this village's own binary (`sha-f4b564d…`) wrote — a steward, a house, a
  phone — then opened by the new one: `migrated 030_pins.sql`, the phone
  still signed in and without a PIN, then a PIN set and a sign-in by it. The
  old binary started again on the migrated database with the phone's session
  and a join both working, so a roll back is a tag edit. The migration only
  adds a column that may be empty and a new table.
- Rolled by `4fa071f`, with the five licence commits not rolled before it
  (the free ten-house grant; no migration, no new variable), then minutes
  later to `sha-c0bba91…`, two small fixes on the gate (the tries left are
  the house's; choosing a PIN asks the browser for no strong password).
  Seen working by the owner the same day — a PIN chosen on Home in the
  installed app, a signed-out browser let in by it — which only a database
  past `030` can do; `docker inspect` and the `migrated` line were not read.
  What he found: after a PIN was saved on Home, the installed app asked
  again, fixed in Porta Pagi `b705d91`.
- Then rolled to `sha-07b0dff…` (2026-11-03): that fix, and the calendar a
  house subscribes to from its own Google or Apple calendar. Its migration
  `031` only creates a table (`calendar_feeds`), so nothing was rehearsed.

### 12. The Market's wishlist, rolled, parked, its one ask deleted — 2026-11-15 to 2026-11-27
- Porta Pagi `53ad7da` brought the wishlist tab; its migration `032` creates
  `buys` and a trigger on `houses` (deleting a house deletes its open asks).
  Rehearsed on a copy of the 2026-11-15 backup with the Mac's `sqlite3`: the
  migration applied, the trigger deleted an open ask with its house and kept a
  bought one, `integrity_check` ok. Rolled by `ecfbe8b`, `migrated
  032_buys.sql` seen in the log.
- Porta Pagi `5fea6c0` cut the tab to one field and no history; its migration
  `033` writes a typed price limit into the ask's words, then drops
  `buys.max_price`. Rehearsed the same way with three asks (words and a price,
  a bare link and a price, no price): the limits joined the words, the column
  went, the trigger stayed. Rolled by `4dad58a`, `migrated
  033_buys_no_price.sql` seen in the log.
- Porta Pagi `6698f61` parked the wishlist (off for every village, no steward
  switch); rolled by `44ce9c3`, no migration.
- The 2026-11-27 backup held one ask, open, a bare link, written 2026-11-15.
  Parked, its house could neither see nor delete it, and the owner said
  delete it. Done by hand on the VM host, with its own `python3` (the host has
  no `sqlite3` and the container no shell), against the live database while
  the portal ran — SQLite's WAL locks serve two processes on one host:
  `DELETE FROM buys WHERE id=1 AND bought_at IS NULL` answered one row, the
  table then empty; the files kept their owner `65532`, the container stayed
  healthy. The ask can still come back from the VM's
  `backups/potok-2026-11-27.db` (taken at 03:00 UTC, before the delete) until
  the 03:00 UTC backup of 2026-12-11 rotates it out — the portal keeps the
  newest 14 — and from the copy `task vm:backup` left in this repo's
  gitignored `backups/` on the owner's Mac for as long as that file is kept.

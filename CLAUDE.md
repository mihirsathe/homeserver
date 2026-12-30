# CLAUDE.md — Home Server Repo

Self-hosted **platform** on Dell PowerEdge R640 + MD1400 DAS, running Unraid Pro. Docker Compose-based. Its tenants — media automation, local LLM inference, personal finance, and a chess webapp — are peers; media is the oldest, not the privileged one. One open router port (TCP 32400 → Plex); every other service is a Tailscale Service (`svc:<name>`) with its own MagicDNS name and certificate, advertised by the host's tailscaled. No reverse proxy. SAB + Prowlarr egress through Gluetun (Mullvad WireGuard) with kill-switch; the *arrs, Bazarr and Seerr send outbound HTTP through Gluetun's proxy (a setting, not a kill-switch). Ollama shares the transcode GPU with Plex, capped by a static VRAM reservation so Plex always has room.

Also hosts a `finance` plane: Actual Budget with LLM transaction categorization via the in-stack Ollama on the `ai` plane. Makes no outbound internet calls; bank import is deliberately manual (OFX/QFX). Actual needs a Secure Context (`SharedArrayBuffer`), which every service here has — it is fronted by `svc:actual` like every other UI, not by anything special. It was the forcing function for dropping the plain-HTTP ingress; see decisions.md.

And a `cloud` plane: Nextcloud (files, calendar, contacts) with PostgreSQL and Redis, published as `svc:nextcloud`. The plane is closed — nothing else joins it, and neither the database nor the cache publishes a port. It breaks two stack conventions on purpose (container-owned uids, `/mnt/cache` binds — both under Key Conventions below), and it holds the **first data on this box that cannot be re-sourced**, which is why it has its own offsite backup rather than relying on the Appdata Backup plugin. Chosen over Nextcloud AIO, OpenCloud and Seafile; decisions.md records why, so the question doesn't get reopened annually. **Deployed 2026-08-29** (containers up, Nextcloud installed, uids 33/70 verified); `svc:nextcloud` is published; `BACKUP_NEXTCLOUD_REMOTE` is the remaining step — no real files until the offsite target is set.

---

## Docs

| Doc | Contents |
|-----|----------|
| [docs/hardware.md](docs/hardware.md) | Rack layout, compute, storage, GPU specs |
| [docs/software.md](docs/software.md) | OS, plugins, Docker stack, folder structure, external access, Usenet |
| [docs/deployment.md](docs/deployment.md) | Step-by-step deployment and scheduled maintenance setup |
| [docs/upgrade-2026-07.md](docs/upgrade-2026-07.md) | The live run: catch-up to `master`, ingress move to Tailscale Services, and landing all four tenants in one sitting — with gates and rollback |
| [docs/operations.md](docs/operations.md) | Maintenance schedule, diagnostics, monitoring, secret rotation |
| [docs/disaster-recovery.md](docs/disaster-recovery.md) | Recovery procedures: drive loss, appdata corruption, cache fill, Tailscale/Gluetun outages |
| [docs/troubleshooting.md](docs/troubleshooting.md) | Symptom-driven decision tree for the common breakages |
| [docs/decisions.md](docs/decisions.md) | Why things are the way they are + expansion paths |
| [docs/audit-2026-09-08.md](docs/audit-2026-09-08.md) | Full audit findings: backups, access control, script bugs, docs drift |

---

## Repo Layout

```
CLAUDE.md
docs/                          ← reference documentation
homeserver/
├── docker-compose.yml         ← edit this for stack changes
├── .env.example               ← copy to .env, fill in, never commit .env
└── scripts/
    ├── generate-configs.py    ← run before first boot
    ├── bootstrap.py           ← run once after first boot
    ├── setup-unraid.sh        ← Unraid-specific setup (plugins, shares, folder structure)
    ├── setup-fan-control.sh   ← opt-in iDRAC fan control (run only if needed)
    ├── sync-tailscale-services.py ← create/advertise/approve every svc: (idempotent)
    ├── verify-stack.sh        ← one-command health check (read-only, re-runnable)
    ├── dedupe-hardlinks.py    ← find copied-not-hardlinked media, relink it (dry-run default)
    ├── update-stack.sh        ← monthly image-pull + redeploy + health gate
    ├── backup-appdata.sh      ← weekly backup verification + optional offsite copy
    └── restore-appdata.sh     ← interactive restore helper
```

---

## Key Conventions

- **Absolute paths** in `docker-compose.yml` — the stack is started by a User Script at array boot whose working directory is not guaranteed
- **Every container in the *media* path mounts `/mnt/user/data` at `/data`** — required for hardlinks to work. The non-media tenants deliberately do not: `actual_server` and `coach` rebind `/data` to their own appdata, and Nextcloud's files live on a separate share entirely, so the internet-facing downloaders have no path to them
- **Networks defined in Compose, not `external: true`** — Docker restarts on every Unraid boot
- **Never commit `.env`** — use `.env.example` as the template
- **No Compose Manager plugin** — Unraid ships `docker compose`; we run it from `media_stack_up` User Script instead
- **The Nextcloud plane runs as its images' own users, not `nobody:users`** — `www-data` (33) and `postgres` (70). Every `user: 99:100` pin elsewhere exists because that image ships no `USER` directive; these two drop privileges themselves and *break* if pinned (Nextcloud's entrypoint needs root to chown its volumes and bind `:80`; Postgres can't create its socket as an arbitrary uid). Corollary: **never run Unraid's Tools → New Permissions** with Nextcloud deployed — it chowns everything to `nobody:users` and breaks both. `verify-stack.sh` asserts uid 33/70 positively so this is caught, not ignored.
- **Nextcloud's appdata binds `/mnt/cache/appdata/...`, not `/mnt/user/appdata/...`** — the only departure from the absolute-`/mnt/user` rule. `/mnt/user` is FUSE, and serving one Nextcloud page stats thousands of PHP files. Safe *only* because the appdata share is `shareUseCache=only`, so both paths are the same files; `generate-configs.py` and `verify-stack.sh` both assert that. Don't "tidy" these back.
- **Nextcloud's data directory is `/mnt/user/nextcloud/data`, a subdirectory — never the share root** — `emhttpd` runs `chmod 0777` + `chown nobody:users` on every share root at every array start, Nextcloud refuses to serve (503) a world-readable data dir, and `www-data` cannot chmod a directory it doesn't own. It took the service down on the first reboot after deploy (2026-09-08). The subdir stays `33:33` / `0770`; `verify-stack.sh` asserts exactly that and that nothing is stranded on `/mnt/cache/nextcloud` (the share is cache=no, so the mover would never rescue it).
- **Tautulli runs on its own Plex token — never the server's `PlexOnlineToken`** — plex.tv keys device records by token, and Tautulli's plex.tv polls carry its own product/version headers; on the server's token they rewrote the *server's* record to "v2.18.1 (Tautulli)", and since Plex apps learn a server's version from that record rather than from the server, iOS refused a fully current server as "Server is Outdated" (2026-09). `bootstrap.py` mints Tautulli a token via the plex.tv PIN flow and repairs the old seeding; `verify-stack.sh` compares the two tokens and reads back what plex.tv tells the apps. See decisions.md.
- **Plex is `plexinc/pms-docker:latest` with `PLEX_UPDATE_CHANNEL=16` — never `:public`** — upstream's `public`/`beta` tags ship no server binary and rely on a silent boot-time fetch from plex.tv, so the monthly pull did nothing for Plex and a failed fetch at array start would leave it stale. Hardening found during the investigation above, not its cause. `:latest` bakes the server in; the channel var keeps the still-present boot check on public rather than the Plex Pass beta channel it defaults to. `verify-stack.sh` asserts both and compares the running version to the public channel. See decisions.md.
- **The cache → array mover is Mover Tuning's, and Unraid's own schedule is Disabled on purpose** — a batch of grabs fills the 448 GB cache in ~2 hours and the native mover only knows a clock. Mover Tuning runs hourly when the pool is ≥ 60 % used, drains oldest-first to 30 %, and a 5-minute watchdog starts it early at 70 %. Don't "fix" the empty schedule on Mover Settings; `verify-stack.sh` asserts both halves. See decisions.md.
- **Radarr, Sonarr, Lidarr, Bazarr and Seerr use Gluetun's HTTP proxy (`gluetun:8888`) for outbound requests — an app setting that fails open** — if one is cleared the app silently returns to the home IP; `verify-stack.sh`'s Egress section is the only guard. The *arrs' setting is in their database (not `config.xml`) and is applied by `bootstrap.py --only egress`; Bazarr's and Seerr's are set in their UIs. `gluetun` must stay in the *arrs' bypass list (they reach SAB/Prowlarr there) and `*.plex.direct` in Seerr's. Port 8888 is never published; Bazarr and Seerr reach it over the `internal: true` `egress` network rather than joining `downloaders`. See decisions.md.
- **Local-AI consumers join the `ai` network and use `http://ollama:11434`** — access is opt-in — a container has to join it explicitly. Today the members besides Ollama are `actual-ai`, `coach`, and `claudecoach` (the fitness coach, deployed from its own compose in `/mnt/user/appdata/claudecoach/repo`; it joins by the network's fixed name). Ollama has no auth, so network membership is the access control. The network is declared `name: ai` (not the Compose-prefixed default) so Unraid-template containers can join it from the Docker tab. Ollama is deliberately advertised as no Tailscale Service, so nothing on the tailnet can reach it — it has no authentication, and reaching `:11434` means being able to delete every model on the box.

---

## Files on the Server

| File | Server path |
|------|-------------|
| docker-compose.yml | `/mnt/user/appdata/homeserver/homeserver/` |
| App configs | `/mnt/user/appdata/<container-name>/` |
| Downloads in-flight | `/mnt/user/usenet-incomplete/` (cache-only share, SSD) |
| Actual Budget data | `/mnt/user/appdata/actual/` (SQLite — snapshot with container stopped) |
| Nextcloud app + config | `/mnt/cache/appdata/nextcloud/` (owned by www-data 33 — see Key Conventions) |
| Nextcloud database | `/mnt/cache/appdata/nextcloud-db/` — cluster at `<major>/docker/` inside it (Postgres 18+ layout), owned by postgres 70 |
| Nextcloud db dumps | `/mnt/cache/appdata/nextcloud-dump/` (weekly `pg_dump` from backup-appdata.sh) |
| Nextcloud user files | `/mnt/user/nextcloud/data/` — own share, array-direct, SMB off; the data dir is a **subdirectory** (see Key Conventions). **NOT covered by Appdata Backup**; `BACKUP_NEXTCLOUD_REMOTE` is the only copy |
| Downloads complete | `/mnt/user/data/usenet/complete/{movies,tv,music}/` |
| Media library | `/mnt/user/data/media/{movies,tv,music}/` |
| Plex database | `/mnt/user/appdata/plex/` |
| Ollama models | `/mnt/user/appdata/ollama/` (exclude from Appdata Backup — re-pullable) |

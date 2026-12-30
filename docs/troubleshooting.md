# Troubleshooting

Symptom-driven decision tree for the ~10 most common ways this stack breaks. For hardware-replacement-level failures see [disaster-recovery.md](disaster-recovery.md).

---

## A content request doesn't download

**Check in this order:**

1. **Did the Watchlist add reach Seerr?**
   - Seerr polls Plex Watchlist every 60 seconds (`plex-watchlist-sync` job, `*/60 * * * * *`). Expect up to a 1-minute lag between a family member tapping "Add to Watchlist" and Seerr submitting a request.
   - Seerr → Requests should show the title as "Pending" or "Approved". If it never appears, the user probably doesn't have the **Auto-Request** permission — Seerr → Settings → Users → edit user → grant Auto-Request.

2. **Does Seerr show it as "Approved"?**
   - If pending — the user lacks auto-approve, or it's a 4K request (4K always requires manual approval by design).
   - If failed — Seerr → Issues tab shows why.

3. **Did Radarr/Sonarr see the request?**
   - Open Radarr/Sonarr → Activity → Queue. If nothing there, Seerr didn't push it.
   - Check Seerr's connection to Radarr: Settings → Services → Radarr → Test. If it's red, see "Seerr shows a request, but Radarr/Sonarr never sees it" below — the fix is in Seerr's UI; no script manages this link.

4. **Is the *arr searching?**
   - Radarr → Movies → click the movie → Manual Search. If "No results", Prowlarr isn't returning anything.
   - Prowlarr → Indexers → Test All. Expect green checkmarks. If red — indexer API key wrong, account expired, or indexer temporarily down.
   - Prowlarr egresses through Gluetun; if the Mullvad tunnel is down, Prowlarr has no internet at all. See "Gluetun kill-switch engaged" below.

5. **Is SABnzbd getting NZBs?**
   - SAB → Queue. If empty, the *arr never pushed one. If stuck, check Status tab for stalled servers.
   - SAB → Status → Connections — does it show active connections to your Usenet provider? If not, either the Mullvad tunnel is down (see next section) or the `USENET_*` credentials in `.env` are wrong.

6. **Post-download import failure**
   - Radarr → Activity → History → look for import errors. Usually "No files found in release" (something unzipped weirdly) or permission issues.
   - Hardlink failures: see next section.

---

## Seerr shows a request, but Radarr/Sonarr never sees it

**Symptom**: the title sits "Approved" in Seerr indefinitely, or flips straight to "Failed" — either way nothing appears in the *arr's Activity → Queue. The same breakage also empties the quality-profile dropdowns in Seerr → Settings → Services, so profiles you set up via Profilarr "disappear" from Seerr.

If `docker logs seerr` shows

```
Failed to send movie request to Radarr due to connection or configuration error ... "errorMessage":"radarrTags.find is not a function"
```

that is not a tags problem. It is Seerr choking on an HTML page where it expected a JSON array — the whole connection is bad, and profiles, root folders and tags are all coming back as the *arr's web page.

**These connections are hand-entered in Seerr's UI and no script touches them.** `bootstrap.py` wires Prowlarr↔*arr and *arr↔SAB; Seerr's Services config lives in its own `settings.json`, so it is the one link that survives every script re-run — correct or not. (This section used to say re-running `bootstrap.py` re-establishes it. It never did.)

1. `bash scripts/verify-stack.sh` — the **Seerr wiring** section makes Seerr itself fetch each server's quality profiles and names what's wrong.
2. Seerr → Settings → Services → Radarr/Sonarr → **Test**. Red with a correct hostname and key usually means a stale **Base URL**: `/radarr` and `/sonarr` predate the Tailscale Services migration — the same leftover as the `'doctype'` indexer failure below, in Seerr's copy of the config. The *arrs serve at root now and answer any unknown path with their SPA page as **HTTP 200**, so nothing errors until Seerr tries to parse the HTML as JSON. **Blank the Base URL field**, save, re-Test.
3. Test green but submits still fail → Seerr → Issues tab, and confirm the chosen quality profile still exists in the *arr — deleting/re-creating a profile there strands the id Seerr stored (verify-stack checks this too).
4. After fixing: failed requests don't resend themselves. Seerr → Requests → filter **Failed** → **Retry** each.
5. Remember the 4K rule: 4K requests always require manual approval by design, so "waiting" there is intended behavior, not a broken link.

---

## `'doctype' is an unexpected token` on an *arr indexer

**Symptom**: Sonarr/Radarr/Lidarr → Settings → Indexers → Test fails with

```
Unable to connect to indexer: 'doctype' is an unexpected token.
The expected token is 'DOCTYPE'. Line 1, position 3.
```

**This is not a connectivity failure.** It is .NET's XML parser being handed an
HTML page. Something answered on the other end — it just answered with a web
page where the *arr expected Newznab XML. "Unable to connect" is the *arr
mislabelling a parse error, and it sends people to check networking that is
already fine.

Prowlarr syncs each indexer into the *arrs as a Newznab entry pointing back at
Prowlarr itself — `http://gluetun:9696/<prowlarr indexer id>/` with API path
`/api`. So the *arr fetches `http://gluetun:9696/<id>/api?t=caps`. If that
misses Prowlarr's `/{id}/api` route, the request falls through to Prowlarr's
web UI and the *arr gets that page's HTML.

Note **Prowlarr's own indexer Test stays green** the whole time. That tests
Prowlarr → indexer. The broken hop is *arr → Prowlarr, which nothing tests
until you hit this.

### Which of the three is it

Run on the host, from `/mnt/user/appdata/homeserver/homeserver`:

```bash
# 1. What URL is the *arr actually calling? (sonarr shown; 7878/v3 radarr, 8686/v1 lidarr)
SKEY=$(grep ^SONARR_API_KEY .env.docker | cut -d= -f2)
curl -s -H "X-Api-Key: $SKEY" http://localhost:8989/api/v3/indexer \
  | python3 -c 'import json,sys
for i in json.load(sys.stdin):
    u=next((f["value"] for f in i["fields"] if f["name"]=="baseUrl"),"")
    print(i["name"].ljust(35), u)'

# 2. Which indexer ids does Prowlarr actually have?
PKEY=$(grep ^PROWLARR_API_KEY .env.docker | cut -d= -f2)
curl -s -H "X-Api-Key: $PKEY" http://localhost:9696/api/v1/indexer \
  | python3 -c 'import json,sys; print([(i["id"],i["name"]) for i in json.load(sys.stdin)])'

# 3. Replay the exact request the *arr makes (substitute the id from step 1)
curl -s "http://localhost:9696/<id>/api?t=caps&apikey=$PKEY" | head -c 300
```

**Check the sync level first**, because it changes what all of this means:

```bash
curl -s -H "X-Api-Key: $PKEY" http://localhost:9696/api/v1/applications \
  | python3 -c 'import json,sys
for a in json.load(sys.stdin): print(a["name"], a.get("syncLevel"))'
```

If the app is `disabled`, **none of the table below applies**. Prowlarr excludes
disabled apps from `SyncEnabled()`, so it will never add or remove indexers
there — that *arr is hand-managed, its indexers are supposed to point straight
at the indexer, and an empty list means nothing is set up rather than something
is broken. Skip to the last section.

| What you see | Cause | Fix |
|---|---|---|
| Step 1 URL contains `/prowlarr/` | **Stale UrlBase.** Definition was synced before the Tailscale Services migration, when these apps served under a path prefix. | Re-run `bootstrap.py` (below). |
| Step 1 id is missing from step 2's list | **Orphan.** The indexer was deleted and re-added in Prowlarr, so it came back with a new id — including when re-adding is how its categories got fixed. | Re-run `bootstrap.py`. The forced sync removes these itself. One that survives means Prowlarr could not reach that *arr — test the app connection; **do not delete it by hand**. |
| Step 3 returns XML, but the *arr still fails | The *arr's stored definition disagrees with Prowlarr. | Re-run `bootstrap.py`. |
| Step 3 returns an HTML page from the **indexer's** site | Account expired, API key wrong, rate limited, or a Cloudflare interstitial — Prowlarr proxies the body through verbatim. | Prowlarr → Indexers → Test. Fix at the indexer, not here. |

### The fix, for a sync-enabled app

```bash
python3 scripts/bootstrap.py
```

It issues a **forced** `ApplicationIndexerSync`, which is what re-pushes
definitions Prowlarr otherwise considers unchanged — from Prowlarr's side
nothing about the indexer *has* changed when what moved is `prowlarrUrl` or
`syncCategories`, so an unforced sync skips it. The script then reports each
*arr's indexer URLs so you can see the result rather than assume it.

> **That command deletes as well as adds.** `ApplicationService.cs:125` is
> `SyncIndexers(enabledApps, indexers, true, ForceSync)` against the signature
> `(applications, indexers, removeRemote = false, forceSync = false)` — so
> `removeRemote` is **true**. Prowlarr adopts indexers it finds in the *arr that
> were "setup manually in the app" into its mapping table, then removes any
> whose mapped Prowlarr indexer no longer exists. Hand-added indexers in a
> sync-**enabled** *arr can be deleted by it. Apps with sync disabled are never
> touched, which is what makes disabling the sync the safe way to hand-manage
> one *arr.

Recovery if indexers were lost this way: Sonarr writes weekly backups to
`/mnt/user/appdata/sonarr/Backups/scheduled/`. Read one without a destructive
restore —

```bash
mkdir -p /tmp/peek && cd /tmp/peek
unzip -o /mnt/user/appdata/sonarr/Backups/scheduled/<newest>.zip >/dev/null
python3 - <<'PY'
import sqlite3, json, glob
cur = sqlite3.connect(glob.glob("**/sonarr.db", recursive=True)[0]).execute("SELECT * FROM Indexers")
cols = [d[0] for d in cur.description]
for row in cur:
    r = dict(zip(cols, row))
    print(r.get("Name"), "|", r.get("Implementation"))
    print("   ", r.get("Settings"))
PY
```

— then re-create what it shows in the UI.

> Before this was fixed, `bootstrap.py` posted to `/api/v1/applications/sync` —
> not a Prowlarr endpoint, and never one. It 404'd on every run, the status was
> never checked, and it printed `✓ Prowlarr: indexer sync triggered` regardless.
> If you are debugging a stack that predates that fix, that success line means
> nothing.

`bash scripts/verify-stack.sh` checks all of this on every run.

---

## Prowlarr keeps resetting an *arr's indexer categories

**Symptom**: you set an indexer's categories in Sonarr (or Radarr/Lidarr), and
some time later they are back to a narrower set — often a single top-level
category. It looks like Prowlarr is "unchecking the TV category".

It is doing exactly that, and it is two separate mechanisms compounding.

**1. `bootstrap.py` used to overwrite your selection.** `add_app()` reconciled
`syncCategories` on every run, forcing Prowlarr's per-app category list back to
the one hardcoded in the script. That `PUT` raises `ProviderUpdatedEvent`, which
triggers a sync, which rewrites the *arr. Fixed: `syncCategories` is now set
**only when the connection is first created** and never reconciled afterwards —
it is your choice, not the script's. `prowlarrUrl`, `baseUrl` and `apiKey` are
still reconciled, because those track `docker-compose.yml`.

**2. Prowlarr narrows to the intersection.** `Sonarr.cs:272` sets the synced
indexer's `categories` field to `SupportedCategories(app.SyncCategories)` — the
intersection of the app's list with what that indexer *advertises in its caps*.
`IndexerCapabilitiesCategories.cs:131` walks top-level categories **and their
subcategories**, so the comparison is against the flattened tree. A category you
select that the indexer does not advertise is silently dropped; selecting more
of them does not widen anything.

To see the real ceiling, walk `subCategories` — a flat read of `categories`
shows only the parents (`1000`, `2000`, `5000`…) and badly understates it:

```bash
PKEY=$(grep ^PROWLARR_API_KEY .env.docker | cut -d= -f2)
curl -s -H "X-Api-Key: $PKEY" http://localhost:9696/api/v1/indexer \
  | python3 -c 'import json,sys
def walk(cs):
    for c in cs or []:
        yield c["id"]
        yield from walk(c.get("subCategories"))
WANT={"Sonarr":{5000,5010,5020,5030,5040,5045,5050,5060,5070,5080},
      "Radarr":{2000,2010,2020,2030,2040,2045,2050,2060},
      "Lidarr":{3000,3010,3020,3030,3040}}
for i in json.load(sys.stdin):
    ids={c for c in walk((i.get("capabilities") or {}).get("categories")) if c<100000}
    print(i["name"], "advertises:", sorted(ids))
    for app,want in WANT.items():
        print("   ->", app, "would receive:", sorted(ids & want) or "NOTHING - will not sync")'
```

Categories at `100000+` are Prowlarr's indexer-specific namespace and never
intersect a standard list, so they are filtered out above. If an app's row says
`NOTHING`, that indexer is skipped for that app entirely — `AddIndexer` returns
early when the intersection is empty.

**If you want an *arr's indexers under your own control**, set its Prowlarr
connection to **Sync Level: Disabled** (Prowlarr → Settings → Apps). Prowlarr
then neither adds, updates, nor removes indexers there, and `bootstrap.py`
leaves the connection alone and reports the disabled state on each run rather
than treating the empty/direct indexer list as a fault. Add the indexers
directly in that *arr instead.

---

## SAB says Completed, Sonarr's queue says "Automatic import is not possible"

**Symptom**: items pile up in Sonarr → Activity → Queue as *Completed* with a warning icon. SAB's queue is empty and its history shows them all Completed. Nothing is actually stuck in SAB — the download finished, Sonarr refused to import it. SAB is just the first UI you look at.

**Why it happens**: grabs come from NZBGeek via Prowlarr, which returns results by TVDB id, so Sonarr matches the *grab* by id. At import time there is no id, only the folder name, and Sonarr requires that name to parse back to the same series. When it can't, you get "Found matching series via grab history, but release was matched to series by ID. Automatic import is not possible." This gate is deliberate and, in the 2026-10 batch, correct about a quarter of the time: the name didn't match because the file was *not* the episode Sonarr grabbed it for.

**Triage, per item** (`sonarr → Activity → Queue → ⓘ`, or the API):

```bash
# What's refused and why (one line per item)
curl -s -H "X-Api-Key: $SONARR_KEY" 'http://127.0.0.1:8989/api/v3/queue?pageSize=100' \
  | jq -r '.records[] | "\(.title) :: \(.statusMessages[].messages[])"'
# What Sonarr parses the folder name as (and which series/episode it resolves to — often none)
curl -s -G -H "X-Api-Key: $SONARR_KEY" --data-urlencode "title=<release name>" http://127.0.0.1:8989/api/v3/parse \
  | jq '{seriesTitle:.parsedEpisodeInfo.seriesTitle, season:.parsedEpisodeInfo.seasonNumber, eps:.parsedEpisodeInfo.episodeNumbers, series:.series.title}'
```

Then compare three things: the folder name, the **file name inside it**, and the episode Sonarr grabbed it *for* (`episodeId` on the queue record). Patterns seen so far:

| Pattern | Example | Verdict |
|---|---|---|
| Series title ambiguous without year | `Monster.S03E08...` for "Monster (2022)" — season 4 imported fine because those releases said `Monster.2022` | Content is right. Manual Import. Will recur for every release of that show that omits the year; no local alias fix exists in Sonarr v4. |
| Poster mangled the title | `13.13.Reasons.Why.S01E09` | Content is right. Manual Import. |
| Release year ≠ series year | `Dream.High.2012.S02E13` on a 2011 series (sequel season) | Content is right *if* the SxxEyy already follows TVDB numbering. Manual Import. |
| Sequel indexed as its own show | `Dream.High.2.S01E15` grabbed for *season 1* of Dream High | **Wrong content** — it's season 2. Delete + blocklist. The indexer files the sequel under the parent's TVDB id as S01, so every S1 search re-grabs it; a release profile on that series with `/Dream[._ -]High[._ -]2[._ -](2012[._ -])?S01/i` as an *ignored* term stops it (tag `dreamhigh-s1-guard`). |
| Companion/aftershow | `13.Reasons.Why.Beyond.the.Reasons.S02E01` grabbed for S02E01 | **Wrong content**. Delete + blocklist. |
| Folder and file disagree | folder `...S03E08`, file inside `...S03E03 - Pacific Northwest` | **Mislabeled upload**. Delete + blocklist. |
| "Episode NxMM was unexpected considering the folder name" | same as above, Sonarr caught it | same |
| PROPER/REPACK of an episode you already have, "Not a Custom Format upgrade" | `Ted.Lasso.S04E08.PROPER` scoring below the existing ATVP Atmos file | Config bug, not a bad file: Media Management → Propers and Repacks was *Prefer and Upgrade*, which grabs any proper regardless of CF score, then the import gate applies the score. Set to **Do not prefer** (done 2026-10-11) so CF scoring decides at grab time too. |

Manual Import of the good ones can be driven from the API with the folder's `downloadId` so the queue item clears itself: `GET /api/v3/manualimport?downloadId=<id>` returns a proposal with quality/languages already parsed; set `seriesId`/`episodeIds` and POST it as `{"name":"ManualImport","files":[...],"importMode":"auto"}` to `/api/v3/command`. Delete the bad ones with `DELETE /api/v3/queue/<id>?removeFromClient=true&blocklist=true` — `skipRedownload=false` triggers the re-search immediately.

**Afterwards, check the re-grabs too.** The first automatic replacement for the Bourdain item above was `...S03E08.Argentina.HMAX...` — Argentina is TVDB S03E13 and was already in the library. Which leads to:

### HBO Max–sourced episodes are numbered in HBO Max's order, not TVDB's

**Symptom**: files import without complaint, but the episode title embedded in the release name (`...S03E01.Russia...`) is not the title TVDB gives that slot (`S03E01 Ireland`). Plex then plays the wrong episode under the right name. Found on 2026-10-11 across **83 of 118** Anthony Bourdain: No Reservations files and 4 Parts Unknown files, all `HMAX` releases, all imported automatically — nobody mis-clicked anything. Releases from AMZN, NF, DVD and scene groups followed TVDB order and were fine.

**Detect** (library-wide): for every episode file, pull the text between `SxxEyy` and the first quality token out of `sceneName`/`originalFilePath`, normalise it, and compare to the TVDB title of the episode Sonarr mapped the file to. Abbreviations ("Pacific NW", "Koreatown" for TVDB's "Los Angeles") are the only false positives once quality tokens are stripped. A multi-episode file (`S02E12E13`) maps to several episodes — join their titles before comparing.

**Fix**: do not re-import through Sonarr one file at a time — slots overlap, and Sonarr treats an import into an occupied slot as an upgrade and will recycle the occupant before the occupant has been moved to *its* right slot. Instead: compute the whole permutation (release title → TVDB episode), detect collisions (two files landing on one episode: keep the better quality, park the other *outside* the library), rename on disk with the `SxxEyy` token swapped and the file moved to the right `Season N`/`Specials` folder, then **Rescan Series**. The rescan drops the stale records and re-imports from the corrected file names. Renames preserve inodes, so hardlinks survive. The 2026-10-11 run moved 87 files and parked 5 duplicates in `/mnt/user/data/usenet/complete/tv/_dupes_bourdain/` with a `remap-log-*.json` of every old → new path beside them; delete that folder once you're satisfied.

**Prevent**: both Bourdain series carry tag `no-hmax-order`, bound to a release profile that ignores `/\bHMAX\b/i`. Extend the tag to any other show whose streaming order diverges from TVDB. (Sonarr has no per-show "trust the title, not the number" mode.)

---

## Imports cost double disk space (hardlinks broken)

**Symptom**: Radarr successfully imports, but `/mnt/user/data/media/movies/X.mkv` AND `/mnt/user/data/usenet/complete/movies/X.mkv` exist as separate full-size files. `du -sh` shows roughly 2× the expected library size.

Cause is always one of two things:

1. **Source and destination are on different mounts.** Hardlinks can't cross mountpoints. In this stack, both `usenet/` and `media/` live under `/mnt/user/data`, which every container in the media path mounts at `/data` — so this should never fail *unless* someone changed the compose mount structure.
   - Verify: `docker exec radarr stat -f /data/usenet/complete/movies /data/media/movies` — `Block size` and `Total blocks` fields should match.

2. **Hardlinks tunable is disabled in Unraid.** Global Share Settings → Tunable (support Hard Links) must be enabled. `setup-unraid.sh` sets this automatically via `shareHardLinks=yes` in `/boot/config/share.cfg`, but a UI toggle or an Unraid upgrade can undo it.
   - Fix: Unraid UI → Settings → Global Share Settings → Tunable (support Hard Links) → Yes → Apply. Re-try an import.

**Also verify at the app level:** Radarr/Sonarr → Settings → Media Management → "Use Hardlinks instead of Copy" must be on. `bootstrap.py` sets this (`copyUsingHardlinks: true`). If off, toggle it and re-import an existing file to prove it stuck.

---

## Plex isn't using hardware transcoding

**Check in order:**

1. **Plex Pass active?** Hardware transcoding requires Plex Pass. Without it, the toggle appears but is ignored at runtime. Plex Web → Settings → Server → Plex Pass.

2. **GPU visible inside the container?**
   ```bash
   docker exec plex nvidia-smi
   ```
   Should show the RTX 3050. If `command not found` or "NVIDIA-SMI has failed", the Nvidia-Driver + nvidia-container-toolkit plugins on Unraid haven't installed correctly. Re-install, reboot, repeat the test.

3. **Transcoder set to NVENC?** Plex Web → Settings → Transcoder → "Use hardware acceleration when available" checked, and the GPU device selected. Plex remembers this per-server; it must be set via the UI (no API).

4. **Actually observe a transcode**:
   ```bash
   watch -n 2 'docker exec plex nvidia-smi'
   ```
   During an active transcode, `Volatile GPU-Util` should be 20–80% and the Plex process appears in the GPU process list. If not, Plex is software transcoding — confirm by checking Plex Web → Status → Now Playing and looking for "(hw)" on the transcode line.

5. **Hit the session cap?** Only relevant in theory — the 3050 allows **12** concurrent NVENC sessions ([NVIDIA matrix](https://docs.nvidia.com/video-technologies/video-codec-sdk/nvenc-application-note/index.html)). If this is ever the answer you have a scaling problem, not a config problem.

---

## The Plex app says "Server is Outdated"

The rewritten Plex apps (iOS 2025, then Android, Apple TV, Fire TV) refuse a server below a minimum version and show *Server is Outdated*. The trap: **the apps do not ask the server what version it runs.** They read the account's resource list on plex.tv, and plex.tv fills that record from whatever last talked to it *with the server's token*. Here the server was fully current the whole time and the record said otherwise.

**What happened on this box (2026-09).** `bootstrap.py` had seeded Tautulli's `pms_token` with the server's own `PlexOnlineToken` (PR #40, 2026-09-08). Every call Tautulli makes to plex.tv carries `X-Plex-Product: Tautulli` and `X-Plex-Version: v2.18.1`; with the server's token, plex.tv applied those headers to the *server's* device record. The account's resource list then read `productVersion="v2.18.1"` for a server actually running 1.43.4.10903 (and the account's device list named that same record `bb87411c41ed (Tautulli)`, after Tautulli's container), and iOS compared "v2.18.1" against its floor and refused. The server re-publishes itself to plex.tv on start and once a day, which corrected the record — and Tautulli's startup refresh plus its 12-hourly user/library refresh put it straight back. Hence "after restarts": the whole stack restarts together, Plex publishes the truth, Tautulli overwrites it seconds later. Tautulli's maintainer names token reuse as the cause and the only fix ([Tautulli#2723](https://github.com/Tautulli/Tautulli/issues/2723)); the Plex forums have carried the same false positive since April 2025 without attribution.

The first theory — that the `:public` image tag had left the server stale — was wrong, and worth remembering *why*: it checked the server's version, which is not the number the apps use.

**Check:**

```bash
# All of it in one place: the running version, what the public channel offers,
# what plex.tv is TELLING THE APPS this server runs, and whose token Tautulli holds.
bash /mnt/user/appdata/homeserver/homeserver/scripts/verify-stack.sh --quick 2>&1 | sed -n '/Plex version/,/AI plane/p'

# By hand. What the apps see (uses the server's token from Preferences.xml, prints nothing secret):
TOK=$(grep -o 'PlexOnlineToken="[^"]*"' "/mnt/user/appdata/plex/Library/Application Support/Plex Media Server/Preferences.xml" | cut -d'"' -f2)
curl -s -H "X-Plex-Token: $TOK" 'https://plex.tv/api/v2/resources' | grep -o '<resource[^>]*provides="server"[^>]*>' | grep -oE '(name|product|productVersion)="[^"]*"'

# What is actually running. NOT `grep -o version=` on /identity — the XML prolog's version="1.0" wins.
curl -s http://localhost:32400/identity | grep -o 'MediaContainer[^>]*version="[^"]*"'
```

If plex.tv's `productVersion` is not the server's version — or `product` is not `Plex Media Server` — something is talking to plex.tv with the server's token. Tautulli is the known one; check by comparing its `pms_token` in `homeserver/configs/tautulli/config.ini` with the token above (`verify-stack.sh` does this without printing either).

**Fix:**

1. **Give Tautulli its own token.**
   ```bash
   python3 /mnt/user/appdata/homeserver/homeserver/scripts/bootstrap.py --only tautulli
   ```
   That mints one through plex.tv's PIN flow, stops Tautulli *before* writing it (Tautulli rewrites `config.ini` from memory on shutdown, so write-then-restart silently keeps the old token — that cost one attempt on 2026-09-17), starts Tautulli, and restarts Plex. The manual equivalent is Tautulli → Settings → Plex Media Server → **Fetch Token** and sign in, then `docker restart plex`. Never paste the server's token back in. A full `bootstrap.py` run does the same step, but also re-runs everything else (see TODOS.md about re-added indexers).
2. **Confirm what the apps see** — re-read the plex.tv record from the Check block above, or re-run `verify-stack.sh`; `productVersion` should match `/identity` within a minute of Plex coming back up.
3. **Re-open the app.** It caches the resource list briefly; kill and relaunch if it still complains.

**If plex.tv and `/identity` agree and the server is genuinely behind**, that is the other, rarer path — the image's boot-time update check. `plexinc/pms-docker` runs `50-plex-update` on every start: one `curl -s` to plex.tv, no retry, silent `exit 0` on failure. On `:latest` (what this stack runs, with `PLEX_UPDATE_CHANNEL=16`) a failure just leaves the baked build, at most a monthly pull behind; `docker restart plex` retries it, and `docker compose pull plex && docker compose up -d plex` moves the floor. Never "fix" this by going back to `:public` — that tag contains no server at all, so the fetch becomes the only source of one (compose comments and [decisions.md](decisions.md#plex-tracks-latest-not-public)).

---

## Cache pool fills or nearly full

See [disaster-recovery.md#cache-pool-fill](disaster-recovery.md#cache-pool-fill) for the triage script. Shortest fix for an emergency:

```bash
# Anything orphaned in the Plex transcode dir (should always be empty at rest):
rm -rf /mnt/user/appdata/plex-transcode/*

# Prune dangling Docker images:
docker image prune -f

# Stuck SAB downloads in incomplete that haven't moved in days:
ls -lah /mnt/user/usenet-incomplete/
# (manually remove anything you're sure is stuck)
```

---

## A drive shows disabled/red, or the parity check reports errors

**Symptom**: Unraid dashboard shows a drive disabled (red ✕) or emulated, or a parity check finishes with sync errors.

Not a Docker problem — don't touch the stack. Go straight to [disaster-recovery.md#single-array-drive-failure](disaster-recovery.md#single-array-drive-failure) (data disk) or [disaster-recovery.md#parity-drive-failure](disaster-recovery.md#parity-drive-failure) (parity disk) for the replacement and rebuild procedure. Two things worth knowing while you get there: the array keeps serving reads while degraded (parity reconstructs on the fly), so media playing fine does **not** mean nothing is wrong — and until the rebuild completes, a second failure is unrecoverable, so avoid heavy writes.

---

## Admin UIs unreachable over Tailscale

`https://radarr.<tailnet>.ts.net/` doesn't load from a tailnet device.
There is no DNS layer and no proxy layer to bisect any more — a service either
resolves and serves, or its advertisement isn't active.

```bash
tailscale serve status --json   # is svc:radarr advertised and active? (plain `status` prints "No serve config" on 1.96)
tailscale status                # is this host still on the tailnet?
curl -fsS http://127.0.0.1:7878/ping   # is the backend itself alive?
```

Work the three in that order; they isolate cleanly.

1. **Backend dead** (`curl` to loopback fails) → the container is the problem,
   not ingress. `docker compose ps radarr` / `docker compose logs radarr`.
2. **Backend fine, service not listed by `tailscale serve status --json`** → the
   advertisement was lost. Re-issue it:
   ```bash
   tailscale serve --service=svc:radarr --bg 127.0.0.1:7878
   ```
3. **Advertised but inactive** → host approval. Check admin console →
   **Services** → the service → **Service hosts**. Approve if pending. Services
   is in public beta and the daemon does not always pick up an approval that
   lands after the advertisement. Re-issue the advertisement first — this is
   safe from any shell and cannot disconnect you:
   ```bash
   tailscale serve --service=svc:<name> --bg 127.0.0.1:<port>
   ```
   Only if that fails, restart the daemon — and **never over a Tailscale SSH
   session**. `tailscale down` drops the tunnel your shell runs through, so the
   shell dies before `up` executes and the box is left off the tailnet with no
   remote way back in. Use the Unraid web terminal over the LAN, iDRAC's
   virtual console, or a LAN SSH session:
   ```bash
   tailscale down ; tailscale up --ssh --advertise-tags=tag:server
   ```
4. **Certificate warning in the browser** → MagicDNS or HTTPS is disabled at
   the tailnet level. Admin console → **DNS** → both must be on.

**The Unraid GUI is unaffected by all of the above.** `http://<server-name>/`
and Tailscale SSH do not depend on Docker or on any service advertisement — if
those are down too, the problem is the host or the tailnet, not ingress.

Plex (port 32400) is fronted by nothing — it's the only service on the router port-forward. If Plex is the one that's down, check router port-forward config and that the Plex container is healthy (`docker compose ps plex`).

---

## Gluetun kill-switch engaged (SAB / Prowlarr offline)

SAB UI doesn't load, Prowlarr UI doesn't load — `https://sab.<tailnet>.ts.net/` and `https://prowlarr.<tailnet>.ts.net/` hang or refuse. `docker compose ps` shows `gluetun` as `unhealthy` or `restarting`.

This is the kill-switch doing its job: Mullvad dropped, and gluetun's firewall has blocked all egress for every container sharing Gluetun's netns (SAB, Prowlarr) until the tunnel comes back up. **Do not disable the kill-switch to work around this** — that reverts the whole threat-model assumption.

1. `docker logs gluetun --tail 50` — look for WireGuard handshake failures or DNS resolution errors.
2. Verify `VPN_PRIVATE_KEY`, `VPN_ADDRESS`, `VPN_CITY` in `.env` match a current Mullvad WireGuard config. Mullvad occasionally revokes keys; regenerate via the account page if needed.
3. `docker compose up -d gluetun` — forces a clean reconnect.
4. If Mullvad itself is having an incident (rare but not unprecedented), SAB / Prowlarr will stay offline until it recovers. That's intended behavior — nothing in this stack should ever egress on the home WAN IP for Usenet / indexer traffic.

The *arrs, Bazarr and Seerr stay up through this, but their outbound calls go through Gluetun's proxy and fail with it — see the next section.

---

## Metadata, posters, subtitles or Seerr's Discover page stop loading

Radarr/Sonarr/Lidarr show "Unable to connect to …" health warnings or refresh failures, Bazarr finds no subtitles and logs `ProxyError`, or Seerr's Discover page is empty — while the UIs themselves load fine and existing library items are untouched.

These five apps send outbound HTTP through Gluetun's proxy (`gluetun:8888`). Run `bash scripts/verify-stack.sh` and read the **Egress** section first; it separates the cases below.

1. **Everything external fails, in all five apps.** Gluetun is down or the proxy is off. `docker ps` — is `gluetun` healthy? `docker inspect gluetun | grep HTTPPROXY` — must show `HTTPPROXY=on`. Fix Gluetun (previous section). **Do not turn the proxy off in the apps to get lookups back** — that puts them on the home IP, and nothing will remind you to turn it back on.
2. **One service fails, the rest work** (TMDB fine, one subtitle provider or one list returning 403 / 429 / a CAPTCHA page). That service is blocking or rate-limiting Mullvad's exit. Add that one hostname to that app's bypass list — *arr: Settings → General → Proxy → Ignored Addresses; Bazarr: Settings → General → Proxy → Ignored Addresses; Seerr: Settings → Network → Proxy Ignored Addresses (then restart Seerr). That host will see the home IP again; that is the trade. Switching `VPN_CITY` is the alternative when many services object to the same exit.
3. **Grabs stop: "Unable to connect to SABnzbd" / all indexers unavailable in an *arr.** `gluetun` has fallen out of that *arr's bypass list, so its calls to SAB and Prowlarr are being proxied back to the proxy. `python3 scripts/bootstrap.py --only egress` rewrites the list.
4. **Seerr can't reach Plex, Radarr or Sonarr, or Plex sign-in fails, right after enabling its proxy.** Its bypass filter is missing `radarr`, `sonarr` or `*.plex.direct` — Seerr's "bypass local addresses" covers private IPs only, not hostnames. Set **Proxy Ignored Addresses** to `radarr,sonarr,lidarr,plex,*.plex.direct` and restart Seerr.
5. **Everything works but verify-stack says an app's proxy is NOT enabled.** That is the silent failure this check exists for: the setting was cleared and the app is on the home IP. *arrs: `python3 scripts/bootstrap.py --only egress`. Bazarr/Seerr: re-enter it ([deployment.md](deployment.md), Step 6, "Outbound proxy").

`docker exec radarr curl ifconfig.me` is **not** a test of any of this — it ignores the app's proxy setting and always shows the home IP. `docker exec radarr curl -x http://gluetun:8888 https://am.i.mullvad.net/json` tests the path.

---

## A container keeps restarting

**Diagnose**:
```bash
docker compose ps                       # which one?
docker compose logs --tail 100 <name>   # why?
```

Common patterns:

- **Config file permission denied** — `configs/<service>/*.{ini,xml,json}` is mode 0600 and the container's PUID/PGID can't read it. Either the bind-mount is pointed at a world-readable path (expected: mode 0600 is still readable *by the owner*, which is `nobody:users` / PUID 99:100) or ownership is wrong. Check with `stat /mnt/user/appdata/homeserver/homeserver/configs/<service>/*`.

- **Port conflict** — some other process (host-side) is on the mapped port. `ss -tlnp | grep :<port>` on the host. Almost always a stale container; `docker ps -a | grep <name>` to find and remove it.

- **OOM kill** — `docker inspect <name> --format '{{.State.OOMKilled}}'` returns `true` means the memory limit (see compose `deploy.resources.limits`) is too tight. Either genuine memory leak in the app, or the limit was set too low for this deployment's load.

- **Healthcheck failing on startup** — `docker inspect <name> --format '{{json .State.Health}}'` shows last exit code and stdout. If the check is timing out, consider bumping `start_period:` in compose for that service (the service works but takes longer than expected to come up).

---

## `docker ps` says "Up (healthy)" but the service is dead

Symptoms: a dependent container is unhealthy with "No route to host" to the dead one's
IP; `docker exec <name> …` fails; `docker inspect <name>` says `exited` while `docker ps`
says `Up … (healthy)`; `restart: unless-stopped` has done nothing; `docker compose up -d`
skips it as already running.

This is dockerd that could not write its own state when the container died. Seen
2026-10-08: the cache pool hit ENOSPC at 02:55 and `nextcloud-db` went down for a week.
`/var/lib/docker` is a **directory on the cache pool** on this box (not a vDisk), so a full
cache takes dockerd's bookkeeping with it. The cause is recorded on the container:

```bash
docker inspect <name> --format '{{.State.Status}} | {{.State.Error}}'
```

`verify-stack.sh` prints that field for every expected container; run it before guessing.

**Fix** (data in bind mounts is untouched; this only repairs dockerd's view):

```bash
docker start <name>
```

If that fails with `endpoint with name <name> already exists in network <net>`, the
network store kept a stale endpoint from the failed write. Try dropping it:

```bash
docker network disconnect -f <net> <name> && docker start <name>
```

On 2026-10-15 that got the container *started* but not *attached*: the orphan stayed in
`docker network inspect <net>` under the container's name, `disconnect -f` by its
`ep-…` id said "not found", and `connect` said "already exists". That is a corrupted
libnetwork store and nothing container-level clears it. Restart the daemon, which
rebuilds network state on the way up (every container restarts; check Plex sessions
and let SAB resume on its own):

```bash
/etc/rc.d/rc.docker restart
```

Postgres will log "database system was not properly shut down; automatic recovery in
progress" and come up. Then fix whatever filled the cache — see
[Cache pool fills or nearly full](#cache-pool-fills-or-nearly-full) — or it will happen
again; Mover Tuning's watchdog and SAB's 25 GB floor exist because of this one.

---

## After an update, a service is broken

`update-stack.sh` runs a post-update health gate — if it fails, prune is skipped so previous image layers are still on disk. To roll back:

```bash
# Find the old image layer
docker images | grep <service>

# Re-tag it as :release (or whatever the compose tag is)
docker tag <service>:<old-id> <original-image>:release

# Bring the stack back up on the retagged image
docker compose up -d <service>
```

Then pin that service's tag to a specific version in `docker-compose.yml` until upstream fixes whatever broke.

**Plex is the one service where the retag alone does not hold.** `plexinc/pms-docker:latest` has the server baked in, so the retagged image does start the older build — but the image's boot-time update check (`50-plex-update`) runs on every start and, if plex.tv answers, upgrades the writable layer straight back to the current public release. For Plex, go directly to the second step: pin `image: plexinc/pms-docker:<version>` (tags like `1.43.4.10903-e5521bd8c` exist on Docker Hub for every release). A version tag matches what is installed, so the init script short-circuits before it ever calls plex.tv, and the pin genuinely holds. `verify-stack.sh` warns while a pin is in place so it does not get forgotten. Never "roll back" Plex to `:public` — that tag contains no server at all (see [The Plex app says "Server is Outdated"](#the-plex-app-says-server-is-outdated)).

---

## bootstrap.py fails "did not come up within 180s"

A service's healthcheck isn't passing or port isn't bound. `wait_for` reports the last error — `connection refused` means the container's HTTP server hasn't started yet; `HTTP 5xx` means it started but is broken; `timeout` means the network path is broken.

1. `docker compose ps` — is the service `healthy`? If it says `starting` for >5 minutes, something's wrong with that service specifically. `docker compose logs <service>` for specifics.
2. On Unraid, `bootstrap.py`'s pip deps install to `/tmp/bootstrap-deps`, which is cleared on reboot. That's fine (the script reinstalls on each run), but if the reboot happened mid-run you may have a partial install. Re-run from scratch.

---

## Ollama is slow, or a model won't fit

1. **Is it running on the GPU at all?** `curl -s http://127.0.0.1:11434/api/ps` — `size_vram: 0` means Ollama placed the model entirely on CPU. An empty list just means nothing is loaded right now, which is normal after 60s idle.
2. **The model is too big.** 2 GiB of the 6 GB card is reserved for Plex, leaving ~4 GB. Anything bigger spills layers to CPU — correct behaviour, since the alternative is a transcode that can't allocate. Use a smaller model ([software.md](software.md#model-sizing)), or lower `OLLAMA_GPU_OVERHEAD_BYTES` if you're willing to give Plex less headroom.
3. **Context length is eating the VRAM.** KV cache scales linearly with `OLLAMA_CONTEXT_LENGTH`; at 16K it can exceed the weights. Drop back to 4096.
4. **First request after an idle period is slow.** Expected — `OLLAMA_KEEP_ALIVE=60s` unloaded the model and it re-loads from SSD. One slow request, then normal.

`.env` changes here need `docker compose --env-file .env.docker up -d` to take effect (Compose resolves environment at container-create time, so `restart` alone won't do it).

---

## Plex fell back to CPU transcoding while a model was loaded

Ollama has no awareness of Plex — `OLLAMA_KEEP_ALIVE` is an idle timer, not a response to GPU pressure. The 2 GiB reservation is what guarantees Plex can allocate, so this only happens when Plex needs *more* than the reservation at that moment: realistically two or more concurrent 4K HDR tone-mapping transcodes.

Confirm it's actually VRAM and not the usual suspects:

```bash
docker exec ollama nvidia-smi --query-gpu=memory.used,memory.total --format=csv
curl -s http://127.0.0.1:11434/api/ps    # is a model resident?
```

If VRAM is near the 6 GB ceiling with a model resident, in increasing order of cost:

1. Raise `OLLAMA_GPU_OVERHEAD_BYTES` (e.g. `3221225472` for 3 GiB) and `docker compose --env-file .env.docker up -d ollama`.
2. Shorten `OLLAMA_KEEP_ALIVE` so the window of exposure is smaller.
3. Run a smaller model.
4. Unload on demand: `curl -s http://127.0.0.1:11434/api/generate -d '{"model":"<model>","keep_alive":0}'`.

If VRAM is *not* the problem, this is the ordinary "Plex isn't using hardware transcoding" path above — check Plex Pass first.

[decisions.md](decisions.md#local-ai-on-the-transcode-gpu) documents the Plex-polling preemption daemon that was built for this case and set aside, if it ever becomes worth reviving.

---

## A container can't reach Ollama

Ollama listens only on the `ai` network and host loopback. It is deliberately advertised as no Tailscale Service, so there is no hostname for it at all.

```bash
# From the host
curl -s http://127.0.0.1:11434/api/tags

# From the consumer container — must be on the `ai` network
docker inspect -f '{{json .NetworkSettings.Networks}}' <container> | tr ',' '\n' | grep -o '"[a-z_]*"' | head
```

Expect `ai` in that list. This is the normal cause — access is opt-in, and **no container is on `ai` by default**. Fix depends on where the container is defined:

- **A service in `docker-compose.yml`** — add `ai` to its `networks:` list, then `docker compose --env-file .env.docker up -d <service>`.
- **An Unraid template container** — Docker tab → Edit → **Network Type** → `ai` → Apply. If `ai` isn't in the dropdown, the stack has never been up; start it once so Compose creates the network.

Then confirm from inside the consumer, not from the host:

```bash
docker exec <container> curl -fsS http://ollama:11434/api/tags
```

Use `http://ollama:11434` — not `localhost:11434` (that's the consumer's own loopback), and not the host LAN IP (nothing is bound there).

---

## Actual Budget unreachable, or errors about `SharedArrayBuffer`

**Symptom**: `https://actual.<tailnet>.ts.net/` doesn't load — or it loads and the web client dies with `SharedArrayBufferMissing` / a Secure Context complaint.

Two different failures:

1. **Unreachable** — ordinary ingress, nothing Actual-specific. Work the "Admin UIs unreachable over Tailscale" tree above with `svc:actual` and backend `127.0.0.1:5006`.
2. **Loads but errors** — Actual requires a Secure Context; plain HTTP only works from `localhost`. Check order (HTTPS URL, serve config, tailnet HTTPS certs, COOP/COEP headers) is in [disaster-recovery.md#actual-loads-but-the-web-client-errors-sharedarraybuffermissing](disaster-recovery.md#actual-loads-but-the-web-client-errors-sharedarraybuffermissing). Short version: nothing in this stack sits in front of Actual to break its own headers — if you added a proxy, that's the suspect.

---

## Nextcloud shows "This server is in maintenance mode"

**Symptom**: every Nextcloud page shows the maintenance banner. `docker ps` still shows the container healthy — `status.php` deliberately answers 200 during maintenance.

Almost always a `backup-appdata.sh` run that was killed before its `trap` fired. The one-command fix (`occ maintenance:mode --off`) and the follow-up checks — why it died, whether the database dump is truncated — are in [disaster-recovery.md#nextcloud-is-stuck-in-maintenance-mode](disaster-recovery.md#nextcloud-is-stuck-in-maintenance-mode).

---

## Nextcloud links point at the wrong hostname (and why you won't see a 400)

Nextcloud has a `trusted_domains` list and normally answers `400 You are accessing the
server from an untrusted domain` for anything not on it — the same failure mode as
SABnzbd's `host_whitelist`, which is why `TAILNET_NAME` is a required value in `.env`.

**This deployment never shows that error, and expecting it will send you the wrong way.**
Nextcloud's `TrustedDomainHelper` returns "trusted" unconditionally when `overwritehost`
is set — *"overwritehost is always trusted"* is upstream's own comment — and
`OVERWRITEHOST` is set in `docker-compose.yml` because TLS terminates at tailscaled. So
the untrusted-domain gate is unreachable and `trusted_domains` is never consulted at
request time.

What a mismatch actually looks like: pages load fine, but absolute URLs, share links,
redirects and CalDAV/CardDAV endpoints all point at whatever `OVERWRITEHOST` says. Rename
`svc:nextcloud` without updating it and the browser gets a 200 followed by a redirect to a
name that no longer resolves. Quieter than a 400, and easier to misread as a DNS problem.

`verify-stack.sh` asserts `trusted_domains` directly in its Cloud plane section for exactly
this reason — the ingress probe cannot distinguish good from bad here.

```bash
docker exec -u www-data nextcloud php occ config:system:get trusted_domains
```

Expect `nextcloud.<tailnet>.ts.net` and `nextcloud`. If they're missing or wrong:

```bash
docker exec -u www-data nextcloud php occ config:system:set trusted_domains 0 --value=nextcloud.<tailnet>.ts.net
docker exec -u www-data nextcloud php occ config:system:set trusted_domains 1 --value=nextcloud
```

**Editing `NEXTCLOUD_TRUSTED_DOMAINS` in `docker-compose.yml` will not fix an existing
install.** The image applies that variable only during the initial unattended install; it
is written into `config.php` and never re-read. Fix it with `occ`, and update the Compose
value too so a rebuild-from-scratch is correct.

The other cause is a renamed Tailscale Service. `svc:nextcloud` has to match the trusted
domain — if you renamed it, either rename it back or add the new name with `occ`.

---

## Nextcloud loads but links are `http://`, or the browser blocks mixed content

TLS terminates at tailscaled, so the container sees a plain-HTTP request and generates
`http://` URLs unless told otherwise. The page is served over HTTPS, so the browser then
blocks its own assets.

```bash
docker exec nextcloud printenv | grep -E 'OVERWRITE|TRUSTED_PROXIES'
```

Expect `OVERWRITEPROTOCOL=https`, `OVERWRITEHOST` and `OVERWRITECLIURL` set to the Service
FQDN, and `TRUSTED_PROXIES=172.16.0.0/12`. Unlike the trusted domains, these *are* read
from the environment on every start, so fixing them is:

```bash
docker compose --env-file .env.docker up -d nextcloud
```

Same class of problem as Actual's `SharedArrayBufferMissing`: the transport was never the
issue, the origin scheme is. Nothing in this stack injects headers in front of Nextcloud —
`tailscale serve` terminates TLS and forwards — so if these three are right, look at the
browser cache before looking anywhere else.

---

## Files are on disk but Nextcloud doesn't show them

Nextcloud keeps a file index in its database. Anything written into
`/mnt/user/nextcloud/data` without going through Nextcloud — an rclone restore, a manual copy,
a `mv` — is invisible until the index catches up.

```bash
docker exec -u www-data nextcloud php occ files:scan --all
```

This is also the required last step of any user-file restore
([disaster-recovery.md](disaster-recovery.md)).

The share has SMB export off specifically to make this hard to do by accident. If you
turned it back on, this is the cost.

---

## Nextcloud broke right after running Unraid's New Permissions

**This is the most likely way a working Nextcloud gets broken months from now.** Tools →
New Permissions chowns everything to `nobody:users`. Nextcloud runs as `www-data` (33) and
Postgres as `postgres` (70), so both lose access to their own data.

```bash
bash scripts/verify-stack.sh     # Cloud plane section names the wrong uid
```

Fix:

```bash
cd /mnt/user/appdata/homeserver/homeserver
docker compose --env-file .env.docker stop nextcloud nextcloud-cron nextcloud-db
chown -R 33:33 /mnt/cache/appdata/nextcloud /mnt/user/nextcloud/data
chmod 0770 /mnt/user/nextcloud/data   # emhttpd resets the share ROOT to 0777 at array start; the data dir must not be the root
chown -R 70:70 /mnt/cache/appdata/nextcloud-db/*/docker
docker compose --env-file .env.docker up -d nextcloud-db nextcloud nextcloud-redis nextcloud-cron
```

Do not "fix" these to `nobody:users` — that is the bug, not the cure. See
[decisions.md](decisions.md) for why this plane is the one exception to the stack's
ownership convention.

---

## Nextcloud says background jobs have not run

The admin overview flags this when `cron.php` hasn't run recently. `nextcloud-cron` has no
healthcheck by design — it's a sleep loop, so "is the process alive" proves nothing — and
the real signal is in Nextcloud's own state:

```bash
docker exec -u www-data nextcloud php occ config:app:get core lastcron   # unix timestamp
docker logs nextcloud-cron --tail 30
```

`/cron.sh` runs busybox crond with a `*/5` crontab, so anything under ~30 minutes old is healthy;
`verify-stack.sh` asserts exactly that. If the timestamp is stale, the usual causes are the
container being stopped, or an image-version mismatch after a partial major upgrade —
`nextcloud` and `nextcloud-cron` must run the same tag.

```bash
docker compose --env-file .env.docker up -d nextcloud-cron
```

---

## I changed `.env` and nothing picked it up

`.env` is read by two layers:

- **`generate-configs.py`** reads `.env` at run time, writes per-service config files, and regenerates `.env.docker` (the merged `.env` + `generated.env` that Compose actually consumes). If you changed anything that's baked into a config (Usenet password, API key, URL base), or anything Compose substitutes in (TZ, `PLEX_LAN_IP`, VPN key), you must re-run it.
- **Docker Compose** reads `.env.docker` at `docker compose up`. After re-running `generate-configs.py`, follow up with `docker compose --env-file .env.docker up -d`.

Rule of thumb: any `.env` change that matters needs both `python3 scripts/generate-configs.py` and `docker compose --env-file .env.docker up -d` to fully propagate.

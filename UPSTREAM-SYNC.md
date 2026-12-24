# Upstream AIO Sync Log

This file records the exact `nextcloud/all-in-one` upstream commit used when
manually syncing this customized stack. The local compose file intentionally
preserves ipvlan networking, external reverse-proxy handling, Arcane labels,
`TURN_DOMAIN` for a public TURN host other than `NC_DOMAIN`,
a 10-minute healthcheck `start_period` on Nextcloud, and the memories
transcoder customization.

## 2026-12-23 - Nextcloud healthcheck start period

Local deviation, to keep at every sync: `nextcloud-aio-nextcloud` has `healthcheck.start_period: 10m` (upstream: `0s`). Slow starts and upgrades then don't count as failures. `start_interval: 5s` still marks it healthy as soon as it is ready.

## 2026-12-22 - `nextcloud/all-in-one@dc015b08c568ca8d4adf145d3b2c11e51c99983a`, images `20261218_164617`

Source files reviewed:

- `manual-install/latest.yml`
- `manual-install/sample.conf` (unchanged since v15.2.0)
- the upstream compare `v15.2.0...v15.3.2` (136 commits) for `Containers/{nextcloud,talk,collabora,clamav,fulltextsearch,imaginary,notify-push}`

This is AIO v15.3.2 (stable, 2026-12-18). It updates Nextcloud from 35.0.3 to 35.0.4 and carries a security fix for the Nextcloud Office (Collabora) container, so it was adopted ahead of the usual wait. `scripts/aio-release` resolved `:latest` to `20261218_164617`, built from `5cb4bbf`; the tag's one later commit changes only a test file. v15.4.0 is a pre-release and was skipped.

Changes adopted:

- Every `aio-*` image is pinned to `20261218_164617`.
- `security_opt: no-new-privileges=true` on every service that has it upstream.

Behaviour changes in the images (nothing to adopt in compose; check after deploy):

- Collabora moves from 26.04.6.2.1 to 26.04.7.1.1.
- Talk builds Janus 1.4.7 from source, with its configuration under `/usr/local/etc/janus`.
- The Nextcloud entrypoint no longer disables `user_oidc` during an update, because that could delete data that appears to belong to no user (nextcloud/server#67161).

Not adopted:

- Every earlier non-adoption still applies.

## 2026-12-08 - `nextcloud/all-in-one@a13b5efbbe73325cc5a0a874910b93e080b28d5f`, images `20261202_125732`

Source files reviewed:

- `manual-install/latest.yml`
- `manual-install/sample.conf`
- the upstream compare `6d3b1ab...a13b5ef` (120 commits) for `Containers/{apache,nextcloud,collabora,postgresql,talk,clamav,imaginary,notify-push,redis}`

This is AIO v15.2.0 (`a13b5ef` is the `v15.2.0` tag, published stable on 2026-11-25; `scripts/aio-release` resolved `:latest` to `20261202_125732`). It stays on Nextcloud 35.0.3.

Changes adopted:

- Every `aio-*` image is pinned to `20261202_125732`. All 11 tags were verified on ghcr.io before the change. `go-vod` stays pinned by digest at 0.7.3.
- Nextcloud gets `COLLABORA_WOPI_URL=http://nextcloud-aio-apache:23973` and `COLLABORA_WOPI_CALLBACK_URL=http://nextcloud-aio-apache:23973` (upstream PR #8970). Collabora's `aliasgroup1` already pointed at `http://nextcloud-aio-apache:23973`.
- Apache gets `THIS_IS_AIO=true` (Apache service only — never on Nextcloud, where it enables the mastercontainer-dependent `nextcloud-aio` app and FPM client restrictions). With Nextcloud now calling Collabora over Apache's internal `:23973` listener, this activates Apache's built-in 403 block on Collabora's six unauthenticated conversion endpoints (`/cool/convert-to*`, `/cool/extract-link-targets*`, `/cool/extract-document-structure*`, `/cool/transform-document-structure*`, `/cool/get-thumbnail*`, `/cool/render-search-result*`) on the public listener.
- Added the generic post-update 403 check and the port `23973` firewall note to `README.md`.
- Talk gets `TALK_MAX_STREAM_BITRATE` and `TALK_MAX_SCREEN_BITRATE` (with matching `.env.example` defaults; `Containers/talk/start.sh` falls back to `1048576` / `2097152` when unset).

Behaviour changes in the images (nothing to adopt in compose; check after deploy):

- Nextcloud entrypoint derives `trusted_proxies 10` from the default-route interface CIDR (upstream PR #8960; matches `nextcloud-internal`).
- PostgreSQL updates from 18.6 to 18.7 and rejects superuser logins over TCP (upstream PR #9006; local socket access and the non-superuser `nextcloud` role are unaffected).
- Talk stops configuring Janus to use the local TURN server (external TURN setups are unaffected).

Not adopted:

- `networks.default.name: nextcloud-aio`: this stack intentionally keeps `nextcloud-internal` (bridge) and `vlan${VLAN_TAG}_nextcloud` (ipvlan).
- Every earlier non-adoption still applies.

## 2026-12-02 - go-vod 0.7.3

The go-vod pin was the image from Memories commit `d1b5609a` (2026-11-03), older than go-vod 0.7.0. Memories 11.1.2 expected 0.7.1 and 11.1.4 expects 0.7.3 (`GOVOD_VER` in `lib/Service/BinExt.php`). Memories checks the version only for its bundled binary; for an external transcoder it only tests reachability, so the mismatch never showed as an error.

- go-vod is pinned to `radialapps/go-vod:0b10c7ac…@sha256:d562497b…`, the image built from Memories commit `0b10c7ac` ("bump to 0.7.3"). It brings the rotation fix ("drop display matrix when transposing manually") and the ffmpeg reconnect fix.
- **Sync step from now on:** compare Memories' `GOVOD_VER` at the installed app version with the pinned go-vod image, and move the pin with it. The image publishes commit tags only, so map the commit to its digest on Docker Hub.

## 2026-12-01 - `nextcloud/all-in-one@6d3b1abfb59103b77f3b0366038001aae9d196fc`, images `20261119_161514`

Source files reviewed:

- `manual-install/latest.yml`
- `manual-install/sample.conf` (unchanged since `97ef10c`)
- the upstream compare `97ef10c...6d3b1ab` (165 commits) for `Containers/{nextcloud,clamav,apache,talk,notify-push,imaginary,collabora}` and `php/containers.json`

This is AIO v15.1.1: `6d3b1ab` is the `v15.1.1` tag, and `scripts/aio-release` resolved `:latest` to `20261119_161514`. It ships Nextcloud 35.0.3, a minor update from 35.0.2. v15.2.0 (2026-11-25) is a pre-release and was skipped.

**Why now:** v15.0.2's entrypoint set `files_antivirus` `av_stream_max_length` to `2147483648` (2 GiB) while ClamAV's `StreamMaxLength` is `2000M` (`2097152000`). Files over 2000 MiB hit ClamAV's limit (`INSTREAM: Size limit reached, (requested: 8192, max: 0)`), and the background scanner retried them on every run. v15.1.1 sets `2097152000` on both sides. The entrypoint rewrites these keys on every start, so a value set by hand with `occ` does not survive a restart.

Changes adopted:

- Every `aio-*` image is pinned to `20261119_161514`. All 11 tags were checked on ghcr.io before the change. go-vod stays pinned by digest.
- notify-push gets `tmpfs: /tmp`, and fulltextsearch gets `init: true`. Both were deferred in the 2026-11-12 sync "until a released image ships them", and v15.1.1 does.

Behaviour changes in the images (nothing to adopt in compose; check after deploy):

- The entrypoint now runs `occ config:system:delete allow_local_remote_servers` on every start instead of setting it to `true`. Nextcloud's HTTP client then refuses private and local addresses. Public names (the OIDC provider, the WOPI URL) still work. Check after deploy:
  - Memories video playback (go-vod on the internal network);
  - the Recognize ExApp through HaRP;
  - Collabora, Talk and the Authentik login.

  The entrypoint deletes the setting on every start, so a hand-set value would not survive a restart either. A breakage needs a different fix.
- Talk: signaling 2.2.0, and the Janus API is bound to `127.0.0.1` inside the container.
- Apache: the Collabora conversion API (`/cool/convert-to` and related paths, which have no authentication) is blocked only when `THIS_IS_AIO=true`. A manual install doesn't set it, and up to v15.1.1 Nextcloud reaches Collabora through the public domain, so **these endpoints stay reachable through the public name**. Planned fix at the v15.2.0 sync: upstream PR #8970 moves manual installs' WOPI and callback URLs to Apache's internal listener on port 23973, after which `THIS_IS_AIO=true` on the Apache service alone enables the block. Then check that an unauthenticated POST to `/cool/convert-to/pdf` on the public name returns 403.
- `UPDATE_NEXTCLOUD_APPS` also accepts a weekday number, and `yes` still means Saturday. The lazy-objects upgrade workaround was removed.

Not adopted:

- The notify-push CA mount, while `NEXTCLOUD_TRUSTED_CACERTS_DIR` is empty, for the reason given in the 2026-11-12 sync.
- Every earlier non-adoption still applies.

## 2026-11-12 (later) - HaRP adopted from `97ef10c`, images `20261109_101109`

Changes adopted:

- The `nextcloud-aio-harp` service from the v15.0.2 `latest.yml`, on
  `nextcloud-internal` with a container name and the Arcane label, and the
  Docker socket mounted from `/var/run/docker.sock` instead of
  `${WATCHTOWER_DOCKER_SOCKET_PATH}`. This supports Recognize 13's
  `recognize_backend` ExApp, on the CPU since 2026-12-22.
- `HP_EXAPP_BIND_MOUNTS_ENFORCE_ALL=true`, from upstream `main` (not in the
  v15.0.2 file). The v15.0.2 HaRP image already supports it.
- Apache's optional `depends_on` HaRP, Nextcloud's `HARP_ENABLED` and
  `HP_SHARED_KEY`, and the `nextcloud_aio_harp` volume.

Not adopted:

- No compose profile, as for the other services.

The deploy daemon is registered by hand; AIO does not register it.

## 2026-11-12 - `nextcloud/all-in-one@97ef10c8049d307a97ad7ed3f2534f00b97f2133`, images `20261109_101109`

Source files reviewed:

- `manual-install/latest.yml`
- `manual-install/sample.conf`

AIO v15.0.2. The images tagged `20261109_101109` were built from `97ef10c`
(the v15.0.2 version bump) and **ship Nextcloud 35.0.2, a major upgrade from
34.0.5**. Both `manual-install` files at `97ef10c` are identical to the
`e525bb3` sync. Every field of every shared service and every
`sample.conf` variable was compared again, not only the change since the last
sync.

Changes adopted:

- Every `ghcr.io/nextcloud-releases/aio-*` image is pinned to
  `20261109_101109`, and go-vod is pinned by digest. With `:latest`, any merge
  (Arcane redeploys on each one) could pull a new release.
  `scripts/aio-release` prints the tag to pin, the upstream commit its images
  were built from, and the Nextcloud version. Renovate is disabled for the AIO
  images.
- The Nextcloud service passes `COLLABORA_ENABLED` and `ONLYOFFICE_ENABLED`
  through from `.env`, as upstream does. Since the first commit they were
  hardcoded to `true` and `false`. The entrypoint enables Collabora only on
  the exact string `yes`, so `true` skipped the `richdocuments` install and
  update, `wopi_url`, the WOPI allowlist, and `richdocuments:activate-config`.
  With `REMOVE_DISABLED_APPS=yes` it also removed `richdocuments` on every
  start. The deployment `.env` must have `COLLABORA_ENABLED="yes"`.

Not adopted:

- Upstream `main` (`6a92d77`) adds a notify-push `/tmp` tmpfs and CA mount,
  fulltextsearch `init: true`, and HaRP's `HP_EXAPP_BIND_MOUNTS_ENFORCE_ALL`.
  None is in a released image yet; adopt them with the release that ships
  them. Leave out the CA mount while `NEXTCLOUD_TRUSTED_CACERTS_DIR` is empty,
  because an empty source makes the volume spec invalid.
- The `NEXTCLOUD_MOUNT` bind mount and the CA mounts on nextcloud and talk.
  Both variables are empty here.
- Every non-adoption from the 2026-09-30 sync still applies.

## 2026-11-03 - `nextcloud/all-in-one@e525bb35e57a106fa628caafacd2187223e858d1`

Source files reviewed:

- `manual-install/latest.yml`
- `manual-install/sample.conf`

Covers AIO v14.4.3, the second part of the brotli security rebuilds. It still
ships Nextcloud 34.0.5. Neither file changed upstream since `70c9331`, at either
the `v14.4.3` tag or `main`.

Changes adopted:

- None. This entry records the sync so that the redeploy pulls the rebuilt
  `:latest` images.

## 2026-10-28 - `nextcloud/all-in-one@70c9331e3a676c1d3bce796cc090b3927afcc445`

Source files reviewed:

- `manual-install/latest.yml`
- `manual-install/sample.conf`

Covers AIO v14.4.1 and v14.4.2. v14.4.2 only rebuilds images for the brotli
advisories and still ships Nextcloud 34.0.5.

Changes adopted:

- PostgreSQL mounts `/var/lib/postgresql` as tmpfs (upstream `2bd2e2b`). The
  image declares that path as a volume, so without the tmpfs each recreate
  leaves an orphaned anonymous volume. The named data volume at
  `/var/lib/postgresql/data` is unaffected.

`sample.conf` is unchanged since `f294364`. Every non-adoption from that sync
still applies.

## 2026-09-30 - `nextcloud/all-in-one@f294364355190ddedcd646c471a0bfe852173d47`

Source files reviewed:

- `manual-install/latest.yml`
- `manual-install/sample.conf`

Changes adopted:

- Apache and Talk tmpfs now mount `/run` instead of `/var/log/supervisord` and `/var/run/supervisord`.
- ClamAV sets `init: true`, mounts `/run`, and drops `/run/clamav` plus the supervisord tmpfs entries.
- Collabora healthcheck probes with `/usr/bin/coolwsd --probe --use-env-vars`.
- Collabora `extra_params` sets `logging.level` and `logging.level_startup` from `COLLABORA_LOG_LEVEL`.
- `.env.example` documents `COLLABORA_LOG_LEVEL=warning`. The deployment `.env` needs the same key before the next recreate.
- `ADDITIONAL_COLLABORA_OPTIONS` is one coolwsd argument. The old bracket-list form was interpreted by the removed start.sh wrapper, and the current image exits 70 if it receives that string.
- Apache gets `HARP_HOST=nextcloud-aio-harp` so the new Caddyfile can load its `/exapps` route. The route has no running backend.

Not adopted:

- The HaRP service, its volume, Apache `depends_on`, Nextcloud `HARP_ENABLED` and `HP_SHARED_KEY`, and `WATCHTOWER_DOCKER_SOCKET_PATH` stay omitted. A `depends_on` for a service this file does not define would make Compose fail, and this stack does not run the App API deploy daemon. Unset `HARP_ENABLED` leaves `app_api` disabled.
- EuroOffice data volume stays omitted with EuroOffice.
- Upstream's new sample defaults `NEXTCLOUD_UPLOAD_LIMIT=1G` and `APACHE_MAX_SIZE=1073741824` stay at this stack's 16G values.
- `INSTALL_LATEST_MAJOR` quote-only sample change is not applied. Local value stays `no`.
- Upstream optional services `nextcloud-aio-eurooffice`, `nextcloud-aio-onlyoffice`, `nextcloud-aio-talk-recording`, and `nextcloud-aio-whiteboard` remain omitted.
- Local-only `nextcloud-aio-memories-transcoder` remains preserved, along with ipvlan, the external reverse proxy, and Arcane `updater=false` labels.

## 2026-07-16 - `nextcloud/all-in-one@a36d46987daa2b28110d9860e8bbee42d3da92a1`

Source files reviewed:

- `manual-install/latest.yml`
- `manual-install/sample.conf`

Changes adopted:

- No runtime Compose or environment-contract changes were required; both
  upstream manual-install files were unchanged from the previous review.
- Separated the online upstream audit from the maintenance window in the
  update procedure.
- Added a generic rollback-point checkpoint and concise post-update health
  checks without prescribing a backup implementation.
- Corrected the architecture diagram and environment comments to show that
  OnlyOffice is intentionally omitted and its toggle is not active.

Not adopted:

- Upstream optional services `nextcloud-aio-eurooffice`,
  `nextcloud-aio-onlyoffice`, `nextcloud-aio-talk-recording`, and
  `nextcloud-aio-whiteboard` remain omitted from `compose.yaml`.
- Local-only `nextcloud-aio-memories-transcoder` remains preserved.

## 2026-07-03 - `nextcloud/all-in-one@92cd622226c54c7333174f7c28315cbbbd16f952`

Source files reviewed:

- `manual-install/latest.yml`
- `manual-install/sample.conf`

Changes adopted:

- Added this upstream sync log so future edits record the exact upstream commit.
- Updated the repository workflow docs to fetch upstream manual files by commit
  SHA before comparing them against the local stack.
- No runtime Compose or environment-variable changes were required for the
  services currently used by this stack.

Not adopted:

- Upstream optional services `nextcloud-aio-eurooffice`,
  `nextcloud-aio-onlyoffice`, `nextcloud-aio-talk-recording`, and
  `nextcloud-aio-whiteboard` remain omitted from `compose.yaml`.
- Local-only `nextcloud-aio-memories-transcoder` remains preserved.

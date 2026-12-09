# Dev Notes

## 2026-12-08 21:50 — Routing: a valhalla profile

- **Why:** directions for the map app, from the same host; nothing leaves it.
- `valhalla-scripted` (pinned 3.9.3). Tailnet listener only, under `/valhalla/`.
- **Extract by symlink:** the image only looks in `/custom_files`, its output volume; a symlink to the read-only extract avoids a second copy.
- **No live updates:** Valhalla has no replication; `use_tiles_ignore_pbf=False` makes a restart after a new `pbf` job rebuild. Ohio built in ~2 min, 1.8 GB, ~235 MB to serve.

## 2026-12-08 15:49 — Geocoding: a nominatim profile

- **Why:** address search for a map app that already uses this stack's tiles; nothing leaves the host.
- `mediagis/nominatim` (pinned), built from the importer's extract mounted read-only, daily Geofabrik updates. Tailnet listener only, under `/nominatim/`.
- **TIGER on by default:** without it residential addresses resolved only to the street (most homes lack house numbers in OSM). Searches also need `NOMINATIM_USE_US_TIGER_DATA`, which the image never sets, so compose sets it.
- Postgres sized for a ~10 GB host instead of the image's 24 GB-cache defaults.

## 2026-12-08 14:18 — Cron wrapper finds the switch script relative to itself

- **Why:** the wrapper exec'd a fixed home-directory path, so on a host with the checkout elsewhere the switch would fail the first time the window opened.
- It now runs the sibling `switch-to-minutely.sh`, which already `cd`s to the repo root.

## 2026-12-08 18:11 — Moving the stack to another host

- **Why:** the stack is moving off the VPS to a home Proxmox host, to free the VPS and sit beside the apps that use it.
- **Approach:** build the new host alongside the old one, then move the tunnel by running the same token on the new host. No Cloudflare change, and downtime only for the swap.
- **Replication reset:** a copied `.env` may already point at planet minutely, but a fresh import starts on the extract's sequence numbers. The new host starts on the daily stream and switches with `switch-to-minutely.sh` once caught up.
- **LXC:** Docker needs `nesting` and `keyctl`. Memory caps are limits, not reservations, so the one-time builds should run while neighbouring guests are idle.
- Host-specific values (IDs, addresses, names) stay out of this repo.

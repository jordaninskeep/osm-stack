# Dev Notes

## 2026-12-08 14:18 — Cron wrapper finds the switch script relative to itself

- **Why:** the wrapper exec'd a fixed home-directory path, so on a host with the checkout elsewhere the switch would fail the first time the window opened.
- It now runs the sibling `switch-to-minutely.sh`, which already `cd`s to the repo root.

## 2026-12-08 18:11 — Moving the stack to another host

- **Why:** the stack is moving off the VPS to a home Proxmox host, to free the VPS and sit beside the apps that use it.
- **Approach:** build the new host alongside the old one, then move the tunnel by running the same token on the new host. No Cloudflare change, and downtime only for the swap.
- **Replication reset:** a copied `.env` may already point at planet minutely, but a fresh import starts on the extract's sequence numbers. The new host starts on the daily stream and switches with `switch-to-minutely.sh` once caught up.
- **LXC:** Docker needs `nesting` and `keyctl`. Memory caps are limits, not reservations, so the one-time builds should run while neighbouring guests are idle.
- Host-specific values (IDs, addresses, names) stay out of this repo.

# Home server rules

This is the projects VM (`docker`, 10.0.0.11) on Max's Proxmox server. Setup doc: "Home Server Setup: Acer TC-780 → Proxmox + Home Assistant" (claude.ai artifact).

## Layout
- Proxmox host `pve` 10.0.0.10. VMs: 100 `haos` (Home Assistant OS, 10.0.0.78), 101 `docker` (this VM).
- Docker stacks live in /opt/stacks, one folder per stack, managed by Dockge (http://10.0.0.11:5001).
- Main disk is a WD SN810 with a permanent SMART warning; treat local data as disposable and keep anything important backed up.

## Apps
- Earmark: /opt/stacks/earmark (repo max-raney/earmark via git@github-earmark), systemd unit `earmark` (uv run earmark serve on 127.0.0.1:8888), tailnet URL https://docker.tail8cff76.ts.net:8443 (tailscale serve). Data and Spotify token in earmark/data, secrets in earmark/.env. Spotify re-login (every ~6 months): stop the unit, then run `earmark login` through an SSH tunnel to 127.0.0.1:8888 from Max's Mac.
- Ledger: /opt/stacks/ledger (repo max-raney/ledger via git@github-ledger), docker compose (ledger + scheduler, 127.0.0.1:8000), tailnet URL https://docker.tail8cff76.ts.net (tailscale serve 443). Data in ledger/data (owned by uid 1000, the container user), secrets in ledger/.env. MCP server ledger-mcp is registered for Claude Code. Holds Ruby and Max finances: follow the finance tracker rule. A separate `demo` compose service (made-up data, reset on start, nothing from ledger/data) runs on 127.0.0.1:8001, tailnet URL https://docker.tail8cff76.ts.net:10000. Rollback image from before the Dec 2026 update: `ledger:pre-improvements`.

## Rules
- Before risky changes (upgrades, compose rewrites, migrations), snapshot this VM through the Proxmox API using ~/.config/pve.env, named pre-<task>.
- Home Assistant only through the home-assistant MCP server. Ask before deleting automations, devices or integrations.
- Finance tracker: it holds Ruby's data too. Never edit its live database directly, dump a backup before any upgrade or schema change, develop against a copy, and never export its data anywhere.
- Never port-forward, use Tailscale Funnel, or otherwise expose a service publicly.
- /opt/stacks is a private GitHub repo, and so is every project in it. Never commit .env files or data volumes; secrets live in Max's password manager. Commit before and after each change.
- Never SSH to the Proxmox host. Ask Max.

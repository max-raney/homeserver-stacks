# Home server rules

This is the projects VM (`docker`, 10.0.0.11) on Max's Proxmox server. Setup doc: "Home Server Setup: Acer TC-780 → Proxmox + Home Assistant" (claude.ai artifact).

## Layout
- Proxmox host `pve` 10.0.0.10. VMs: 100 `haos` (Home Assistant OS, 10.0.0.78), 101 `docker` (this VM).
- Docker stacks live in /opt/stacks, one folder per stack, managed by Dockge (http://10.0.0.11:5001).
- Main disk is a WD SN810 with a permanent SMART warning; treat local data as disposable and keep anything important backed up.

## Rules
- Before risky changes (upgrades, compose rewrites, migrations), snapshot this VM through the Proxmox API using ~/.config/pve.env, named pre-<task>.
- Home Assistant only through the home-assistant MCP server. Ask before deleting automations, devices or integrations.
- Finance tracker: it holds Ruby's data too. Never edit its live database directly, dump a backup before any upgrade or schema change, develop against a copy, and never export its data anywhere.
- Never port-forward, use Tailscale Funnel, or otherwise expose a service publicly.
- /opt/stacks is a private GitHub repo, and so is every project in it. Never commit .env files or data volumes; secrets live in Max's password manager. Commit before and after each change.
- Never SSH to the Proxmox host. Ask Max.

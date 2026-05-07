# CLAUDE.md

Startino fork of CloudCLI UI. On Pluto, one `claudecodeui@<user>` systemd
unit runs per UI instance — currently `jorge` and `jonas`.

All instances share a single checkout at `/shared/repos/claudecodeui`
(WorkingDirectory in the systemd unit), with `node_modules/` shared in
that same tree. Each unit launches `npm run dev` (NODE_ENV=development),
which concurrently runs:

- `vite` for the client: full HMR — edits under `src/` reach the browser
  without a restart, and reach every instance immediately because they
  read from the same checkout.
- `tsx server/index.js` for the Node server: no `--watch`, so server-side
  changes need a restart per instance to take effect.

Per-user state is still per-user even though the code is shared:

- `HOME=/home/<user>` — Claude sessions live under `$HOME/.claude/`
- `DATABASE_PATH=/home/<user>/.cloudcli/auth.db`
- `WORKSPACES_ROOT=/home/<user>`
- Ports: jorge=3002/5002, jonas=3003/5003 (`SERVER_PORT` / `VITE_PORT`)
- Per-user env overrides at `/shared/servers/hosts/pluto/claudecodeui/<user>.env`
  (bind-mounted into each unit as `~/servers/...`)

The tailnet reverse proxy exposes each instance at `/<user>/` on
`pluto.tail9a8d83.ts.net`.

Restart an instance to pick up server-side changes:

    sudo systemctl restart claudecodeui@<user>

Because the checkout is shared, a `git pull` (or merge to `main` followed
by `git pull` here) makes the new code visible to every instance at once
— no per-instance pull step. Server changes still need each instance's
unit restarted.

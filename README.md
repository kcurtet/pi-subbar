# pi-subbar

Sub-meter style progress bar footer for the Z.ai / GLM coding-plan quota in
[pi](https://github.com/badlogic/pi-mono).

```
5h ━━━━━── 85% ↻2h 7d ━─ 12% ↻3d
```

- Both windows side by side (5h rolling + weekly, 8 cells each), reset countdown.
- Color thresholds (sub-meter): ≥75% warning, ≥90% error.
- `/sub` prints the quota table (plan, 5h, 7d, MCP month + reset clock).
  `/sub refresh` forces a fetch.
- Agent tool `quota`: lets the agent check remaining quota by itself — windows
  with % used and time-to-reset, MCP monthly (informational), data age (or
  `stale <age>: <error>` when the fetch is failing) and a derived verdict
  (OK / CAUTION ≥75% “pace down” / CRITICAL ≥90% “don't start new work;
  reset in X”). Worst token window (5h/7d) drives the verdict; weekly may be
  absent. Serves the 30s cache by default; `refresh: true` bypasses the TTL
  reusing any in-flight fetch. Non-zai providers get an explanatory answer.
- Providers: `zai-coding-cn` (open.bigmodel.cn), `zai`, `zai-anthropic` (api.z.ai).
  Key comes from pi's `auth.json` (no config needed).
- Fetch on session start + every 60s, debounced refresh after each turn;
  countdown re-rendered from cache every 15s.

Design copied from better-claude's `sub-meter` plugin (MIT, midudev), adapted
to pi's status-line API. Replaces the pi-sub footer for zai providers.

## Install

```
pi install git:github.com/kcurtet/pi-subbar
```

Dev checkout: install the local clone instead (`pi install ../../dev/pi-subbar`) and run `pi update --extensions` after pushing changes for git installs.

## Test

```
npm test
```

# token-watch

A foot window showing AI coding token usage, refreshed every 15 seconds. It shows:

- today's usage across every tool [ccusage](https://ccusage.com/guide/) detects, such as Claude Code, Antigravity and Cline
- Antigravity usage for the last 7 days

## Requirements

Linux with Bash, Node.js (for `npx`) and [foot](https://codeberg.org/dnkl/foot). Without foot, use `--here`.

## Usage

```bash
./token-watch          # open a foot window
./token-watch --here   # run in the current terminal
./token-watch --once   # print one report and exit
```

To run it from anywhere, link it into a folder on your PATH:

```bash
ln -s "$PWD/token-watch" ~/.local/bin/token-watch
```

## Settings

| Variable | Default | Meaning |
|---|---|---|
| `TOKEN_WATCH_INTERVAL` | `15` | Seconds between refreshes |
| `TOKEN_WATCH_DAYS` | `7` | Days of Antigravity history |
| `CCUSAGE_TELEMETRY_DISABLED` | `1` | ccusage's daily usage ping is off by default here |

## Notes

- Costs are estimates at API prices, not what a subscription bills you.
- Numbers change when a tool writes to its log, so they can lag during a long reply.
- This shows tokens used, not remaining plan quota.

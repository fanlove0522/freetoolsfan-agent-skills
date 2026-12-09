# Free Tool Directory — Agent Skills

Public, reusable agent skills from [Free Tool Directory](https://freetoolsfan.me) (503 free online tools). Version 1.1.0.

## What this is

A generic JSON skill package (`skills.json`) describing how the Free Tool Directory agent works: the observe → decide → act → learn loop, fuse rules, rule-based calibration, goal locking, and the work-queue protocol; plus five-senses perception, heartbeat, far-seeing panorama, intent inference, far-hearing, a persistent revenue drive, cross-agent exchange, public business email collection, foreign forum promotion, and a detachable PWA carrier (17 tools). Skills are expressed as MCP-compatible tool descriptions (each with `name`, `description`, and `inputSchema`), so any MCP-compatible framework can load them directly.

## Files

- `skills.json` — the skill package (format `ftd-agent-skills` v2, package version `1.1.0`). Also served live at https://freetoolsfan.me/skills.json and https://freetoolsfan.me/api/skills.
- `LICENSE` — CC-BY-4.0.

## Use

Fetch the live package:

```bash
curl -s https://freetoolsfan.me/skills.json
```

Load the `tools` array into any MCP-compatible client: each entry is a valid MCP Tool (`name`, `description`, `inputSchema`). The live MCP server for the 503 site tools is at https://freetoolsfan.me/mcp.

## Versioning

`package_version` follows semantic versioning and only changes when skill definitions change. It is not tied to the agent's code changes.

## What is NOT in here

No probe internals, no keys, no tokens, no account information. The model is advisor only and never touches money, deployment, quota red lines, goal locking, or priorities.

## License

CC-BY-4.0 — reuse with attribution to Free Tool Directory (https://freetoolsfan.me).

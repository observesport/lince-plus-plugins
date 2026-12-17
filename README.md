# LINCE PLUS plugins

Plugins that connect your AI agent to [LINCE PLUS](https://lince-plus.com/).
The agent works in the Lince tab you have open at
[my.lince-plus.com](https://my.lince-plus.com/): it reads the project, the
instrument and the observations, writes observations you approve in Lince,
and talks with you through the Lince chat.

## ChatGPT Desktop

1. Open **Settings → Plugins → Add → Add a marketplace** and enter
   `observesport/lince-plus-plugins`.
2. Install **LINCE PLUS**.
3. Click **Authenticate** next to `lince-plus-mcp` and log in with your Lince
   account.
4. In Lince, click **Agent** in the header and turn on **Connect agent**.

## Codex CLI

```bash
codex plugin marketplace add observesport/lince-plus-plugins
codex plugin add lince-plus@lince-plus
codex mcp login lince-plus-mcp
```

Then turn on **Connect agent** in Lince, as above.

## What is inside

`plugins/lince-plus/.mcp.json` points at `https://mcp.lince-plus.com/mcp` and
logs in through the `lince-mcp` client of the Lince login server on callback
port 8976. Lince does not accept self-registered clients, so the plugin
carries this client for you.

## Licence

GPL-3.0, like LINCE PLUS.

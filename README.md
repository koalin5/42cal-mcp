# 42cal Running Race Calendar

Find running races worldwide, compare courses and plan race day in English or Spanish. [42cal](https://www.42cal.com) hosts the read-only MCP server. This repository contains the public directory manifest and connection instructions.

## Claude

[Add 42cal in Claude](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=42cal&connectorUrl=https%3A%2F%2Fwww.42cal.com%2Fapi%2Fmcp). Check the server address, add the custom connector and connect. Availability depends on your workspace settings.

## Claude Code

Choose one method. Install from the 42cal marketplace in Claude Code:

```text
/plugin install 42cal --marketplace koalin5/42cal-mcp
```

Or add directly from your project shell:

```sh
claude mcp add --scope local --transport http 42cal https://www.42cal.com/api/mcp
claude mcp get 42cal
```

## ChatGPT

If your workspace allows [custom MCP connections](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt), add the URL below as a remote MCP server named 42cal with no authentication. Public listing status is independent of custom connections.

## Other clients

Add a remote **Streamable HTTP** server in your MCP client with the URL below. No 42cal account or API key is required.

```text
https://www.42cal.com/api/mcp
```

For clients using an MCP JSON configuration with a URL field, add this entry to your existing servers.

```json
{
  "mcpServers": {
    "42cal": {
      "url": "https://www.42cal.com/api/mcp"
    }
  }
}
```

## Try it

- Find spring marathons in Europe. Compare the dates and elevation gain for three options and link to the race guides.
- Busca medios maratones en México y compara las fechas y los costos de inscripción disponibles.
- What splits do I need for a four-hour marathon? Show miles and kilometers.

## Tools

| Name | What it does |
| --- | --- |
| `search_races` | Search by race, distance, location and date |
| `get_race` | Look up a race, its entry details and course information |
| `find_my_race` | Shortlist races using travel preferences and a budget |
| `calculate_pace` | Calculate pace and splits |
| `predict_race_time` | Estimate a finish time from a recent performance |
| `check_boston_qualifier` | Compare a time with Boston qualifying standards |
| `training_paces` | Estimate training paces |
| `plan_race_fuel` | Estimate race fueling needs |

42cal does not register runners or take payments through these tools. Confirm current entry availability and course details with organizers. Use public race names and running parameters only. Do not include credentials or private records.

[Race data methodology](https://www.42cal.com/race-data-methodology) · [Worldwide calendar](https://www.42cal.com/marathon-calendar) · [Privacy](https://www.42cal.com/privacy-directory) · [Terms](https://www.42cal.com/terms-directory) · [Support](https://www.42cal.com/support-directory)

## Publishing

After validating the updated manifest, a maintainer can run the Publish workflow on main. It checks live tool discovery and uses GitHub Actions OIDC for the official MCP Registry. Increment the manifest version for each new release.

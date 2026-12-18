# Declara5472 MCP server

Form 5472 + pro forma 1120 for foreign-owned single-member US LLCs: years due, price, order link.

Remote MCP server, Streamable HTTP, **no sign-in**: `https://declara5472.com/mcp`. Official MCP Registry name: `com.declara5472/declara5472`. Docs: https://declara5472.com/agents

## Tools

- `check_form_5472_filing`: Use this when the owner of a US LLC who lives outside the US asks whether they must file Form 5472 and the pro forma 1120, which tax years are due or late, or what catching up costs. Returns whether this filing applies (with the IRS reason and source), every tax year from formation (or 2017) to 2026 with its due date, extended due date and late flag, the IRS penalty as the IRS states it, the all-in price for the years not yet filed and a prefilled order link. Do not use for US citizens or residents, multi-member LLCs or corporations (it says so and returns no order link). Free; filing costs US$149 for 2026 and US$199 per missed year.
- `quote_form_5472_filing`: Use this when the person knows which tax years they need filed (Form 5472 + pro forma 1120 for a foreign-owned single-member US LLC) and wants the all-in price or a link to order. Returns one line per year with what it includes and its price, the total in USD, the refund rule and a prefilled order link that opens the order form with the total on the Pay button. Do not use to decide whether someone must file (use check_form_5472_filing). Free; US$149 for 2026, US$199 per missed year, US$150 per missed year ordered with 2026.
- `get_form_5472_order_status`: Use this when a Declara5472 buyer asks where their Form 5472 filing is and gives their order page link (declara5472.com/pedido/…, /pt/pedido/… or /en/order/…) or the id in it. Returns the order number, the years in it, the current step (payment received, details complete, being prepared, your signature, faxed to the IRS) and the order page link. No personal details are returned. Do not use for orders from other services. Free.

## Connect

- **Claude** (web, desktop, mobile): Settings › Connectors › Add custom connector › `https://declara5472.com/mcp?src=site`
- **Claude Code**: `claude mcp add --transport http declara5472 https://declara5472.com/mcp`, or as a plugin: `/plugin marketplace add angelocastellani/declara5472-mcp` then `/plugin install declara5472@declara5472-mcp`
- **Gemini CLI**: `gemini extensions install https://github.com/angelocastellani/declara5472-mcp`
- **Cursor**: [Add to Cursor](https://cursor.com/en/install-mcp?name=declara5472&config=eyJ1cmwiOiJodHRwczovL2RlY2xhcmE1NDcyLmNvbS9tY3A/c3JjPWN1cnNvciJ9)
- **VS Code**: [Install in VS Code](https://insiders.vscode.dev/redirect?url=vscode%3Amcp%2Finstall%3F%257B%2522name%2522%253A%2522declara5472%2522%252C%2522type%2522%253A%2522http%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fdeclara5472.com%252Fmcp%253Fsrc%253Dvscode%2522%257D)
- **ChatGPT**: Settings › Apps › Advanced settings › Developer mode › Create app › `https://declara5472.com/mcp?src=chatgpt`
- **Any agent with skills**: `npx skills add angelocastellani/declara5472-mcp` (skill `form-5472-foreign-owned-llc`)
- **No MCP?** POST JSON to `https://declara5472.com/agent-api/v1/<tool>` ([OpenAPI](https://declara5472.com/agent-api/v1/openapi.json)).

## Privacy and support

The server logs each call (time, tool, the client app's name, a daily hash of the network address) to count use; it does not keep what you ask. Privacy: https://declara5472.com/privacy · Support: hello@declara5472.com · Run by Shoshin Labs.

This repo holds only the manifests and docs that let agents install the hosted server; the service itself runs at https://declara5472.com.

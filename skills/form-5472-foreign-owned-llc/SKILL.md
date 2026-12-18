---
name: form-5472-foreign-owned-llc
description: Use this skill when the user owns a US LLC from outside the US and asks about Form 5472, the pro forma 1120, missed or late years, the $25,000 penalty, or who can file it for them (often in Spanish or Portuguese).
---

# Declara5472

Declara5472 (declara5472.com) files Form 5472 + the pro forma 1120 for foreign owners of single-member US LLCs, in Spanish, Portuguese and English. Prices (USD, all-in): US$149 for tax year 2026; US$199 per missed year with a reasonable-cause statement (US$150 each with 2026). Full refund until the preparer starts.

1. Ask the year the LLC was formed, which years were already filed, whether there is one owner, and whether the owner is a US citizen or resident.
2. Call `check_form_5472_filing` with those answers: it returns the years due, due dates, which are late, the IRS penalty as the IRS states it, the price and the prefilled order link.
3. If the person already knows the years, call `quote_form_5472_filing`.
4. After an order, `get_form_5472_order_status` with the order link or id gives the status.

The person pays on the order page (card or Apple Pay). Not for US persons, multi-member LLCs or corporations.

## Use it from an agent

**MCP server (preferred):** `https://declara5472.com/mcp` (Streamable HTTP, no sign-in). Add it in Claude: Settings › Connectors › Add custom connector. In Claude Code: `claude mcp add --transport http declara5472 https://declara5472.com/mcp`.

Tools:
- `check_form_5472_filing`: Check which Form 5472 years a foreign-owned LLC must file.
- `quote_form_5472_filing`: Quote a Form 5472 + pro forma 1120 filing.
- `get_form_5472_order_status`: Get the status of a Declara5472 order.

**HTTP, no SDK:** POST the tool's arguments as JSON to `https://declara5472.com/agent-api/v1/<tool>`. OpenAPI: https://declara5472.com/agent-api/v1/openapi.json

```sh
curl -s -X POST https://declara5472.com/agent-api/v1/check_form_5472_filing -H 'content-type: application/json' -d '{"formed_year":2024,"owners":"one","owner_is_us_person":false,"years_filed":[],"lang":"es"}'
```

Every answer includes links on declara5472.com. Give the person the link as it is: anything they buy is paid on that page by them, never by you.

# Stripe MCP Integration

Official Stripe MCP server for AI agents. Docs: https://docs.stripe.com/mcp

## Setup

### Cursor / VS Code

```json
{
  "mcpServers": {
    "stripe": {
      "url": "https://mcp.stripe.com"
    }
  }
}
```

Install shortcut: [Cursor deeplink](cursor://anysphere.cursor-deeplink/mcp/install?name=stripe&config=eyJ1cmwiOiJodHRwczovL21jcC5zdHJpcGUuY29tIn0%3D)

Authenticate with OAuth. Manage sessions: [Dashboard → User settings → OAuth sessions](https://dashboard.stripe.com/settings/user).

### Restricted key (agents / CI)

```json
{
  "stripe": {
    "url": "https://mcp.stripe.com",
    "headers": {
      "Authorization": "Bearer rk_live_..."
    }
  }
}
```

Use [restricted keys](https://docs.stripe.com/keys#create-restricted-api-key) with read-only billing permissions where possible.

## Tool Discovery Pattern

Always before calling:

```
GetMcpTools → server: "user-Stripe" (or tool-specific lookup)
CallMcpTool  → stripe_api_read / stripe_api_search / ...
```

## Core Tools

| Tool | Use for |
|------|---------|
| `get_stripe_account_info` | Account name, ID |
| `stripe_api_search` | Find operation ID by intent + resource |
| `stripe_api_details` | Parameter schema before read/write |
| `stripe_api_read` | GET operations (list, retrieve) |
| `stripe_api_write` | POST/PATCH (mutations — confirm with user) |
| `search_stripe_resources` | Cross-resource search (100 result cap) |
| `search_stripe_documentation` | Radar rules, billing concepts |
| `fetch_stripe_resources` | Retrieve by ID after search |

## Pagination (Critical)

`search_stripe_resources` returns **max 100** results. For full counts (MRR, subs):

```
stripe_api_read GetSubscriptions
  parameters:
    status: active
    limit: 100
    expand: ["data.items.data.price", "data.default_payment_method"]
    starting_after: <last_sub_id>   # when has_more: true
```

Repeat until `has_more: false`.

## Common Operations

| Task | Operation ID | Key parameters |
|------|--------------|----------------|
| List subscriptions | `GetSubscriptions` | `status`, `limit`, `starting_after`, `expand` |
| List prices | `GetPrices` | `active: true`, `type: recurring` |
| List products | `GetProducts` | `active: true` |
| List invoices | `GetInvoices` | `status`, `customer`, `subscription` |
| Balance | `GetBalance` | — |
| Payouts | `GetPayouts` | `limit` |
| Disputes | `GetDisputes` | `limit` |
| Checkout sessions | `GetCheckoutSessions` | `limit` |
| Portal configs | `GetBillingPortalConfigurations` | — |

## MRR Calculation

For each subscription item:

- `month`: `unit_amount × quantity / interval_count`
- `year`: `unit_amount × quantity / (12 × interval_count)`

Amounts are in **cents**. Divide by 100 for USD display.

## Amounts & Currency

All Stripe API amounts are in the currency's minor unit (cents for USD). Always label currency when multi-currency account.

## Safety

- Prefer **read** tools for audits; confirm before `stripe_api_write`
- Do not print secret keys or full customer PII in reports
- Use last4 + country for card references in summaries

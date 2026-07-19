# Tool Registry

Stripe Expert Skills use the **Stripe MCP server** as the primary data source.

## Connection

| Method | Setup |
|--------|-------|
| **OAuth (recommended)** | `https://mcp.stripe.com` in MCP config |
| **Restricted key** | Bearer token in MCP headers |

See [stripe-mcp.md](integrations/stripe-mcp.md).

## Capability Matrix

| Capability | MCP path | Integration guide |
|-----------|----------|-------------------|
| Account info | `get_stripe_account_info` | [stripe-mcp.md](integrations/stripe-mcp.md) |
| List subscriptions | `stripe_api_read` → `GetSubscriptions` | [stripe-mcp.md](integrations/stripe-mcp.md) |
| List prices / products | `GetPrices`, `GetProducts` | [stripe-mcp.md](integrations/stripe-mcp.md) |
| List invoices | `GetInvoices` | [stripe-mcp.md](integrations/stripe-mcp.md) |
| Balance & payouts | `GetBalance`, `GetPayouts` | [stripe-mcp.md](integrations/stripe-mcp.md) |
| Disputes & refunds | `GetDisputes`, charges/refunds | [stripe-mcp.md](integrations/stripe-mcp.md) |
| Checkout sessions | `GetCheckoutSessions` | [stripe-mcp.md](integrations/stripe-mcp.md) |
| Search resources | `search_stripe_resources` | [stripe-mcp.md](integrations/stripe-mcp.md) |
| Stripe docs | `search_stripe_documentation` | [stripe-mcp.md](integrations/stripe-mcp.md) |

## Skill → Tool Mapping

| Skill | Primary MCP usage |
|-------|-------------------|
| `stripe-router` | — (dispatches skills) |
| `stripe-billing-context` | `get_stripe_account_info`, `GetProducts`, `GetPrices` |
| `mrr-arr-snapshot` | `GetSubscriptions` (active, paginated, expand prices) |
| `active-subscriptions-audit` | `GetSubscriptions` (per status) |
| `churn-analysis` | `GetSubscriptions` (canceled), `search_stripe_resources` |
| `past-due-dunning` | `GetSubscriptions` (past_due, unpaid, expand PM + invoice) |
| `payment-failure-audit` | `GetCharges`, `GetPaymentIntents`, `GetInvoices` |
| `card-funding-risk` | `GetSubscriptions` + expand `default_payment_method` |
| `radar-fraud-rules` | `search_stripe_documentation` |
| `pricing-products-audit` | `GetProducts`, `GetPrices`, `GetSubscriptions` |
| `checkout-conversion` | `GetCheckoutSessions` |
| `invoice-revenue-audit` | `GetInvoices` |
| `customer-portal-setup` | `GetBillingPortalConfigurations` |
| `webhook-reliability` | Codebase + Dashboard (MCP for subscription state verify) |
| `email-dunning-setup` | Codebase + Dashboard settings |
| `coupon-promotion-audit` | `GetCoupons`, `GetPromotionCodes` |
| `dispute-refund-audit` | `GetDisputes`, refunds/charges |
| `payout-balance-report` | `GetBalance`, `GetPayouts`, `GetBalanceTransactions` |
| `subscription-plan-changes` | `GetSubscriptions`, codebase checkout route |
| `stripe-health-dashboard` | All of the above (orchestration) |
| `revenue-forecasting` | `GetSubscriptions` (created filter for new-sub velocity) |
| `cohort-retention` | `GetSubscriptions` (created + canceled_at, all statuses) |
| `pricing-experiments` | `GetPrices`, `GetSubscriptions` (per price) |
| `upsell-expansion` | `GetSubscriptions` (items expanded) |
| `customer-360` | `search_stripe_resources`, `fetch_stripe_resources`, `GetInvoices` |
| `customer-segmentation` | `GetSubscriptions` + expand price/payment method |
| `revenue-recognition` | `GetSubscriptions`, `GetInvoices` |
| `tax-compliance` | `GetTaxSettings`, `GetInvoices`, `search_stripe_documentation` |
| `financial-reconciliation` | `GetPayouts`, `GetBalanceTransactions` |
| `stripe-integration-review` | Codebase grep (MCP to confirm live behavior) |
| `webhook-implementation` | Codebase (Stripe CLI to test) |
| `checkout-implementation` | Codebase, `stripe_implementation_planner` |
| `stripe-security-audit` | Codebase grep + Dashboard settings |
| `stripe-connect` | `GetAccounts` / v2 accounts, `search_stripe_documentation` |
| `usage-based-billing` | `GetPrices` (metered), Dashboard meters |

## Codebase Cross-Reference (Appeeky / SaaS apps)

Skills that benefit from reading the project repo:

| Skill | Look for |
|-------|----------|
| `webhook-reliability` | `stripe-webhook`, `process-appeeky-subscription` |
| `email-dunning-setup` | `payment-failed`, `invoice.payment_failed` |
| `checkout-conversion` | `app/api/checkout/route.ts` |
| `customer-portal-setup` | `billingPortal.sessions.create` |
| `subscription-plan-changes` | `subscriptions.update`, proration |

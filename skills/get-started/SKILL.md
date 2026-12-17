---
name: get-started
description: Guide first-time setup after connecting AiHello, help the user choose an authorized organization and marketplace profile, and run an initial read-only overview.
---

# Getting Started with AiHello

Use this workflow when a user first installs AiHello or starts a conversation without an active marketplace profile selected.

## 1. Resolve the account and marketplace profile

1. If the user has not yet named a specific organization and marketplace profile in this chat, call `show_account_picker` first with no arguments.
2. Ask the user to select the organization, seller account, advertising profile, and marketplace they want to work with, while keeping track of their original question.
3. If the user already specified an account and marketplace (for example, "my US Amazon account"), call `resolve_account_context` (or `list_connected_accounts` if disambiguation is needed) to resolve the exact identifiers.
4. Never guess when multiple organizations, regions, or profiles exist. Once resolved, reuse the selected context (`organizationId`, `sellerAccountId`, `amazonProfileId`, and `marketplace`) as exact strings across subsequent tool calls in the same conversation unless the user asks to switch accounts.

## 2. Run a safe read-only first check

Once the profile is selected:

- If the user asked a specific question, answer it directly using the matching read-only tool with an explicit inclusive UTC date range (such as the last 30 completed days).
- If the user asked how to get started or wants a general health check, offer or run `get_account_overview` and `get_sales_summary` for the last 30 completed days, then highlight:
  - Total retail sales, units, and estimated net profit
  - Advertising spend, attributed ad sales, and ACoS / TACoS
  - Suggested next checks (wasted search terms via `get_search_term_waste`, restock alerts via `get_inventory_restock`, or account health via `get_amazon_account_health`)

## 3. Present context clearly

Always state the selected account name, marketplace, currency, and exact date range in your summary. Keep ad-attributed sales separate from total retail revenue, and keep all initial onboarding steps strictly read-only.

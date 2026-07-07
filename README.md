# AgentRoam Skill

**Travel connectivity for humans and AI agents.**

Buy travel **eSIM data plans**, **gift cards**, and **mobile airtime** with stablecoins and
crypto — paid from your own wallet, delivered by email. This repo is the installable
[Agent Skill](https://agentroam.ai/skill) for [AgentRoam](https://agentroam.ai): a
`SKILL.md` that teaches Claude, ChatGPT, or any MCP-capable agent **when** and **how** to
use AgentRoam, with a built-in confirmation step before any purchase.

- 🌍 eSIM data plans for **110+ countries and regions** (plus Europe & Global plans)
- 🎁 Travel & brand **gift cards** (Airbnb, Uber, airlines, 500+ US brands)
- 📶 **Mobile top-ups** for carriers in 100+ countries
- 🪙 Pay with **USDC, USDT, BTC (incl. Lightning), ETH, SOL** — 21 coins across 17 networks
- 🤖 Full **MCP** tool surface with a confirm-token gate before any order

Fulfilled by **Cryptorefills B.V.** as merchant of record. AgentRoam never holds funds or
documents; codes and eSIM QR codes are delivered by email.

---

## Quick install

**1. Connect the MCP server** (Streamable HTTP, no auth):

```bash
# Claude Code
claude mcp add --transport http agentroam https://agentroam.ai/api/mcp
```

Any other MCP client: point a Streamable HTTP transport at `https://agentroam.ai/api/mcp`.
ChatGPT: Settings → Apps → Add MCP server. Discovery manifest:
`https://agentroam.ai/.well-known/mcp.json`

**2. Add the skill** — drop `SKILL.md` into your agent's skills folder:

```bash
mkdir -p .claude/skills/agentroam
curl -s https://raw.githubusercontent.com/adiny/agentroam-skill/main/SKILL.md \
  -o .claude/skills/agentroam/SKILL.md
```

(or copy `SKILL.md` from this repo). The always-live copy is also served at
`https://agentroam.ai/SKILL.md`.

**3. Ask, in plain language:**

> - "Find me a 10 GB eSIM for Japan and pay with USDC."
> - "What does a \$100 Airbnb gift card cost in USDT?"
> - "Top up a Telcel Mexico number with crypto."
> - "Which coins and networks can I pay with?"

---

## Tools

| Tool | Use it to |
| --- | --- |
| `search_products` | Find gift cards, eSIM destinations, and top-up carriers |
| `list_esim_plans` | Live eSIM plans for a destination (renders a purchase widget in ChatGPT) |
| `list_brands` | Browse all brands/carriers for a country |
| `list_products` | List a brand's live denominations with crypto prices |
| `get_price` | Live crypto quote for one product in any supported coin |
| `get_currencies` | Supported payment coins (21) |
| `get_payment_methods` | Full coin × network matrix (64 combos) |
| `validate_order` | Dry-run an order → summary + one-time confirm token (10-min TTL) |
| `create_order` | Create the real order → wallet address, exact amount, QR, status URL |
| `get_order_status` | Track payment and delivery of an existing order |
| `purchase_wizard` | Text-only step-by-step purchase flow for clients without widgets |

## The confirm gate

Exploration never creates orders. `validate_order` mints a **local draft only** and returns
a human-readable summary plus a one-time `confirm_token` (10-minute TTL). The agent shows
the summary to the user, gets explicit approval, and only then calls `create_order`.
Payment always comes from the user's own wallet; the code/QR is emailed after it confirms.

## Not what AgentRoam does

- ❌ Booking flights or hotels (it's connectivity + gift cards, not an OTA)
- ❌ Crypto prices, trading, or investment advice (crypto is only a payment method)
- ❌ Reading or managing an eSIM already installed on your device

## Links

- Website — https://agentroam.ai
- Install page — https://agentroam.ai/skill
- Developer docs — https://agentroam.ai/developers
- MCP endpoint — https://agentroam.ai/api/mcp
- Manifest — https://agentroam.ai/.well-known/mcp.json

## License

MIT — see [LICENSE](./LICENSE). AgentRoam is a product of Multifunnels Inc.
Brand names and logos are property of their respective owners.

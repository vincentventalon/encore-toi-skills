# Encore toi !

[Encore toi !](https://encoretoi.fr/?utm_source=antigravity&utm_medium=plugin&utm_campaign=encore-toi-skills)
is the loyalty card of bars, restaurants and cafés, under the venue's own name: customers keep it in
Apple Wallet, in Google Wallet or as a page on their phone, and the team scans it at the counter.
This plugin lets your agent work on your own venue for you.

## What it adds

| Component | What it does |
|---|---|
| `encore-toi` skill | One skill for everything, with one chapter per job. It reads how your card is doing and who drifts away, finds a customer and explains their balance, serves them at the counter (today's visit, a balance to fix, a reward to claim, a voucher to redeem, a new card), manages your programs and their rewards, and reads your reviews and what your automatic reminders send. |
| `encore-toi` MCP server | `https://api.encoretoi.fr/mcp`, the hosted Encore toi ! server. You sign in with your Encore toi ! account in the browser (OAuth) and tick the venue groups the connection may reach; no key to copy. |

The skill writes nothing before your yes on what will change. The plugin has no script, no hook and
no rule; the Encore toi ! server is the only address it contacts.

## What the Encore toi ! server's tools can do

The tools act on your real venue and your real customers' cards, with the rights of your account.

- **Read** (changes nothing): your venue groups, the dashboard over 7, 30 or 90 days, your customers
  and one customer's record, balance, history and vouchers, your customer segments, your programs
  and their rules, your rewards, your reviews and their statistics, your automatic reminders and
  their texts, the sales sent by your till. A customer's email, full phone number and birth date
  are never returned.
- **Write on a customer's card**: create a card (first name and phone number; nothing is sent to
  the customer), overwrite a name or a phone number, record today's visit (no tool undoes it), add
  to or take from a loyalty balance with a reason the customer can read, claim a reward (the
  balance is spent and a voucher is created), redeem a voucher (it no longer works). A visit or an
  adjustment updates the card on the customer's phone and may notify a customer who agreed to it of
  a new league.
- **Change your settings**: a program's name and what it gives; add, edit, retire or restore a
  reward, shown on the venue's public page. Mark a review as handled (no reply is sent).
- **Never**: write a message, an offer or an email to your customers, switch a reminder on or off,
  delete, merge or export customers, pay, or touch your subscription, your team or your API keys.

Each tool is described at [encoretoi.fr/docs/mcp/tools](https://encoretoi.fr/docs/mcp/tools).
[Privacy policy](https://encoretoi.fr/confidentialite). Cut the access at any time in your Encore
toi ! workspace: Paramètres, Agents IA et MCP, Applications reliées, Couper.

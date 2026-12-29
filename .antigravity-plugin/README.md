# Encore toi !

[Encore toi !](https://encoretoi.fr/?utm_source=antigravity&utm_medium=plugin&utm_campaign=encore-toi-skills)
is the loyalty card of bars, restaurants and cafés, under the venue's own name: customers keep it in
Apple Wallet, in Google Wallet or as a page on their phone, and the team scans it at the counter.
This plugin lets your agent work on your own venue for you.

## What it adds

| Component | What it does |
|---|---|
| `encore-toi` skill | One skill for everything, with one chapter per job: the counter, the figures and the customers, the cards and their rewards, deals and messages, events, reviews, and the venue itself (look, sign-up forms, team, tills). |
| `encore-toi` MCP server | `https://api.encoretoi.fr/mcp`, the hosted Encore toi ! server. You sign in with your Encore toi ! account in the browser (OAuth) and tick the venue groups the connection may reach; no key to copy. |

The skill writes nothing before your yes on what will change. The plugin has no script, no hook and
no rule; the Encore toi ! server is the only address it contacts.

## What the Encore toi ! server's tools can do

The tools act on your real venue and your real customers' cards, with the rights of your account.

- **Read** (changes nothing): your figures and reports, your customers and one customer's record,
  balance, history and vouchers, your cards, rewards, deals, events, reviews, messages, reminders and
  newsletter, your sign-up forms, team, tills and their sales. A customer's email, full phone number
  and birth date are never returned; the sign-in email of your team members is shown to you.
- **At the counter**: record a visit, a purchase, a session or a meal, adjust a balance with a reason
  the customer can read, give a reward, redeem a voucher. The last action can be undone within ten
  minutes. The card on the customer's phone updates, and may notify a customer who agreed to it of a
  new league.
- **Customers' records**: create a card (with an email, the customer gets one message to confirm it),
  overwrite a record, merge two, anonymize or delete one. The last three are for good.
- **Your venue**, seen by your customers: cards, rewards, deals, promotions, events, sign-up forms,
  name, contact, colors, logo, review survey.
- **Send to your customers**: a message, an announcement, a newsletter, a rule notice, and the
  reminders you turn on. A preview gives the text and the number of people; the sending needs that
  number and cannot be taken back. A reminder or the newsletter, once turned on, leaves by itself. Messages, announcements and newsletters only reach customers who
  agreed to them; a rule notice and reminders about the card itself can reach every confirmed email.
- **Access**: invite, change or remove a team member (never an owner), connect a till, add a webhook
  (it sends customers' names, emails and phones to the address you give), cut an app or an API key.
- **Never**: show a password, a key, a signing secret or a personal link, make a payment, change your
  plan, or import or export the customer list.

Each tool is described at [encoretoi.fr/docs/mcp/tools](https://encoretoi.fr/docs/mcp/tools).
[Privacy policy](https://encoretoi.fr/confidentialite). Cut the access at any time in your Encore
toi ! workspace: Paramètres, Agents IA et MCP, Applications reliées, Couper. A webhook it added, a
reminder or the newsletter it turned on keeps running until you turn it off.

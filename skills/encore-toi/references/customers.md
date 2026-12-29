# The figures and the customers

## 1. The figures

`dashboardGetTool`, with `days` 7, 30 or 90. Its `view`:

| Question | `view` |
|---|---|
| how is the card doing | `overview` |
| do people come back, how often | `customers` |
| do the rewards work | `rewards` |
| when is it busy, who validates | `on_site` |
| what did a message or a promotion bring | `reports` |

Give the figures, then the trend in one sentence. Never invent a cause the figures do not show.

## 2. Who comes back, who drifts away

`customersListTool` sorts people in three ways. Do not mix them:
- `segment`: the venue's own groups. `dashboardGetTool` with view `segments` gives the rule of each one.
- `state`: the days since the last visit. The audiences of messages use the same names.
- `filter`: a situation, such as a reward to claim or a birthday this month.

"How many": `total`, on the first page. Never count one page.
To bring them back: `references/messages.md`.

## 3. One customer, one sale

- "Why this balance?": `customerHistoryTool`. List the entries with their date and amount, and show that they add up.
- `salesListTool` gives the till sales, `cashbackListTool` the cashback purchases, `passesListTool` the passes. A venue without a connected till has no sale: say so.
- A receipt that was never counted: `saleUpdateTool` with `claim`, only on a card that counts visits.
- A refund already made at the till: `refund`. It moves no money, but takes back what the sale earned.
- No tool undoes either.

## 4. Clean up

A merge or a deletion cannot be undone. Show the name and the card number, say what is lost, and wait for a clear yes on that person.

- **Duplicates**: `customersListTool` with `duplicates`. Show both records and ask if they are the same person.
- `customerMergeTool` keeps one record. An agreement to messages stays only if both had it.
- **"Forget me"**: `customerDeleteTool`. `anonymize` erases who they are, ends their vouchers and their pass, and keeps their visits in the figures. `delete` erases everything. Explain both and let the user choose. Each acts on one card: look for their other cards, and do it for each.
- A nickname out of place on the screens: `dashboardGetTool` with view `nicknames`, then `customerUpdateTool` with `remove_nickname`.

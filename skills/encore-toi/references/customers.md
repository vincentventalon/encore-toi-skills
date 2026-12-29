# The figures and the customers

Sections 1 to 4 read: nothing changes, no yes is needed. Section 5 writes.

## 1. How the card is doing

`dashboardGetTool` with `days` (7, 30 or 90; 30 when the user gives no
period): the number of customers today, and new cards, active customers,
visits and rewards given, day by day, next to the previous period. Give the figures, then the trend
against the previous period in one sentence. Do not invent a cause the
figures do not show.

For more: `dashboardCustomersTool` (loyalty, frequency, age groups),
`dashboardRewardsTool` (do the rewards work), `dashboardOnSiteTool` (busy
hours, who validates what), `dashboardReportsTool` (what a message or a
promotion brought in), `activityLogListTool` (what happened at a given time).

## 2. Who comes back, who drifts away

`segmentsListTool` gives the five segments (new, active, at risk, inactive,
VIP), the rule of each one and how many customers are in it today. Then
`customersListTool` with `segment` (`new`, `active`, `at_risk`, `inactive`,
`vip`) lists the people.

`customersListTool` also filters by situation with `filter`:

| `filter` | Who |
|---|---|
| `reward_available` | can claim a reward now |
| `one_visit_from_reward` | one visit away from a reward |
| `birthday_within_7_days`, `birthday_this_month` | a birthday coming |
| `new_this_month` | took the card this month |
| `not_in_wallet` | did not add the card to their phone's wallet |
| `accepts_offers`, `accepts_bar_email` | gave that consent |

`tag` keeps the customers with a tag, `program_id` those of one program.
The list comes newest cards first, one page at a time (`limit`, then
`cursor`). For "how many": `total`, on the first page, counts everyone who
matches. Never give the length of one page as a total.
`segmentsUpdateTool` sets after how many days someone counts as inactive;
`referrersListTool` says who brought friends.

To bring them back: a message, a reminder or a deal, in
`references/messages.md`; a free voucher for a group, in
`references/counter.md`.

## 3. One customer

- `customerGetTool`: the record as the venue keeps it (name, last four
  digits of the phone, program, balance, visits, segment, tags, staff note,
  consents).
- `customerBalanceTool`: the balance, its unit, its expiry date, the level,
  what they can claim now and the next reward.
- `customerHistoryTool`: the entries of the balance, newest first (visits,
  bonuses, adjustments, rewards claimed, cancellations). Use it to explain
  a balance: list the entries with their date in Paris time and their
  amount, and show that they add up.
- `vouchersListTool`: the vouchers and their status (pending, used,
  returned, cancelled, expired).

Never show an email, a full phone number or a birth date: the tools do not
return them, and they are not to be guessed.

## 4. The till

`salesListTool` lists the sales sent by the till, latest first: time,
amount, receipt, linked customer and what the sale earned on their card.
`receipt_number` finds one receipt, `customer_id` the sales of one
customer. A venue without a connected till has none: say so.

`saleGetTool` gives everything about one sale. A sale with no visit on the
card, or a visit the customer disputes: explain from the history and the
sale, then, after a yes, `saleClaimTool` links the receipt to their card (only a
card that counts visits), or `references/counter.md` fixes the balance. `saleRefundTool` records a refund
already made at the till and takes back what the sale earned; no tool undoes
either.

## 5. Clean up the list

**These cannot be undone. Show the name and the loyalty number, say what is
lost, and wait for a clear yes on that person.**

- `customerDuplicatesListTool` lists the pairs who may be one person, and why.
  The same person: `customerMergeTool`, `customer_id` the record kept,
  `duplicate_id` the one that disappears. Two people:
  `customerDuplicateDismissTool`.
- `customerAnonymizeTool` erases who a customer is and keeps their visits in
  the figures; `customerDeleteTool` erases everything. When someone asks to be
  forgotten, explain both and let the user choose.
- A nickname out of place on the screens: `nicknamesListTool`, then
  `nicknameRemoveTool`.

Exporting or importing the list is done by the user: `workspaceLinkTool`, page
`customer_file`.

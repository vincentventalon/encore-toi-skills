# At the counter

What the team does when a customer is there. Every step here but the
readings writes on a real customer's card: **show what will change and wait
for the user's yes, each time.**

## 1. Find the customer

`customersListTool` with `q`: part of the name, the loyalty card number, or
the full phone number. It gives one line per customer (loyalty number, name,
balance, visits, segment) with its `id` (`crd_…`), which the other tools
take as `customer_id`. Several matches: show them and ask. No match: say so,
and offer to create the card (step 8).

One person can hold several cards of the venue group: each is a customer of
its own, with its own `customer_id`. Take the right one; `program_id` is then
not needed.

`customerCounterTool` says what the counter shows right now: whether today's
visit is counted, what a visit would earn, the welcome gift, the deals of the
day, the birthday gift. `customerBalanceTool` gives the balance and the
rewards they can claim.

## 2. Record what they do today

The type of the card says which tool (`programsListTool`); the others are
refused.

| Card | Tool |
|---|---|
| stamps or points per visit (`visit_points`) | `visitAddTool`: one visit a day |
| points per euro (`spend_points`) | `visitAddTool` with `amount_cents`, the purchase in cents, alcohol excluded |
| cashback | `cashbackPurchaseAddTool` with `amount_cents`; `spend_cents` when the purse covers part of it. `cashbackSpendTool` only takes from the purse |
| pass (prepaid sessions) | `sessionAddTool`: one session a day |
| discount or company card (`company`) | `mealAddTool`: one meal a day |

It is for today only, when the customer is there or has just left: a past
day is fixed with step 3. Ask for the amount when the card needs it and the
user did not give it. `force: true` records a second purchase, session or meal,
only after the user confirms it; there is no second visit the same day on a
card that counts visits.

Also given at the counter: `welcomeRedeemTool` (the welcome gift, once),
`offerRedeemTool` (a deal of the day), `birthdayGiveTool` (the birthday gift).
Call them when the thing is handed over.

Plan to show: the customer (name and loyalty number), what is recorded, the
amount if there is one. After the yes, give the new balance. The card on
their phone updates; a customer who agreed to it may be notified of a new
league.

## 3. Fix a balance

`pointsAdjustTool` with the `customer_id`, `delta` and `reason`.

- `delta` is in the unit of the program (points, stamps, cents for
  cashback, sessions); negative takes away.
- `reason` is read by the customer in their history: write it for them
  ("Forgotten at the counter"), never about alcohol.
- One free session on a pass: `sessionGiveTool`, with a reason.

Plan to show: the customer, the balance now, the delta, the balance after,
the reason. A wrong adjustment is corrected by the opposite one: both lines
stay in the history.

## 4. Undo a mistake

Within ten minutes. `customerLastActionTool` returns the last thing done on
the card: show it, then `customerLastActionUndoTool` with the `kind` and the
`id` it gave. A visit, a meal, a session, points, a reward: all go through
it. A voucher given for nothing never shows there: `voucherCancelTool` takes it
back, and refuses one the customer claimed on their own.
`voucherRedeemCancelTool` makes a voucher used by mistake usable again,
`cashbackCancelTool` cancels a purchase. Later than that, step 3, which cannot
fix a meal, nor a pass that is unlimited or not running.

## 5. Claim a reward, or give one

- **With their balance**: `rewardTakeTool` with the `customer_id`, the
  `reward_id` and `cost`, the cost you showed: if it changed since, nothing
  is claimed. It needs a complete profile (email and birth date) and a
  confirmed email. A program that unlocks its rewards by itself has nothing
  to claim: the voucher is already there.
- **For free**, a gesture or an apology: `voucherGiveTool`, on a stamp or point
  card. Their balance does not move and no message is sent. On a pass,
  `sessionGiveTool`; on cashback, `pointsAdjustTool`.
- **For free, to a group**: `voucherGroupPreviewTool`, show the reward and the
  number of people, wait for the yes, then `voucherGroupGiveTool` with that
  number as `recipients`. A second call gives a second voucher.

## 6. Redeem a voucher

`voucherRedeemTool` with `voucher`: the six-character code the customer
shows, or the voucher id (`vch_…`) from `vouchersListTool`. Call it when the
reward is handed over, not before. Outside its weekdays it is refused and
stays pending: say which days it works.

## 7. A pass, a company card

- `passFormulasListTool`, then `passCreateTool`: the pass waits. Once the user
  says it was paid at the till, `passActivateTool`. `passesListTool` with
  `status: pending` lists the ones that wait. `customerPassTool` says
  where the customer is; `passExtendTool` moves the end date later;
  `passCancelTool` withdraws a pass.
- `companyCardGetTool` says whether the benefit applies now;
  `companyCardRemoveTool` and `companyCardRestoreTool` stop a card and put it
  back.

## 8. Create a card

`customerCreateTool` with `first_name` and an email or a phone number,
`program_id` when the venue group has several open programs. For a discount or
company card, `invitation` instead: the code from `companyInvitationGetTool`.
With an email,
the customer receives a message right away, to confirm it and open their
card: say so in the plan. With a phone number only, nothing is sent and the
team hands the card over. Look for the customer first (step 1).

## 9. Correct a record

`customerUpdateTool` with the `customer_id` and only the fields to change
(names, email, phone, birth date, end of the card): it overwrites them. A
new email must be confirmed again: `customerCardMailTool` sends the message
that asks for it. It also sends the link of a lost card. `customerTagsUpdateTool`
and `customerNoteUpdateTool` replace the tags and the staff note, which the
customer can read: nothing sensitive. A consent is given by the customer
only; `customerMessagesStopTool` withdraws it when they ask, and the venue
cannot undo it.

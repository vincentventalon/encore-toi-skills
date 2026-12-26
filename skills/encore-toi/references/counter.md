# At the counter: visit, balance, reward, voucher, card

What the team does when a customer is there. Every step here but the first
writes on a real customer's card: **show what will change and wait for the
user's yes, each time.**

## 1. Find the customer

`customersListTool` with `q`: part of the name, the loyalty card number, or
the full phone number. It gives one line per customer (loyalty number, name,
balance, visits, segment) with its `id` (`crd_…`), which the other tools
take as `customer_id`. Several matches: show them and ask. No match: say so, and offer to
create the card (step 6) if the user wants.

`customerGetTool` gives the record (program, balance, visits, tags, staff
note, consents) and the `program_id` of the card: when the venue group has
several programs, pass it to `visitAddTool`, `pointsAdjustTool` and
`rewardTakeTool` (the other tools do not take it).

## 2. Record today's visit

`visitAddTool` with the `customer_id`. The card earns what the program
gives, plus the bonuses of the day.

- It is for today only, when the customer is there or has just left: a
  past day is fixed with step 3.
- A card that counts visits takes one visit per day. On a card that counts
  the money spent, a second purchase the same day is accepted and adds its
  points to the same visit (only the same amount within three minutes is
  refused): read the history before recording again.
- Cashback, pass and company cards cannot record a visit here: the tool
  refuses, and it is done at the counter.
- A card that counts the money spent (`spend_points`) needs `amount_cents`:
  the purchase in cents, alcohol excluded. Ask the amount if the user did
  not give it. A card that counts visits ignores it.
- The card on the customer's phone updates; a customer who agreed to it may
  be notified of a new league. No tool undoes a visit: say so in the plan.

Plan to show: the customer (name and loyalty number), "today's visit", the
amount if there is one. After the yes, give the new balance.

## 3. Fix a balance

`pointsAdjustTool` with the `customer_id`, `delta` and `reason`.

- `delta` is in the unit of the program (points, stamps, cents for
  cashback), at most 1000 in points; negative takes away.
- `reason` is read by the customer in their history: write it for them
  ("Forgotten at the counter"), never about alcohol.
- It is for a mistake or something forgotten. Today's visit is step 2.

Plan to show: the customer, the balance now (`customerBalanceTool`), the
delta, the balance after, the reason. A wrong adjustment is corrected by
the opposite one: both lines stay in the history, and a voucher it
unlocked or a level it reached stays.

## 4. Claim a reward

`customerBalanceTool` gives the balance, the rewards the customer can claim
now (`available_rewards`) and the next one. The customer chooses, then
`rewardTakeTool` with the `customer_id`, the `reward_id` and `cost`, the
cost you showed: if it changed since, nothing is claimed. The cost leaves
the balance and a voucher is created, with its code.

Claiming a reward, like redeeming a voucher, needs a complete profile
(email and birth date) and a confirmed email: without them the tool
refuses, and the customer does both on their card. A program that unlocks
its rewards by itself has nothing to claim: the voucher is already there
(step 5). A reward can have its own weekdays:
it is claimed any day, but collected only on those days (step 5).

## 5. Redeem a voucher

`voucherRedeemTool` with `voucher`: the six-character code the customer
shows, or the voucher id (`vch_…`) from `vouchersListTool`, which lists a
customer's vouchers with their status (pending, used, returned, cancelled,
expired)
and weekdays. Once redeemed, the voucher no longer works: call it when the
reward is handed over, not before. Outside its weekdays it is refused and
stays pending: say which days it works.

## 6. Create a card

`customerCreateTool` with `first_name` and `phone` (as written; without a
country code it is read as French), `last_name` if given, `program_id` when
the venue group has several open programs. Nothing is sent to the customer:
the team hands the card over. Look for the customer first (step 1): the
same person should not get two cards. Their email and birth date are added
later by the customer, on the card.

## 7. Correct a name or a phone number

`customerUpdateTool` with the `customer_id` and only the fields to change
(`first_name`, `last_name`, `phone`): it overwrites them. Show the old and
the new value (for the phone, only the last four digits of the old one are
known). Email, birth date and consents are changed by the customer
only, on their card.

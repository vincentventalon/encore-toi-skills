# At the counter

Each step here writes on a real customer's card: a yes every time.

## 1. Find the customer

1. `customersListTool` with `q`: part of the name, the card number or the full phone number.
2. `customerGetTool` with the id (`crd_…`): `today` says what they can get now.

One person can hold several cards, each with its own id: take the right one.

## 2. Record today

`visitAddTool` works for every card. What it needs depends on the card:

| Card | What to know |
|---|---|
| stamps or points per visit | one visit a day |
| points per euro | `amount_cents` is required, alcohol excluded; several purchases a day add up |
| cashback | `amount_cents` for the purchase, `spend_cents` for what the purse pays, or both; no alcohol in either |
| pass | one session a day |
| company or discount card | one meal a day; a meal outside the benefit's days is counted too |

- Ask for the amount if the card needs it.
- `force` records a second session or meal, or the same purchase again. Only once the user confirms it.
- For today only. Fix a past day with `pointsAdjustTool`.

Show: name, card number, what is recorded, the amount.

## 3. A reward, a voucher

- **They pay with their balance**: `rewardClaimTool`, with the `cost` you showed. It needs their birth date and a confirmed email.
- A card that unlocks its rewards by itself has nothing to claim: the voucher is already there.
- **The reward is handed over**: `voucherUseTool`, at that moment, not before. Any voucher needs a confirmed email first: `locked`, in `today`, says what is missing.
- **The venue offers something**: `giftGiveTool`. A reward works on a stamp or point card, a session on a running pass. On cashback, use `pointsAdjustTool`.
- The welcome gift is given once per person, the birthday gift once a year. Both need a confirmed email.
- **A group gets a voucher**: `references/messages.md`.

## 4. Fix a mistake

- Within ten minutes: read `last_action` with `customerGetTool`, show it, then `actionUndoTool` with its `kind` and `id`.
- A voucher the venue offered is not in `last_action`: use kind `voucher_itself` and its id (`vch_…`).
- Later: `pointsAdjustTool`. Show the balance now, the change, the balance after. The customer reads the `reason`.
- It cannot fix a meal, nor a pass that is unlimited or not running.

## 5. A pass

1. `passUpdateTool` with `request`: the pass waits.
2. The user says it was paid at the till: `activate`. Never before.

## 6. A new card, a record

- Look for the person first: they may have a card already.
- `customerCreateTool` with an email: a message leaves right away. Say so before the yes. With a phone number only, nothing is sent.
- A company card needs its `invitation`, from `programGetTool`.
- `customerUpdateTool` overwrites what you give. A new email must be confirmed: `customerCardMailTool` sends that message, and also the link of a lost card.
- The customer can read their tags and their note: nothing sensitive.
- Only the customer agrees to messages. `stop_messages` stops them when they ask, and the venue cannot turn them back on. Emails about the card itself (a reward ready, a balance about to expire, a rule that changes) can still leave: tell them.

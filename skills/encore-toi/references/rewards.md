# The programs and their rewards

A program is one card of the venue group: what a visit or a euro earns, and
the rewards it gives. Reading asks nothing. **A change is seen by every
customer of the card: show the old and the new value and wait for the
user's yes.**

## 1. Read

- `programsListTool`: the programs (name, type, unit, open or closed, the
  rule in one sentence) and their `program_id`.
- `programGetTool`: one program and all its rules (what a visit or a euro
  earns, bonuses, referral, expiry, leagues).
- `rewardsListTool`: the rewards, grouped by program (the main one first),
  lowest cost first within each (name, cost in the unit of the program, active or retired, own weekdays if any). `status:
  retired` lists the withdrawn ones; `program_id` narrows to one card.

## 2. Change what a program gives

Read it first with `programGetTool`, then `programUpdateTool` with the
`program_id` and only the fields to change:

| Field | What it sets |
|---|---|
| `name` | the name of the card |
| `per_visit` | what a visit earns (a card that counts visits only) |
| `per_euro` | points per euro spent (a card that counts spending only) |
| `on_signup` | what a new card starts with; 0: nothing |
| `referral_bonus`, `referral_friend_bonus` | for the referrer and for the friend, at the friend's first visit; 0: none |
| `reward_weekdays` | the days rewards are collected at the counter; `null`: every day |

It applies from now on: what customers already earned does not move. Say
so in the plan. The other rules (expiry, leagues, the look of the card) are
changed in the Encore toi ! workspace.

## 3. Add a reward

`rewardCreateTool` with `title` (as customers read it, never alcohol, and
no vague drink that does not say it is alcohol-free), `cost` in the unit of the program, `program_id` when there are
several, `discount_cents` if it takes an amount off the bill, `weekdays` if
it is collected on its own days. Customers see it on their card right
away. Look at `rewardsListTool` first (retired ones too): a reward that
exists is edited or restored, not created twice.

## 4. Edit a reward

`rewardUpdateTool` with the `reward_id` and only the fields to change
(`title`, `cost`, `discount_cents`, `weekdays`). Vouchers already claimed
keep their name and cost, but follow the new weekdays: say it when the
days change. `weekdays: null` follows the program; all seven: every day.

## 5. Retire or restore a reward

`rewardStatusTool` with the `reward_id` and `status`: `retired` withdraws
it (customers can no longer claim it; vouchers already claimed still
work), `active` brings it back. No tool deletes a reward.

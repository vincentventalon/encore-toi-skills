# The loyalty cards

A program is one card of the venue group: what a visit or a euro earns, the
rewards it gives, how it looks. Reading asks nothing. **A change is seen by
every customer of the card: show the old and the new value and wait for the
user's yes.** One tool changes one subject; give only the fields that change.

## 1. Read

- `programsListTool`: the cards (name, type, unit, open or closed, the rule in
  one sentence, customers, visits and rewards over 30 days) and their
  `program_id`.
- `programGetTool`: one card and all its rules.
- `rewardsListTool`: the rewards, grouped by card, lowest cost first (cost in
  the unit of the card, active or retired, own weekdays if any).
- `cardDesignGetTool`: the front and the back, as customers hold them.

## 2. Create, close or delete a card

`programCreateTool` with `kind` (`stamp`, `point`, `cashback`, `prepaid`,
`discount`, `coupon`, `membership`) and `name`. It is open right away, next to
the main one, with the settings the workspace suggests: agree with the user
on the kind, what it earns and its rewards first, then adjust it with the
tools below.

- `programMainTool`: the card new customers take on the venue's page.
- `programStatusTool`: `closed` takes no new customer; cards already held still
  work. Prefer it to `programDeleteTool`, which only deletes a card nobody
  ever took, and closes the others.

## 3. Change what a card gives

| Subject | Tool |
|---|---|
| name | `programRenameTool` |
| points or stamps per visit, points per euro | `programEarningUpdateTool` |
| extra for signing up, for a weekday, for weeks in a row, for an event badge | `programBonusesUpdateTool` |
| referral | `programReferralUpdateTool` |
| birthday | `programBirthdayUpdateTool` |
| days when rewards are collected | `programRewardDaysUpdateTool` |
| how rewards are won: the customer spends the balance, or they unlock by themselves | `programRewardModeUpdateTool` |
| how long a balance lasts | `programBalanceExpiryUpdateTool` |
| cashback: the share, the most a purse holds, the word for the balance | `cashbackRulesUpdateTool`, `programUnitNameUpdateTool` |
| pass: what is sold | `passFormulaCreateTool`, `passFormulaUpdateTool`, `passFormulaStatusTool` |
| pass: what happens at zero, one visit in so many given | `passRulesUpdateTool` |
| discount or company card: the benefit, its days | `programBenefitUpdateTool` |
| end of the card, number of visits it counts | `cardLimitsUpdateTool` |

Most changes apply from now on: what customers already earned does not move.
Three also hit the cards already held, so say it before the yes: a shorter
balance expiry wipes the older balances and vouchers, `auto_reset` takes the
whole balance at the next unlock, and an end date stops the card. A change
that takes something away from customers is announced 30 days before: see
"Tell customers a rule changes" in `references/messages.md`.

A company card is taken by link: `companyInvitationGetTool` gives it, for the
company only; `companyInvitationRenewTool` replaces it, and the old one stops
working for good. `companyMealsTool` gives the company its total. Never tell
it what one employee eats.

## 4. The rewards

- **Add**: `rewardCreateTool` with `title` (as customers read it, never
  alcohol), `cost` in the unit of the card, `program_id` when there are
  several, `discount_cents` if it takes an amount off the bill, `weekdays` if
  it has its own days. Look at `rewardsListTool` first, then again with
  `status: retired`: a reward that exists is edited or restored, not created
  twice.
- **Edit**: `rewardUpdateTool`. Vouchers already claimed keep their name and
  cost, but follow the new weekdays: say it when the days change.
- **Retire or restore**: `rewardStatusTool`. Retired, it can no longer be
  claimed; vouchers already claimed still work. No tool deletes a reward.

## 5. The look of a card

`cardColorsUpdateTool`, `cardPhotoUpdateTool`, `cardLayoutUpdateTool` (title and
lines of the front), `cardStampsUpdateTool` (the drawing of the stamps),
`cardBackUpdateTool` (the back, line by line: the list replaces the former one).
Cards already held update without a notification. The logo, the colors and
the fonts of the whole venue are in `references/venue.md`.

## 6. Leagues, badges and the monthly top 10

- `leaguesListTool`, then `leaguesUpdateTool` (names and thresholds) and
  `leagueImageUpdateTool`. Lowering a threshold moves up at once those who
  reach it; raising one never moves anyone down.
- `eventBadgesListTool`, `eventBadgeCreateTool`, `eventBadgeRenameTool`. A badge is
  won by visiting on the day of an event that carries it.
  `eventBadgeRetireTool` is for good.
- `leaderboardGetTool` gives the top 10 and the page to show on a screen;
  `leaderboardPrizesUpdateTool` sets its prizes.
- `counterScreenUpdateTool` turns on or off the QR code customers scan to count
  their own visit; `counterScreenVisitsTool` lists those visits.

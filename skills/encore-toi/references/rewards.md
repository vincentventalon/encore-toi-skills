# The loyalty cards

A program is one card: what a visit or a euro earns, its rewards, its look.
Every customer who holds it sees a change: read it first (`programsListTool`, then `programGetTool`), and show the old and the new value.

## 1. Create a card

1. Agree on the kind, what it earns and its rewards.
2. `programCreateTool`. It is open right away, next to the main one.
3. `programUpdateTool` for its rules, `cardDesignUpdateTool` for its look.
4. Say how customers get it. New customers take the main card: `main` makes it that one. Another card needs a sign-up form (`references/venue.md`), or its invitation link for a company.

## 2. Change the rules

`programUpdateTool` changes them from now on. Some changes also hit the cards already held, so say it before the yes:
- a shorter `validity_months` or `validity_days` wipes older balances and vouchers;
- the reward modes `auto` and `auto_reset` turn balances already earned into vouchers at the next visit; `auto_reset` takes the whole balance;
- `reward_weekdays` also applies to vouchers already claimed;
- `expires_on` or `expires_after`, in `cardDesignUpdateTool`, stops the card, and `visit_limit` applies at once.

A change that takes something away is announced 30 days before, by a rule notice: `references/messages.md`.

`status` `closed` takes no new customer, and the cards already held still work. Prefer it to `programDeleteTool`. The main card cannot be closed: make another one main first.

## 3. The rewards

- Before `rewardSaveTool`, look at the retired ones too: bring one back rather than create it twice.
- Vouchers already claimed keep their name and cost, but follow the new `weekdays`.
- No tool deletes a reward: retire it. Vouchers already claimed still work.

## 4. Leagues, badges, top 10

- Leagues: `programUpdateTool`. A lower threshold moves people up at once. A higher one moves nobody down.
- Badges: `settingsUpdateTool`, `event_badges`. Customers win one by visiting on the day of an event that carries it.
- Top 10: `dashboardGetTool` with view `leaderboard`, with a page to show on a screen. Its prizes: `settingsUpdateTool`.

## 5. A company card

Its invitation link is in `programGetTool`: for that company only. `renew_invitation` makes the old one stop for good.
`dashboardGetTool` with view `company_meals` gives the total for the company. Never tell it what one employee eats.

# Deals, promotions and what customers receive

**A message reaches real people and cannot be taken back.** Always the same
three steps, never skipped, even when the user is in a hurry:

1. Call the Preview tool. It shows the text as it arrives, how many people
   get it, who does not and why, and what blocks it.
2. Show the user the text and the number of people, and wait for an explicit
   yes on both.
3. Call the Send tool with that number as `recipients`. If the number has
   changed since, nothing is sent: preview again.

Messages, announcements and the newsletter only reach customers who agreed
to them. Two things also reach the others, at their confirmed email: a rule
notice, and, when `by_mail` is on, the reminders about the card itself (not in
the phone, reward ready, balance reached, unused voucher), then with the
standard text and not the one you show. Never propose to get around a
refusal, a consent or the weekly limit. Write in the language of
the customers. No alcohol, no price of a drink, no promise the user did not
make.

## 1. Send or schedule a message

`messagePreviewTool` with `text`, `audience` and `via` (`push`: a notification on
their phone; `mail`: an email), then `messageSendTool`, or `messageScheduleTool`
with `at`, in the venue's time. The audiences:

| `audience` | Who |
|---|---|
| `all`, `program` | everyone; the holders of one card (`program_id`) |
| `week`, `active` | came within 7 days; within 30 days but not this week |
| `slowing`, `at_risk`, `lost` | last visit 30 to 60 days ago; 60 to 90; more than 90 |
| `never` | took the card, never came |
| `reward_waiting`, `expiring` | a reward or a voucher waiting for 14 days; a balance, a voucher or a pass expiring within 30 days |

To list who is in `week` to `never`, or in `reward_waiting`: `customersListTool`
with `state`, not `segment`, whose rules are different. The list includes people
who did not agree to messages: only the preview gives the real number.

`sendsListTool` and `sendGetTool` tell how it went and how many people came;
`sendCancelTool` removes a scheduled message before it leaves. The same message
is not sent twice within 24 hours.

## 2. A deal, a promotion

- **A deal** is asked for at the counter (a free coffee on Mondays):
  `offerCreateTool` with `title` and `status`. `published`, customers see it on
  their card right away; `draft`, only the team. `offersListTool` finds one,
  `offerUpdateTool` changes it, `offerStatusTool` publishes or ends it.
- **A promotion** makes a scan earn more for a while (double stamps on
  Tuesdays): `promotionCreateTool` with the first and last day, `mode` and
  `amount`, `weekdays` and hours if any. `promotionsListTool` finds one,
  `promotionUpdateTool` changes it, or ends it sooner with `ends_on`; `promotionDeleteTool` stops it at once.

Neither notifies anyone. To tell customers about a published deal or a
visible event: `announcementPreviewTool`, then `announcementSendTool`.

## 3. The automatic reminders

`remindersListTool` lists them (what triggers each one, on or off, how many
left, how many customers came back). `reminderGetTool` gives one with its
messages, its possible timings and words in brackets. To set one up:

1. `reminderAddTool`: on the list, turned off.
2. `reminderUpdateTool`: its text, its timing. It never turns it on.
3. Show the text, when it leaves and how many people it can reach. After an
   explicit yes, `reminderSwitchTool` with `enabled: true`: from then on it
   writes to customers by itself.

`enabled: false` pauses it; `reminderRemoveTool` takes it off the list.
`reminderMessagesListTool` says what really left, or why someone did not get it.

## 4. The newsletter

It writes itself from the events and the deals. `newsletterGetTool` gives its
settings, `newsletterUpdateTool` changes the rhythm, the day, the hour and the
word of the owner. `newsletterPreviewTool` shows the next issue: always before
`newsletterSwitchTool` (it then leaves by itself) or `newsletterSendTool` (one
issue now).

## 5. Tell customers a rule changes

The terms of the card promise 30 days' notice when a rule changes to the
customers' disadvantage. `ruleNoticePreviewTool` with `topic`, `body` and
`effective_on`, then `ruleNoticeSendTool`. It changes no rule by itself: agree
with the user on who changes it, and when.

## 6. The settings

`sendRulesGetTool` gives the weekly limit, the hours, and what blocks a message
right now; `sendRulesUpdateTool` changes them only when the user asks for it,
not to get around a block. `mailSettingsUpdateTool` sets the sender name, the
reply address and the word of the welcome email (`welcomeMailPreviewTool`
shows it). `recapMailPreviewTool` sums up last month for the managers.

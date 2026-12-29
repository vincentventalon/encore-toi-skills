# Deals, promotions, messages

## 1. Before anything reaches customers

A message reaches real people and cannot be taken back. Never skip a step, even in a hurry:

1. The preview tool: the text as it arrives, how many people get it, what blocks it. For a group voucher: the reward and the number only.
2. Show the user the text and the number of people. Wait for an explicit yes on both.
3. The send tool with the same fields, and that number as `recipients`. If the number changed, nothing is sent: preview again.

- Never get around a refusal, a missing agreement or the weekly limit, nor change a setting to do so.
- Write in the customers' language. No promise the user did not make.

## 2. Which tools

| The user wants to | Preview, then send |
|---|---|
| write a line to everyone, or to those who drift away | `messagePreviewTool`, `messageSendTool`, with `text`, `audience` and `via` |
| tell customers about a published deal or a visible event | the same two, with `item_id` and nothing else |
| send one newsletter now | `newsletterPreviewTool`, `newsletterSendTool` |
| tell customers that a rule changes | `ruleNoticePreviewTool`, `ruleNoticeSendTool` |
| offer a voucher to a group | `voucherGroupPreviewTool`, `voucherGroupGiveTool` |

- Messages, announcements and newsletters only reach customers who agreed to them. The preview gives the real number, not `customersListTool`.
- **Later**, for a line of text only: `at`, in the venue's time. Who gets it is worked out at that time. `messageCancelTool` removes it before it leaves.
- **A rule notice** goes to every customer with a confirmed email, at least 30 days ahead. It changes no rule: agree on who changes it, and when.
- **A group voucher** appears on their card without a message, and expires with their balance: perhaps soon for those who drift away. A second call gives a second voucher: after a timeout, read one of them with `customerGetTool` first. Taking it back is one customer at a time, within ten minutes.

What left and how it did, reminders included: `messagesListTool`.

## 3. A deal, a promotion

- **A deal** is asked for at the counter, such as a free coffee on Mondays: `offerCreateTool`, then `offerUpdateTool` to change, publish or end it. `draft` is for the team only, `published` shows on the cards right away.
- **A promotion** makes a scan earn more, such as double stamps on Tuesdays: `promotionCreateTool`, then `promotionUpdateTool`. It always has a last day.

Neither notifies anyone. Announcing it is a separate step, with its own yes.

## 4. The reminders

1. `remindersListTool`, with `reminder_id` for its text, its timings and how many people it can reach.
2. `reminderUpdateTool`: put it on the list with `on_list`, set its text and its timing. A new one stays off. One already on leaves by itself with the new text: get the yes of step 3 first.
3. Show the text, when it leaves and how many people it can reach. Wait for an explicit yes.
4. `autoSendSwitchTool` with `enabled` true.

`by_mail` is on from the start, except for `expiring_soon`, which only goes on the card. With it, reminders about the card itself (reward ready, unused voucher…) also reach customers who did not agree to offers, at their confirmed email. Those get the standard text, not the venue's: say so.

## 5. The newsletter

It writes itself from the events and the deals.
1. `newsletterUpdateTool`: rhythm, day, hour, a word from the owner for the next issue. If it is already on, that issue leaves with it: show the preview first.
2. `newsletterPreviewTool`: show the text and the number of people.
3. After the yes, `autoSendSwitchTool` for every issue, or `newsletterSendTool` for this one.

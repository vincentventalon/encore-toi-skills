# The venue: look, forms, team, tills

Reading asks nothing. **What the pages and the cards show changes for
everyone right away: show the old and the new value, and wait for the
user's yes.**

## 1. Name, contact, addresses

- `settingsGetTool`, then `settingsUpdateTool` (name, welcome text, gift of the
  first visit) and `contactUpdateTool` (address, phone and email on the back of
  the cards).
- `venuesListTool`, `venueCreateTool`, `venueUpdateTool`, `venueDeleteTool`: the
  addresses of the group. `addressSearchTool` finds the latitude and the
  longitude: check the match with the user when there are several.

## 2. Colors, logo, photo

`styleGetTool`, then `styleUpdateTool`: colors, fonts (`fontsListTool`), buttons, on
the pages, the cards and the emails. Read `warnings` in the answer and tell the
user what would be hard to read.

From the venue's website: `siteStyleGetTool` returns its look, ready for
`styleUpdateTool`, and the logos and photos it found. `pictureAddTool` keeps a
picture from its web address, then `logoUpdateTool` or `coverPhotoUpdateTool`
puts it up. Only a picture the user may use. A file on their computer is
added in the workspace.

The look of one card only: `references/rewards.md`.

## 3. Sign-up forms and flyers

- `formsListTool`, `formGetTool`: the pages where customers take a card.
  `formCreateTool` makes one for a card (the card cannot be changed later),
  `formUpdateTool` changes its words, fields and questions, `formStyleUpdateTool`
  its look. An extra question is written first (`formQuestionCreateTool`), then
  added to a form.
- `flyerCreateTool` makes a flyer with a QR code; give the user its `page_url`,
  where they download the PDF.
- `formDeleteTool` is for good: its link, its printed QR codes and its flyers
  stop working. Say so.

## 4. The team

`teamListTool` first. `teamInvitationCreateTool` emails an invitation right away:
only to an address the user gave, confirmed with them. `teamMemberCreateTool`
adds a server without an email, or a tablet. `teamMemberRoleTool` changes a
role, `teamMemberRemoveTool` removes someone at once and cannot be undone. No
tool names an owner: `workspaceLinkTool`, page `team_new_owner`.

## 5. Tills, webhooks, access

- `tillsListTool`, `tillCreateTool`, `tillCloseTool`; `tillEventsListTool` says why a
  sale did not count. `posActionCreateTool` sets a till code that validates a
  voucher or adds to a balance. `saleSettingsUpdateTool` sets how a sale without
  a customer finds its own.
- `webhookCreateTool` sends customers' names, emails and phones to an outside
  address: only one the user gave, and say so before the yes. Then
  `webhookTestTool`; `webhookDeliveriesListTool` and `webhookDeliveryReplayTool` when
  something was missed.
- `connectedAppsListTool`, `apiKeysListTool`: who has access.
  `connectedAppDisconnectTool` and `apiKeyRevokeTool` cut it at once: a till may
  stop working, and the app in use can cut itself off. Name what stops first.
  Cutting an app does not stop a webhook it added, nor a reminder or a
  newsletter it turned on: `webhookDeleteTool`, `reminderSwitchTool` and
  `newsletterSwitchTool` do.
- `planGetTool`: the plan, and what is turned off.

A secret, a password or a key is only read by an owner, in the workspace:
`workspaceLinkTool` gives the page.

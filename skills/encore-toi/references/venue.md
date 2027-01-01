# The venue

Pages and cards change for everyone right away: show the old and the new value first.

## 1. Name, contact, addresses

- `settingsGetTool`, then `settingsUpdateTool` for the name and the contact email.
- `venueSaveTool` for the address, the phone, the opening hours and the Google page of each venue. Several match on the map: ask which one.
- The emails of the card (sender, reply address, welcome word): `mailSettingsUpdateTool`. `messagePreviewTool` with `automatic` shows the welcome email or the monthly recap.

## 2. Colors, logo, photo

- `styleUpdateTool`: read `warnings` in the answer, and say what would be hard to read.
- **From their website**: `settingsGetTool` with section `website` and `url` gives its colors, logos and photos, ready for `styleUpdateTool`.
- **A picture**: `photoAddTool` with kind `logo` or `photo`, then `logo` or `cover_photo` in `styleUpdateTool`. For a file on their phone, give the page it returns. Only a picture the user may use.

## 3. Sign-up forms and flyers

- `formSaveTool` makes the page where customers take a card. Its card cannot be changed later.
- `flyerSaveTool` makes the flyer with its QR code.
- `formDeleteTool` kills the link of a form, its flyers and the QR codes already printed. Say so.

## 4. The team

- `teamInviteTool` with an `email` and a `role`: the invitation leaves right away. Only an address the user gave, read back to them. Ask which role: `server`, the counter only; `manager`, also customers, figures and messages.
- With `device_name` instead: a server account without an email, such as a tablet. The owner makes their personal link: `workspaceLinkTool`, page `team_member`.
- `teamMemberUpdateTool` changes a role, `teamMemberRemoveTool` takes someone out or cancels an invitation.
- Naming an owner: page `team_new_owner`.

## 5. Tills and webhooks

- `tillCreateTool` connects a till, `tillCodeSaveTool` sets what a code on a sale does. The owner makes its secret in the workspace: page `till_secret`, or `webhook_secret` for a webhook. The old secret stops working at once: never for one that works.
- A sale did not count: `activityLogListTool` with source `tills` says why.
- `webhookSaveTool` sends customers' names, emails and phones to an outside address, and keeps running after this app is disconnected. Only an address the user gave. Say both before the yes.
- Then `webhookTestTool`. Something was missed: `activityLogListTool` with source `webhook`, then `webhookTestTool` with `delivery_id`.

## 6. Who has access

- `accessListTool` lists the apps and the API keys. `current` marks the access you are using: cutting it stops you.
- `accessRevokeTool`, once confirmed, cuts one at once. A till may stop working: say what stops.
- Cutting an app does not stop what it turned on. Check the webhooks, the reminders, the newsletter and the scheduled messages.

# The events

A visible event is on the venue's page, on customers' cards and on its website at once: show what it will say first.
It notifies nobody. Announcing it is a separate step: `references/messages.md`.
Times are in the venue's time: `2027-01-05T19:00`, or `2027-01-05` for the whole day. For a copy or a recurring date, the day alone keeps the usual hours. Never convert them.
No alcohol in it: the server does not check.

## 1. Create

1. `eventsListTool` for that day, then `eventSeriesListTool`: it may already be there.
2. `eventCreateTool`:
   - something new: `title`, `starts_at`, `visible`;
   - the same event on another day: `copy_of`, `starts_at`, `visible`;
   - one more date of a recurring event: `series_id`, `starts_at`, `visible`. The rest is filled in.
3. Not final yet: `visible` false. Show it once the user has read it.

Ask only for what matters: the time, how to book. Never make up a price, a place or a link.
The texts above the dates are changed with `eventsPageUpdateTool`.

## 2. Change, show, hide

- `eventGetTool` first, then `eventUpdateTool` with only what changes.
- A new `starts_at` alone keeps the length.
- `facts`, `tags`, `links` and `custom_fields` are replaced whole: give back what stays.
- Full: `sold_out`. Cancelled or postponed: ask whether to hide it, or to say it in the `title` or the `text`.

## 3. What comes back every week or month

1. `eventSeriesSaveTool` says once what each date starts from. It adds no date.
2. `eventCreateTool` with `series_id` adds each date, one call per date. Show them all before the yes.

Dates already added do not follow a change of the recurring event, nor its hiding: change each one.

## 4. A photo

Only a picture the user may use. JPEG, PNG or WebP, at least 400 pixels wide, 5 MB at most.

- **On the web**: give the address of the image as `photo` in `eventCreateTool` or `eventUpdateTool`, or to `photoAddTool` as `url`, with kind `event`.
- **In ChatGPT**: the user puts the picture in the conversation. `photoAddTool` takes it as `file`, with kind `event`.
- **On their phone or computer**: `photoAddTool` with kind `event`, `event_id` and no picture returns the page of that event, where they add it. Give them the link.

With `url` or `file`, the photo is on no event yet: pass the id it returns as `photo` in `eventCreateTool` or `eventUpdateTool`.

## 5. Delete

Propose hiding first. `eventDeleteTool` is for good, for an event or a recurring one. Deleting a recurring event leaves its dates.

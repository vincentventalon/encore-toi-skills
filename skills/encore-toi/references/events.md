# The events

What the venue plans: single events, recurring ones and their dates, and the
texts of the events page. Reading asks nothing. **A visible event is on the
venue's page, on customers' cards and on the venue's own website at once: show
what it will say, and wait for the user's yes.** Showing an event notifies
nobody: announcing it is a separate step (`references/messages.md`).

Times are in the venue's time, both ways: `2027-01-05T19:00`, or `2027-01-05`
for the whole day. Never convert them.

## 1. Read

- `eventsListTool`: the events not over yet, hidden ones included;
  `period: past` or `all`, `visible`, `from` and `to` narrow the list.
- `eventGetTool`: everything one event says.
- `eventSeriesListTool`, `eventSeriesGetTool`: what comes back every week or
  month, and what each new date starts from.
- `eventsPageGetTool`: the title, the introduction and the note above the dates.

## 2. Create

Look first at `eventsListTool` for that day, and at `eventSeriesListTool`: a date
of something that comes back is added with `eventSeriesDateAddTool`, already
filled, not created from nothing. Otherwise `eventCreateTool` with `title`,
`starts_at` and `visible`. Unsure whether it is final: `visible: false`, then
`eventVisibilityTool` after the user has read it.

Ask for what is missing only when it matters (the time, how to book). Do not make
up a price, a place or a link. An event text never praises alcohol or gives its
price.

## 3. Change

`eventUpdateTool` with only the fields to change. A new `starts_at` alone keeps
the length. A list (`facts`, `tags`, `links`, `custom_fields`) replaces the whole
list: read it first, and give back what stays. An empty text erases.

What comes back every week or month: `eventSeriesCreateTool`,
`eventSeriesUpdateTool`, `eventSeriesVisibilityTool`, then its dates one by one with
`eventSeriesDateAddTool`. Dates already created do not follow a change of the
series, nor its hiding: change or hide each one with `eventUpdateTool` or
`eventVisibilityTool`. The texts of the page: `eventsPageUpdateTool`.

Full: `sold_out: true`. Cancelled or postponed: ask whether to hide it
(`eventVisibilityTool`) or to say so in `notice`. Again another day:
`eventDuplicateTool`.

## 4. A photo

`eventPhotoAddTool` takes the web address of a picture the user may use and gives
the id for `photo_id`. `eventPhotosListTool` lists the ones already there. A file
on the user's computer is added in their workspace.

## 5. Delete

`eventDeleteTool` and `eventSeriesDeleteTool` cannot be undone: propose hiding
first, and delete only what the user named.

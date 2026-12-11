# Combat Training Centre — badge requests

Discord-native intake and tracking for training badges, replacing the
Google Form → Sheet → Discord pipeline.

Each request becomes its own thread, created standalone so nothing lands in the
channel feed, with the ticket card as the first message inside it. The queue
channel becomes a list of open requests rather than a wall of embeds.

```
Member                          Instructor
------                          ----------
/badge request
  ↓ pick badges (up to 5)
  ↓ pick every level needed per badge
  ↓ optional notes
  └─→ one thread per badge ───→ [ Claim ]
                                  ↓
  [ Open Schedule Tool ] ←────→ [ Open Schedule Tool ] / [ Set a Time/Date ]
    either side marks hours        ↓
                               [ Book a time ] ──→ booked, reminder an hour before
                                  ↓
                               [ Badge Completed ] / [ All passed ]
                               [ Partial ] / [ Record result ]
                                  ↓
                               [ Open taw.net ]   ← the one manual step
                               [ Submitted ] ────→ done, thread archived
```

## Setup

Add to `config.json` under `discord.am2`:

```json
"combat_training_centre": {
  "queue_channel_id": 1111111111111111111,
  "instructor_role_id": 1111111111111111111,
  "config_role_id": 0,
  "assign_role_id": 0,
  "panel_role_id": 0,
  "taw_award_url": "https://www.taw.net/",
  "create_threads": true,
  "hide_thread_notices": true,
  "archive_on_award": true,
  "daily_bump": true,
  "bump_days": 3,
  "lock_on_award": false,
  "nudge_unclaimed_hours": 48,
  "nudge_unawarded_hours": 72
}
```

Every key has a default, so a missing block will not raise — but
`queue_channel_id` must be set or requests have nowhere to go.
Battalions without a `combat_training_centre` section are not registered.
Set the battalion's `name` beside that section; put `site_url` inside CTC.

Any `*_role_id` accepts a single id or a list, so several roles can share an
ability:

```json
"panel_role_id": [1111111111111111111, 2222222222222222222]
```

| Key | Default | Notes |
| --- | --- | --- |
| `queue_channel_id` | — | Where request threads are created. Required. |
| `instructor_role_id` | `0` | Claim/complete/award, and the queue and stats commands. **`0` means anyone**, for local testing only. |
| `guest_instructor_role_id` | `0` | Guest TIs, who can claim a request's second seat next to its TI. `0` hides **Claim as Guest TI**; see [Guest TIs](#guest-tis). |
| `config_role_id` | `0` | Who may edit the catalogue. `0` falls back to the Manage Server permission. |
| `assign_role_id` | `0` | Who may set who is working on a request. `0` falls back to the instructor roles. |
| `member_role_id` | `0` | Who may raise a request with this unit. `0` means anyone. Staff can always request. |
| `manager_ids` | `[]` | User ids who staff this battalion without holding its roles. Repeat in each battalion they manage. |
| `site_url` | `""` | This battalion's CTC website. Adds links to the catalogue, panel and every ticket. |
| `panel_role_id` | `0` | Who may post the request panel. `0` falls back to the Manage Server permission. |
| `taw_award_url` | `""` | Deep link on completed tickets. Omitted if blank. |
| `create_threads` | `true` | `false` posts cards in the channel instead. |
| `private_threads` | `false` | `true` makes each request a private thread. See below. |
| `hide_thread_notices` | `true` | Deletes Discord's "started a thread" message. Needs Manage Messages. |
| `archive_on_award` | `true` | Archives the thread once submitted or cancelled. |
| `daily_bump` | `true` | Posts a silent line in open threads so they do not auto-archive. |
| `bump_days` | `3` | How many days between those lines. Capped by the thread's own auto-archive window. |
| `lock_on_award` | `false` | Also locks it, so only moderators can reopen. |

A Forum channel is detected automatically — each request becomes a forum post
and Discord posts no system message, so `hide_thread_notices` is unused there.

### Private threads

With `private_threads: true` a request is visible only to the member who raised
it, plus anyone holding **Manage Threads** on the channel. Grant that permission
to the instructor role and instructors see every request without the bot having
to add them to each one individually.

The bot needs **Create Private Threads** as well, and members are blocked from
inviting others (`invitable=False`). Discord posts no "started a thread" notice
for private threads, so `hide_thread_notices` is unused in this mode.

Public and private are fixed at creation and Discord cannot convert between
them, so switching the flag only affects new requests. Existing threads keep
whatever they were made as.

### Bot permissions on the queue channel

View Channel, Send Messages, Embed Links, Read Message History,
Create Public Threads, Create Private Threads, Send Messages in Threads,
Manage Messages (to delete thread notices), Pin Messages (to pin each request's
card at the top of its thread), and Mention All Roles — the last
only if the instructor role is not set "Allow anyone to @mention this role",
otherwise pings render but never notify.

Permission integer `377957346304` covers all of those except Pin Messages,
which Discord now has as its own permission, separate from Manage Messages:
grant it to the bot's role on the queue channel. Without it everything else works and cards stay unpinned.

Members need **View Channel** on the parent channel; thread visibility is
inherited and cannot be granted separately. Deny them Send Messages and allow
Send Messages in Threads to keep the channel a clean list.

## Several battalions in one server

More than one unit can run its own training pipeline in the same Discord
server. Each gets its own badge catalogue, queue channel, instructors and
panel; nothing is shared unless you share it.

The guild cannot tell them apart on its own — both battalions have the same
`guild_id` — so every request, panel and interaction carries a **unit key**.

```json
"discord": {
  "am2": {
    "name": "2nd Battalion",
    "combat_training_centre": {
      "site_url": "https://am2.example.com",
      "taw_award_url": "https://www.taw.net/",
      "private_threads": true,
      "manager_ids": [],
      "catalogue": "catalogue.json",
      "queue_channel_id": 1111111111111111111,
      "instructor_role_id": [1111111111111111111, 2222222222222222222],
      "assign_role_id": 2222222222222222222,
      "config_role_id": 2222222222222222222,
      "member_role_id": 3333333333333333333
    }
  },
  "am1": {
    "name": "1st Battalion",
    "combat_training_centre": {
      "site_url": "https://am1.example.com",
      "taw_award_url": "https://www.taw.net/",
      "private_threads": true,
      "manager_ids": [],
      "catalogue": "am1.json",
      "queue_channel_id": 4444444444444444444,
      "instructor_role_id": [5555555555555555555],
      "member_role_id": 6666666666666666666
    }
  }
}
```

Settings resolve as **cog defaults → the battalion's CTC settings**.
There is no shared configuration block. Repeat options such as `manager_ids`
or `private_threads` in each battalion that needs them. Only `name`
comes from the parent battalion; `site_url` belongs inside CTC.

`catalogue` is a filename beside the code in `ctc/`. Each unit needs its own,
and `/badge config` only ever edits the one belonging to the unit the session
started in. `ctc/am1.json` ships as a copy of 2nd Battalion's, minus the
`extraTrainers` entries — those name specific people, and each battalion has
its own. The two files diverge from there.

### Which battalion is this?

Resolved in order, stopping at the first that answers:

1. the request thread the interaction is in — the row knows its own unit
2. the queue channel it was run in, or that channel's parent
3. the only configured unit, when there is just one
4. the member's own **staff** roles — instructor, config or assign — if they
   match exactly one unit

Somebody who staffs both battalions matches neither at step 4, so they are
asked to run the command in the right channel rather than being guessed at and
silently filed under the wrong one.

`member_role_id` is deliberately **not** used for routing. It says who may
request, and a division-wide "member" role would match a battalion it has
nothing to do with — silently filing the request under the wrong one. Failing
to route asks the member a question; misrouting is invisible.

Panels resolve without any of that: the button carries its unit in its
custom_id, so a panel can only ever open its own battalion's badges.

### Picking a battalion by hand

Every command except `/badge amend` takes an optional `battalion` option, offered by
autocomplete from the live config — adding a battalion needs no code change.
An explicit choice beats channel, thread and roles.

`/badge amend` has none: it runs inside a request thread, and the request
already names its battalion.

When nothing can work it out — a member with no staff roles, running the
command somewhere neutral — they get a **"Which battalion?"** button instead of
an error, and are one click from the badge picker. That is the normal path for
a plain member who does not use the panel.

### Who may request

Set `member_role_id` (one id or a list) and only holders may raise a request
with that unit — plus its own staff, who can always request. Leave it unset and
requesting is open to everyone, which is how a single-battalion server has
always behaved.

The pinned panel enforces the same check, so it cannot be used to get around
it.

### Upgrading a single-battalion setup

Put each unit's CTC settings under `discord.<unit>.combat_training_centre`.
Move `name` onto the parent battalion; keep `site_url` inside CTC. If migrating an old shared
CTC block with `units`, merge its common options into every unit first, letting
the unit's own values win, then remove `units` and `primary_unit`.
Preserve keys such as `am1` and `am2` so existing requests and panels resolve
to the same battalion. An unmigrated nested block raises a configuration error.

On first start the `unit` column is added and every existing row is filed under
`discord.default_battalion` (or the first configured CTC battalion if unset). Panels pinned before the upgrade keep
working too: their old `ctc:panel:open` id resolves to the primary unit.

To split later, add another battalion's `combat_training_centre` section.
Keep `discord.default_battalion` set to the existing unit key so legacy history
continues to resolve there. This default does not select destinations for other cogs.

### Division staff

`manager_ids` names people who can claim, complete, award, assign, configure
and post panels in that battalion without holding its roles.

```json
"manager_ids": [1111111111111111111]
```

Set it in each battalion's `combat_training_centre` section that they manage.
A bare id, a list, or pasted `<@id>` mentions all work.

They deliberately stay out of routing. Holding no battalion roles means a
loose `/badge request` asks which battalion rather than guessing, which is
right: a manager belongs to none of them. Use the `battalion` option or run the
command in that battalion's channel.

### Links to the website

Set `site_url` to that battalion's site and three places gain links:

- `/badge catalogue` and the pinned panel get **Browse every badge** and
  **Training board**
- every ticket card gets **What this badge covers**, straight to that badge's
  page

It is per unit, so each battalion links to its own site and never the other's.
Blank, and no links appear at all, so a server with no website shows nothing
dead.

Badge pages are `<site_url>/badge/<key with underscores as hyphens>.html`,
matching how the site names its files. Rename a badge and the key stays, so
the link keeps working.

## Commands

| Command | Who | What |
| --- | --- | --- |
| `/badge request` | Everyone | Open the picker |
| `/badge catalogue` | Everyone | Every badge, its levels and availability |
| `/badge queue [mine] [open]` | Instructors | Open request threads |
| `/badge stats` | Instructors | Status counts, load, turnaround |
| `/badge amend` | Instructors + extra trainers | Change what this thread's request needs |
| `/badge config` | Config role | Add, edit or retire badges |
| `/badge panel [catalogue]` | Manage Server | Post the pinnable request button |

`/badge queue` reads the **live threads** in the queue channel, not the
database — a thread that has been archived or deleted is finished, whatever the
database thinks.

## The three kinds of badge

| Kind | Config | Member picks | Instructor records |
| --- | --- | --- | --- |
| Tab | `levels: []` | Nothing | Run / not run |
| Graded | `levels: [...]` | Every level they need run | All passed, or which ones |
| Timed | `levels: [...]`, `timed: true` | Nothing | Exactly one level, by score |

Airborne, Radio and JTAC are Tabs. CQC and Gun Range are timed — the score sets
the level, so nothing is picked up front and exactly **one** level is awarded
per run. Everything else is graded, and a graded badge can clear several levels
in one session because that is several pieces of work rather than one score.

**Variants**: a badge can be run in several forms — Gun Range is Rifle, Pistol,
SMG, Shotgun or HMG. The member requests Gun Range; the instructor says which
was run when recording the result, and the database refuses a completion without
one.

## Hiding what is not ready

`"wip": true` keeps a badge in the catalogue but drops it out of the picker. It
is listed under "In development" instead.

`"wipLevels": ["A", "E"]` does the same for individual levels, so a badge can be
requestable at Basic while its higher levels are still being written:

```
Grenadier B · A, E in development
```

Those levels are not offered in the picker and a timed test cannot award them.
If every level lands in `wipLevels` the badge has nothing left to ask for, so it
drops out of the picker exactly as a fully `wip` badge would.

Existing tickets keep working either way; both flags only affect what can be
newly requested.

## One ticket per badge

Three badges in one submission creates **three** tickets sharing a `group_id`,
because each is claimed by a different instructor and finishes on a different
day. But the levels *within* one badge stay on a single ticket: Grenadier Basic
+ Advanced + Expert is one test session with one instructor.

## Closed threads and keeping open ones alive

A finished request's thread is renamed with a **`CLOSED: `** prefix, so the
channel can be read at a glance without opening anything. The rename happens
whether or not `archive_on_award` is on, and reopening a request takes the
prefix back off.

Names are capped at Discord's 100 characters, so a very long one loses its tail
to make room. Closing twice does not stack the prefix.

Open threads get a silent **"Bump to keep alive (3 day bump)"** every
`bump_days` days, checked at **00:00 UTC**. Each bump replaces the previous
one, so a thread carries exactly one keep-alive line however long it stays
open, and closing a request removes it.
Discord auto-archives an inactive thread, and a request waiting on someone's
availability can easily go quiet for longer than that; any message resets the
timer. The bump carries no mentions, so it keeps threads alive without
notifying anyone, and it skips threads that are already archived — posting into
one would silently unarchive it. Set `daily_bump` to `false` to turn it off.

The spacing is measured from a stamp on the request rather than from a timer,
so it survives a restart. It is also capped by the thread's own auto-archive
window: a channel that archives threads after a day gets a daily bump whatever
`bump_days` says, because a three-day bump would arrive two days too late.

The old bump is deleted only after the new one has posted, so the thread is
never briefly without a message holding the clock open. Posting and instantly
deleting would leave no trace at all, but whether Discord still counts a
deleted message as activity is undocumented, and a silent failure here means
threads quietly archive.

The message id is kept in `bump_message_id`. That column is added to existing
databases on startup — `CREATE TABLE IF NOT EXISTS` leaves a live table alone,
so the schema file only covers a fresh one.

## Setting who is working on a request

**Assign…** on an unclaimed ticket, **Reassign…** on a claimed one, opens a
picker and puts that person's name on it. Assigning unclaimed work claims it in
the same move, so there is no need to claim first and hand over second.

By default anyone who can claim can also assign. Set `assign_role_id` to narrow
it — to Training Specialists, say — and it then excludes everyone else,
instructors included.

The thread records who did it (`X assigned this to Y`, or `X reassigned this
from Y to Z`), so a reassignment is not mistaken for the trainer having picked
it up themselves. The person assigned is added to the thread, which matters on
a private thread they were never part of.

Submitted and cancelled requests cannot be assigned — there is nothing left to
work on. Reopen first.

### Guest TIs

A request has two seats: the TI's and a Guest TI's. Each is claimed on its
own, so a Guest TI can join work a TI already holds, or pick it up first and be
joined later. The card lists both under **Instructors**.

- **Claim as Guest TI** sits next to **Claim** while the Guest TI seat is
  empty. It appears only when `guest_instructor_role_id` is set, and only
  holders of that role (and division staff) can press it. **Claim** still needs
  a real instructor.
- **Assign…** has a second, optional box for the Guest TI. Clearing it takes
  them off. Anyone can be seated there this way, role or not.
- Once seated, a Guest TI works the ticket exactly like its TI: record the
  result, mark it run, submit on taw.net, release, cancel. Either can finish it,
  and the taw.net chase-up pings both.
- **Release** frees the presser's own seat; anyone else releasing frees the TI's
  seat first. The request only goes back to the queue once both are empty.
- Guest TI work counts in `/badge stats`.

On a private thread, give the Guest TI role Manage Threads on the queue channel
(as instructors have) or they will not see cards to claim. Seating someone
through **Assign…** adds them to the thread either way.

## Scheduling a session

**Open Schedule Tool** on a claimed card posts a shared message in the
request's thread and opens the presser's hour lists. Everything after that
happens from the shared message:

- Only the request's own TI, its Guest TI and the trainee take part. Other
  instructors are refused, and hours left by an instructor who has since been
  released or reassigned stop counting.
- Either side can go first: the trainee or the TI can open the tool and mark
  hours before the other has. Whoever goes first is offered every hour still
  to come. The other side is then limited to the hours the first one marked,
  so anything they tick is a time both can do. The first side can add more
  hours at any time.
- **Mark my times** opens a private set of lists, one per day for the next 7
  days, labelled on your own clock. Open a day, tick every hour, and click
  outside the list: the whole day saves at once. Four days fit on a page, with
  a button for the rest.
- A TI's and a Guest TI's hours are pooled.
- The shared message stays short: how many hours each side has marked, and the
  next five times both are free (or the booked time, once there is one). Those
  times are Discord timestamps, so each reader sees their own local time.
- **All times** shows the presser every marked hour, privately, a line per day
  on their own clock.
- Each side is pinged once per request, five minutes after the other's last
  tap: the trainee the first time the instructor has marked hours, the
  instructor the first time the trainee has picked theirs (to book, or to add
  their own hours if the trainee went first). Later changes update the shared
  message without pinging anyone.
- A ping that would ask for something already done is skipped: no ping to the
  trainee if they have already picked hours, none to the instructor if the
  session is already booked.
- **None of these work** pings the other side to add more hours. The trainee
  or the TI (or Guest TI) can press it.
- **Book a time** offers start times where both are free, in the booker's own
  time. Only the request's own TI or Guest TI can book. The booked time goes on
  the card and the shared message, and everyone on the request is pinged about
  an hour before.
- **Set a Time/Date**, on the card and on the shared message, books a time agreed
  without the lists: pick the day (next 25 days), hour and minute on your own
  clock. It books exactly like **Book a time**, with the same rule: only the
  request's own TI or Guest TI, never the trainee or another instructor.
  Booking is always done by a person: nothing is booked automatically.
- While a session is booked and has not started, the thread goes quiet: no
  keep-alive bump and no chase-ups, only the reminder. If Discord archives the
  thread meanwhile, the nightly sweep quietly reopens it. Once the booked time
  has passed, bumps and chase-ups carry on as before.
- Once a time is booked, the shared message and the pings that led up to it
  are deleted, leaving the card's Booked line and one "Booked for" message. A
  rebooking replaces that message.
- Once a time is booked, the card's two scheduling buttons become one:
  **Reschedule**. It offers **Open Schedule Tool** (TI, Guest TI or trainee) or
  **Schedule a new Time/Date** (TI or Guest TI), and either asks for a reason
  first. The reason is posted in the thread with who asked, and pings everyone
  on the request. The schedule tool opens with the hours marked before, minus
  any that have passed. Who goes first is open again: whichever side marks
  hours first after the reschedule is offered every hour, and the other side
  then picks from theirs.
- The current booking stays until a new time is booked, so the thread keeps
  quiet and the reminder holds if a reschedule is never finished. While one is
  under way, each side can be pinged once more about the other's hours.
- **My time zone** changes it. Discord never tells a bot where someone is, so
  each person picks once, the first time they open their hours, and it is
  remembered for every request.

Hours are stored as the Unix time they start, so the two sides line up whatever
their zones, half-hour zones included. Clock changes are handled; the hour a
clock change skips is left out of the list.

On Windows, Python has no built-in time zone list: the bot needs the `tzdata`
package (in `requirements.txt`) installed where the service's Python can see
it, not in a user's own site-packages.

## Editing the catalogue

`ctc/catalogue.json` is the source of truth — the picker, level dropdowns, queue
embeds and catalogue listing all read from it, so they cannot drift.

`/badge config` writes to it and hot-reloads. Edits are validated *before* they
reach disk, and the previous file is restored if a write somehow produced
something unloadable. Rejected: unknown level or category, duplicate key, a Tab
marked timed, a `wipLevels` entry the badge does not have, and more than 25
requestable badges (Discord's select menu limit).

Each badge's editor covers category, levels, levels held back, rename,
variants, extra trainers, timed, and availability.

Renaming keeps the old name in `formerNames` so historic rows still resolve.
Deleting warns how many requests reference the badge and offers "mark in
development" instead, which hides it from the picker without breaking history.

Editing the file by hand also works and is better for bulk changes; restart
afterwards.

### Extra trainers

Not every badge can be run by every instructor. `extraTrainers` names people or
roles pinged for one badge on top of the usual instructor roles:

```json
{ "key": "rotary", "extraTrainers": ["<@189362064995778560>"] }
```

Entries are literal Discord mentions — `<@id>` for a person, `<@&id>` for a
role — so one field covers both. Anything that is not a mention is rejected at
load, as is a list longer than 25.

Set it from **`/badge config` → pick a badge → Trainers**. The picker takes
people and roles in the same menu, and whoever is already set comes back
pre-selected. Picking replaces the whole list; choosing nothing, or the
**Clear** button, empties it. The badge editor shows the current list and the
count on the button, so it is visible without opening the screen.

Hand-editing `catalogue.json` works too, and is better for setting several
badges at once.

Currently set on Fixed Wing and Rotary.

**Extra trainers can work the tickets for their own badges** — claim, complete,
record a result, award, reopen, and `/badge amend` — exactly as an instructor
would. That is scoped to the badges that name them: being the Rotary specialist
grants nothing on a Medical ticket.

They are also added to the request thread when it is created, because on a
private thread permission to claim is no use without being able to see it. This
only works for named *people*: Discord cannot add a role to a thread, so a
role-based extra trainer still needs **Manage Threads** on the queue channel.

`/badge queue` and `/badge stats` remain instructor-only. They are guild-wide
views rather than per-badge, so an extra trainer works from the thread itself.

Panels posted by `/badge panel` are tracked in `ctc_panels`, and any that embed
the catalogue are re-rendered whenever `/badge config` changes it, so a pinned
panel cannot drift from the live list.

Panels are also redrawn once on startup, so a settings change in
`config.json` -- the site links, a battalion's name -- reaches them after a
restart without re-running `/badge panel`.

A panel posted before tracking existed is not in that table and will never
refresh. Adopt it with `/badge panel message_id:<id>`, run in its channel: the
message is rewritten in place and tracked from then on, so the pin survives.
Right-click the panel and Copy Message ID to get the value. A panel that has been deleted is dropped
from tracking the next time a refresh runs. Editing `catalogue.json` by hand is picked up by the startup refresh, so a
restart is enough.

## Tests

```bash
python -m ctc.selftest
```

108 offline checks — catalogue validation, all three badge kinds, variants, the
full request lifecycle, amendments, Guest TIs, scheduling (time zones, clock
changes, who may press what, pings, rescheduling), and that every view fits
Discord's component limits. No Discord connection required.

## Where the code lives

| File | What it holds |
| --- | --- |
| `cogs/ctc.py` | The cog: commands, permissions, posting requests, the ticket card's buttons, keep-alive bumps and chase-ups. |
| `ctc/scheduling.py` | Scheduling, as a mixin the cog inherits: the schedule tool, booking, rescheduling, the reminder. |
| `ctc/__init__.py` | The database layer and the request status machine. |
| `ctc/views.py` | The ticket card and the request, result, amend and assign screens. |
| `ctc/schedule_views.py` | The shared schedule message and the hour lists, time zone, booking and reschedule screens. |
| `ctc/schedule.py` | Time zone and hour-range logic, with no Discord in it. |
| `ctc/catalogue.py`, `ctc/units.py` | Badge catalogues and per-battalion settings. |
| `ctc/config_views.py` | The `/badge config` editor. |
| `ctc/schema.sql` | Tables. Columns added later are also listed in `LATER_COLUMNS` in the cog, which adds them to a live database on startup. |
| `ctc/selftest.py` | The offline checks. |

Helper modules go in `ctc/`, not `cogs/`: the bot loads every file in `cogs/`
as an extension.

## Known limits

- **taw.net is not integrated.** Submitting stays manual: the instructor gets
  a deep link and one button to confirm. Three manual steps become one.
- **The bot does not see the award itself.** The instructor submits on
  taw.net and BATCOM awards it when they can, which happens outside Discord.
  The queue therefore ends at submitted, and a request marked submitted is
  not proof the badge has been granted.
- **No prerequisite or duplicate checking** — the bot cannot see what a member
  already holds on the website.
- **Badge history is not a record.** taw.net remains the source of truth; this
  tracks what needs doing, not what has been earned.
- **In-progress forms are in memory.** A half-finished picker is lost on
  restart; the member runs the command again. Submitted requests are unaffected.

# Clocking in and out

Shifts show who is around right now. There are no quotas, and hours are never used to judge anyone. A shift records only its type, when it started and ended, and its breaks.

## The staff panel

The staff panel lives in #staff-panel. It shows who is on now, grouped by shift type, each with "since" a time, and "☕ on a break" when they are.

Its buttons:

| Button | Does |
|---|---|
| Clock in | Starts your shift. With more than one type, it asks which. |
| Break | Starts a break, or ends the one you're on. |
| Clock out | Ends your shift. |
| My shifts | Your last 4 weeks. |

The panel updates by itself, and a fresh one is posted each day.

## Shift types

| Type | Who gets it |
|---|---|
| Discord Mod | Discord Moderator, Head Moderator |
| In-Game Mod | In-Game Moderator, Head Moderator |
| Dev | Developer, Lead-Developer, Co-Owner |
| Tester | Tester |

The Head can use every type. Clocking in also needs the Clock in power.

## The rules

- **One open shift at a time.** Clocking in as another type switches: the old shift ends and a new one starts.
- **Breaks don't count** toward your time. Clocking out ends a break too.
- **"Still here?" after 2 hours.** Blitzo DMs you to ask. Press **Still here** and the 2 hours start over. With no answer in 15 minutes, your shift ends at the time it asked.
- **Auto clock-out at 6 hours.** A shift still open after 6 hours ends at exactly its 6-hour mark, and you get one DM.
- Leaving the server, or losing your last staff role, ends your open shift.

### When Blitzo clocks you out

At the 6-hour mark, the DM reads "ℹ️ Shift ended · Dev: Your Dev shift ended by itself …, 6 hours after you clocked in …". It has two buttons:

- **That's right:** "Thanks. That shift stays as it is."
- **Fix it:** a form, "Fix my shift", with the real start and end as 24-hour HH:MM, in your time zone. An end before the start means the next day.

A fix is a request to someone who can approve shift fixes: "You asked to fix your Dev shift. @Kim gets the request." Nothing changes until it's approved. You hear back either way: "✅ Shift fixed", or "ℹ️ Shift fix declined" with their reason. A fix nobody decides goes to the Head after 2 days.

## On Duty roles

Each shift type can give a Discord role while you're clocked in, set with `/shift roles`. None is set at first. Clocking in gives the role; clocking out, switching, auto clock-out and leaving take it away.

## /shift

All replies are private. `/shift` works in the team server or in a DM with Blitzo.

| Command | Does | Who |
|---|---|---|
| `/shift in type:Dev` | Clocks in, or switches type. Start typing the type, then pick it. | Clock in |
| `/shift out` | Clocks out: "You're clocked out. That shift was 3h 10m." | anyone on staff |
| `/shift break` | Starts a break, or ends it: "Break over: 15m. Welcome back." | anyone on staff |
| `/shift me` | Your shifts in the last 4 weeks, with each week's total. | anyone on staff |
| `/shift report` | Time per person and type, for each of the last 4 weeks. The Head and Co-Owners see everyone; others see their own branch. | See shift totals |
| `/shift roles type:Dev role:@On Duty` | Sets the On Duty role a type gives. Leave `role` out to clear it. | The Head or the bot admin |
| `/shift panel` | Posts the staff panel fresh in its channel. | The bot admin |

`/shift in` replies: "You're clocked in as Dev." and reminds you that Blitzo asks "Still here?" after 2 hours and clocks you out after 6.

For a role to be given, Blitzo's own role must sit above it.

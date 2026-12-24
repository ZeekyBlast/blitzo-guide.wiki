# Notifications and Privacy

## Where pings go

Pings come as DMs by default. They post in your **private thread** instead when:

- you picked "My private thread" in `/profile notifications`;
- your DMs from the server are closed;
- you already got 5 DMs from Blitzo today, in your time zone;
- you moved that kind of ping to your thread.

A few quieter pings always post in your thread, never as a DM: Unblocked, Approved, and Accepted or Declined (to whoever assigned a task).

### Your private thread

Blitzo makes it under #staff-inbox when you get a staff role, or the first time you use `/profile`. Its first message is "Your Blitzo inbox", with **Set up my profile** and **Notifications**.

> Only you and Blitzo are in this thread. People with Manage Threads can still open it, so Blitzo never posts private details here.

`/profile show` links to it.

## /profile notifications

Chooses where pings go, your quiet hours and what to keep out of your DMs.

- **Who:** anyone on staff.
- **Form** "Notifications":
  - **Where should pings go?** Direct messages, or My private thread.
  - **Quiet hours:** two 24-hour times in your time zone, like `22:00-08:00` (the default).
  - **Post these in my thread, never as a DM:** pick the kinds of ping. They still arrive, just quietly.
- **You see:** "Your notification settings are saved."

The kinds you're most likely to move:

| Kind | Covers |
|---|---|
| A task or crash bug assigned to you | Assigned to you, Changes needed, Released, Reopened, Not needed, Back with you, Brief changed |
| Work is Ready in your discipline | Ready pings |
| A request waiting on you | Reviews, and other requests you decide |
| Someone is blocked on you | Blocked on you |

The list also shows kinds for parts of Blitzo that aren't in use yet. Critical alerts and permission changes can't be moved.

If your DMs were closed and you open them again, pick **Direct messages** again here. Blitzo then tries your DMs again.

## Quiet hours

Pings wait until your quiet hours end, in your time zone. Nothing is lost: they arrive then.

When something you do pings someone in their quiet hours, your reply says so: "It's held for @Kim's quiet hours and arrives 08:00 (in 7 hours)."

Only critical audit alerts to the Head and the bot admin come through during quiet hours.

## The 5-DM daily cap

Blitzo sends you at most 5 DMs a day, counted in your time zone. After that, the day's pings post in your private thread.

## /privacy

Shows what Blitzo keeps about you, and lets you ask for it to be deleted.

- **Who:** anyone, anywhere, even after leaving the team.
- **You see:** "Your data in Blitzo":
  - **What Blitzo keeps:** your profile (time zone, hours, work and ping settings), and counts of your change-log entries, requests, pings, Manager-tier confirmations and lists that send work to you.
  - **What Blitzo never does:** "It never reads chat or tracks who is online. It never shows anyone content from a channel they can't see."
  - **Deleting your data:** the bot admin deletes your profile and settings. In the history, your name becomes "former member" and a number. Work you did for the team stays, because it belongs to the team.
- **Button:** **Ask to delete my data**. The request goes to the bot admin: "Your request went to the bot admin." Your data is deleted once they approve it.

If the game commands know your Roblox account, that link is kept with the game's own data, not in your profile. Deleting your data doesn't remove it yet, so also ask a Dev or higher to end it with `/link remove`.

Pings are kept for 90 days. The change log is kept for the life of the project.

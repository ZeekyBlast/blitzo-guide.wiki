# For Contributors

This page is for Testers, voice actors, artists and anyone else helping the team. It's your whole guide to Blitzo, and you can read it in five minutes.

## What you see, and why

You see the tasks a lead has shared with you. Sharing a task means writing a **Brief** for it: what to make, what "done" means, how to hand it in, and any links you need. The Brief is everything about the task that's shared with you, and it's all you need to do it.

You don't see the rest of the plan: upcoming Feature names, other people's tasks, who is working on what, the dev team's notes, or the dev channels.

That isn't about trust. Work that hasn't been announced stays private until the team announces it. If you never see it, nobody can ask you about it, and no screenshot of yours can give it away. It keeps you out of an awkward spot as much as it keeps the plan safe.

## Get set up

1. `/profile edit`: pick the work you do, like VO, Art or Testing.
2. `/profile timezone`: start typing your city, then pick it. Pings then wait for your night.
3. Optional: `/profile notifications`, if you'd rather get pings in your private thread than in DMs.

More on each in [[Getting Started]].

## Find work

`/next` lists the shared tasks that are Ready in your disciplines, by their Brief title:

> **T-12** · VO · S, about a day · P2, should have
> Hero voice set

Press **Claim** to make it yours. You get the Brief card, titled "✅ Locked in · T-12".

When nothing is Ready, `/next` says one of:

- "Nothing in VO is shared with you yet. You'll get a ping when something is Ready."
- "2 more VO tasks are waiting on other work." (Only the count: they aren't ready for you yet.)

You get a Ready ping when shared work turns Ready for you: at most once a day, and only while you have nothing in progress or in review.

Studio work (Scripting, VFX, Building, UI, Animation and Modeling) isn't offered to contributors. It needs Studio access.

## The Brief card

Top to bottom:

1. **T-12 · Hero voice set**
2. Where it stands, like "ℹ️ Ready: free to take", then its discipline, size and priority.
3. **What to do:** what to make, and anything you must know.
4. **Done when:** the checklist. Whoever reviews your work checks it against these lines.
5. **How to deliver:** the format for your kind of work, when the team has set one. For VO, until a lead changes it: "WAV, 48 kHz, 24-bit, mono, one file per line. Name each file after its line."
6. Link buttons, named after the site they open.
7. Buttons: **Claim** while it's Ready; **Done**, **Deliver**, **Blocked** and **Release** once it's yours.

Once you've handed something in, the card also shows "📦 Delivered 2 times".

The footer says: "This Brief is everything about the task that's shared with you."

Open it again any time with `/task show task:T-12`. `/mine` lists every task you hold.

## Handing in work: Deliver

**Deliver** sends your files to the dev team.

- **Who:** the task's owner, while it's in progress.
- **Where:** the Brief card, and each task in `/mine`.
- **Form** "Deliver work":
  - **Files:** 1 to 10 files, 20 MB in all. A single file can be up to 20 MB.
  - **Note for the dev team** (optional, up to 500 characters): which takes, what changed, anything they should know.
- **You see:** "Delivery 1 is with the dev team: 2 files. Press Done when everything is handed in."

Blitzo copies your files into a private place only the dev team can see. You can deliver as many times as you need; each one gets the next number. Follow the Brief's How to deliver part for the format and names.

Too big? Blitzo names the file and its size. Send smaller files, or split them over two deliveries.

Press **Done** when everything is handed in, on the Brief card or in `/mine`.

- If your kind of work has a reviewer, the task waits for review. You get **Approved**, or **Changes needed** with a note on what to fix. Fix it, then press **Done** again.
- Pressed Done too soon? **Undo** works for 10 minutes.

## When you're stuck

- **Waiting on someone?** Press **Blocked**, say why, and pick the person you're waiting on. They get a ping.
- **Can't finish it?** Press **Release**. The task goes back for someone else to take.
- **A question about the task?** Ask your lead. An assigned task's ping names who gave it to you, and a Changes needed ping names the reviewer.

## Pings you might get

| Ping | What it means |
|---|---|
| 🔔 Work is Ready | Shared work is Ready for you. |
| Assigned to you · T-12 | A lead gave you this task. Accept, or Decline (no reason needed). |
| 📋 Brief changed · T-12 | The Brief of a task you hold changed. The ping carries the new Brief. |
| ⚠️ Changes needed · T-12 | The reviewer's note on what to fix. |
| ✅ Approved · T-12 | It's Done. Thank you. |
| ↩️ Released · T-12 | A lead took it back. You don't need to finish it. |
| ℹ️ Not needed · T-12 | The team doesn't need it any more. You can stop. |
| ↩️ Reopened · T-12 | A lead reopened it, with a note on what still needs doing. |
| ✅ Back with you · T-12 | A Not needed was undone. It's yours again. |
| 🚫 Blocked on you · T-9 | Someone is waiting on you. |

Pings to you use the Brief title. A reviewer's or a lead's note comes through as they wrote it, because it was written to you.

## If you look for something else

These replies aren't mistakes on your part. They're how the team keeps unannounced work private.

| You try | Blitzo says |
|---|---|
| `/task show` on a Feature | "Feature details are for the dev team. Your tasks are in /mine." |
| `/task show` on a task not shared with you | "T-12 isn't shared with you. Ask a lead if you need it." |
| Claim on a task whose Brief was just removed | "T-12 isn't shared with you any more." |
| Blocked, linking a task not shared with you | "T-9 isn't shared with you, so Blitzo can't link it." Pick the person instead, or say what it is in the reason. |

The search in `/task show` suggests only tasks you can reach, by the names you know them by.

## Testers: making tasks

Testers can make tasks with `/task new`, for example for something found while testing.

- Leave **Feature** empty. Testers' tasks are made on their own.
- You see your own tasks under the title you gave them.
- You can change only tasks you made. On a shared task, Blitzo says "This task's Brief is written by the dev team." and names who to ask.

## Your data

`/privacy` shows what Blitzo keeps about you, and lets you ask for it to be deleted. See [[Notifications and Privacy]].

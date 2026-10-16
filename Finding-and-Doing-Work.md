# Finding and Doing Work

The loop is short: `/next`, **Claim**, do the work, **Done**. `/mine` shows what you hold.

Contributors: the same buttons work for you, with a few differences. See [[For Contributors]].

## /next

Shows the top Ready tasks in your disciplines, in the order your lead set, each with **Claim**.

- **Who:** See tasks.
- **Options:** none. Example: `/next`
- **You see:** "Up next", three tasks at a time. Each one reads like:
  `T-12 · SFX · S, about a day · P2, should have`, then its title.
  **Show more (4 left)** shows the next three. The footer says how many are Ready for you in all.

| Size | Means |
|---|---|
| S | about a day |
| M | 2–3 days |

| Priority | Means |
|---|---|
| P1 | must have |
| P2 | should have |
| P3 | could have |

When nothing is Ready, `/next` says so and lists up to 3 tasks coming up, with what each one waits on. You get a ping when something turns Ready.

## Claim

Makes a Ready task yours.

- **Who:** Claim tasks. Studio work also needs Studio access.
- **Where:** `/next`, a task card from `/task show`, or a Feature's post on the dev-board.
- **You see:** "✅ Locked in · T-12", with its done-when lines and **Release**. Developers also get **Open post** when the task's Feature has a post.

If someone claimed it a moment before you: "⚠️ T-12 was just taken by @Sam. Here's what else is Ready."

### The in-progress limit

You can hold 2 tasks in progress at once, unless the team set another number. Claiming past it shows:

> ⚠️ Hold up. You have 2 tasks in progress, and the limit is 2. Finish or release one first.

**Claim anyway** still works. **Cancel** goes back to the list.

## /mine

Shows the tasks you hold, and what is waiting on you.

- **Who:** anyone on staff.
- **Options:** none. Example: `/mine`
- **You see:** "My work".
  - Each task in progress, with **Done**, **Blocked** (or **Unblock**) and **Release**. Tasks waiting for review show "⏳ In review". Three at a time, with a button for the next ones.
  - **Waiting on me:** tasks stuck on you, and requests you can decide, such as reviews, each with **Open**. Or "Nothing needs you right now."

## Done

Finishes a task you hold.

- **Who:** the task's owner, or someone with Assign tasks.
- **Where:** `/mine`, or the task card.
- **You see** one of:
  - "✅ T-12 is Done." when its discipline has no reviewer.
  - "⏳ T-12 is waiting for review. @Kim has been asked." If the reviewer's quiet hours hold the ping, the reply says when it arrives.

A Done task lets the tasks waiting on it turn Ready, and clears any block that points at it.

### Reviews

When a reviewer looks at your task, you get one of these:

- "✅ Approved · T-12": it is Done.
- "⚠️ Changes needed · T-12" with the reviewer's note. The task is back in progress with you. Press **Done** in `/mine` again once it is fixed.

## Undo (10 minutes)

After **Done**, the reply in `/mine` has **Undo**. It puts the task back in progress with you.

- Only the person who pressed Done can undo it.
- It works for 10 minutes, and only while nothing else changed the task.
- If a task that waited on yours has already started, it keeps going, and the reply says so.

After 10 minutes, someone with Mark not needed can **Reopen** the task. If it is waiting for review, its reviewer can send it back with Changes needed.

**Not needed** has the same Undo. See [[Tasks]].

## Blocked

Marks a task you hold as stuck: why, and on what.

- **Who:** the task's owner, or someone with Assign tasks.
- **Where:** `/mine`, or the task card. Only started work can be blocked.
- **Form** "What is it stuck on?":
  - **Why is it stuck?** Required, up to 200 characters. Example: "Waiting for the final script".
  - **A task it waits on:** a ref, like T-9. The block clears by itself when that task is Done.
  - **Or a person it waits on:** they get a ping.
- **You see:** "🚫 T-12 is marked Blocked. @Kim gets a ping."

The task then shows "🚫 Blocked: Waiting for the final script (on T-9)". The person it waits on gets "🚫 Blocked on you · T-12", and sees it under Waiting on me in their `/mine`.

**Unblock** clears it: "✅ T-12 isn't blocked any more."

## Release

Gives a task back to the queue.

- **Who:** the task's owner, or someone with Assign tasks who outranks the owner.
- **You see:** "✅ Released T-12. It's back in the queue."

The task goes back to Ready, or to Backlog if something is missing. Its block goes with it. If a lead released your task, you get "↩️ Released · T-12 … It's back in the queue, so you don't need to finish it."

## Assigned to you

A lead can give you a task directly. You get "Assigned to you · T-12" with **Accept** and **Decline**. The task is already in progress for you.

- **Accept:** "✅ You're on it · T-12". It's in `/mine`. The lead hears.
- **Decline:** no reason needed. The task goes back to the queue. The lead hears.

## Ready pings

> 🔔 Work is Ready. 2 SFX tasks are Ready for you.

You get one when all of these are true:

- you take a discipline, and have nothing in progress or in review;
- something turned Ready, in work you can claim, since your last Ready ping;
- you haven't had one today, in your time zone.

Blitzo checks every 15 minutes, and sends at most one a day. Quiet hours still hold it.

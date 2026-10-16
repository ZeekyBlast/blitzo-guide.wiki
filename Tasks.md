# Tasks

Every task has a ref like T-12, and every Feature one like F-3. Type a ref anywhere Blitzo asks for a task.

## What a task holds

| Part | Rule |
|---|---|
| Title | Up to 80 characters. |
| Done when | 1 to 3 lines. What "finished" means. |
| Discipline | Whose queue it goes to. |
| Size | S (about a day) or M (2–3 days). Bigger than M? Make it two tasks. |
| Priority | P1 must have, P2 should have, P3 could have. |

## Ready and Backlog

A task is **Ready** (free to take) when it has a discipline, 1 to 3 done-when lines and a size, and every task it waits on is Done.

Until then it waits in **Backlog**, and its status says what it needs:

- "ℹ️ Backlog · needs: done-when, size"
- "⏳ Backlog · waiting on T-4"

Blitzo moves it to Ready by itself as soon as the last piece is there. Nobody has to press anything.

## Status

Blitzo always shows where a task stands as an emoji plus words:

| Status | Means |
|---|---|
| ℹ️ Backlog | Something is missing, or it waits on another task. |
| ℹ️ Ready: free to take | Nobody has it, and nothing is missing. |
| ▰ In progress with @Sam | Someone is working on it. |
| 🚫 Blocked: reason | Started, but stuck. |
| ⏳ In review | Done, waiting for its reviewer. |
| ✅ Done | Finished. |
| 🔒 Not needed | Taken off every list. |

## Writing done-when lines

Write each line as a check someone else can tick, one per line. Bullets and numbers you type are dropped.

- "Every line has 2 takes"
- "Each icon reads clearly at 48 px"

Reviewers check finished work against these lines.

## /task new

Makes a task.

- **Who:** Create tasks.
- **Option:** `feature` (optional): the Feature it's part of. Start typing, then pick it.
- **Example:** `/task new feature:F-3`
- **Form** "New task": Title, Done when, Discipline, Size, Priority. Nothing else is forced: a half-filled task waits in Backlog and says what it needs.
- **You see:** the new task's card.

Without See the board, leave `feature` empty.

## /task show

Shows a task or a Feature.

- **Who:** See tasks.
- **Option:** `task`. Start typing its ref or title, then pick it.
- **Example:** `/task show task:T-12`
- **You see** the task card:
  - its title, and the Feature it's part of;
  - its status, discipline, size and priority, and its owner;
  - "📋 Shared with contributors · Brief by @Kim", or "No Brief: contributors can't see this task.";
  - Done when, what it waits on, its notes, and who made it.

The buttons fit you: Edit, Claim, Done, Blocked or Unblock, Release, Not needed, Reopen, Brief and Stop sharing each show only when you can use them.

For a Feature, `/task show` gives its Details (see [[For Leads]]). Without See the board you get the Brief card instead (see [[For Contributors]]).

## /task edit

Changes a task or a Feature.

- **Who:** whoever made the task, its owner, or someone with Edit any task. A Feature: whoever made it, or Edit any task. Without See the board: only tasks you made.
- **Option:** `task`. Example: `/task edit task:T-12`
- **Form** "Change task": the same five parts, filled in. A Feature's form has its name (up to 60 characters) and priority; its open tasks get the new priority too.
- **You see:** the updated card. Saving checks Ready again.

If someone changed the task after you opened the form, your edit isn't saved: "T-12 changed since you opened it, so your edit wasn't saved." Press Edit again to start from what it says now.

## /task assign

Gives a task to someone directly: urgent fixes, specialist work, first tasks.

- **Who:** Assign tasks.
- **Options:** `task` and `to`.
- **Example:** `/task assign task:T-12 to:@Sam`
- **You see:** "T-12 is now @Sam's. They can accept or decline it."

It starts the task for them at once, and they get "Assigned to you · T-12" with Accept and Decline. The rules:

- You can assign only to people below your rank, or to yourself.
- Studio work goes only to someone with Studio access.
- Nobody may have started the task, and it can't be Done.
- For someone without See the board, the task needs a Brief first.

## Not needed

Takes a task off every list.

- **Who:** someone with Mark not needed, on any task that isn't Done. Or whoever made the task, while nobody has started it.
- **Where:** the task card.
- **You see:** "✅ T-12 is marked Not needed." with **Undo** for the next 10 minutes. If someone was working on it, they get a ping, and the reply says so.

Tasks that waited on it are checked for Ready again, and its Feature can finish without it.

## Reopen

Brings a task back.

- **Who:** Mark not needed.
- **Where:** the task card.
- **A Not needed task** comes back at once: "T-12 is back in the queue."
- **A Done task** first asks "What still needs doing?" (required). It goes back to its owner, in progress, and the owner gets "↩️ Reopened · T-12" with your note. If the owner has left the team, it goes back to the queue instead.

A task inside a Not needed Feature can't come back on its own. Reopen the Feature first, from its Details.

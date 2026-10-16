# For Leads

`/plan` works only inside the team server. If you can't find it in Discord's command list, see [[Setup]] ("Letting staff use /plan").

## /plan expand

Makes a Feature and its tasks from a template, with a preview first.

- **Who:** Plan Features.
- **Options:**
  - `template` (required): start typing, then pick it. Each choice shows how many steps it has.
  - `name`: the Feature's name, up to 60 characters. Leave it out to name several at once.
  - `priority`: 1 must have, 2 should have (the default), 3 could have.
- **Example:** `/plan expand template:(pick one) name:Menu icons priority:1`
- **You see:** "Preview · Menu icons": every step, numbered, with its discipline, size and what it waits on. "This makes the Feature and 6 tasks. Nothing is made until you press Create."

In the preview:

- **Change a step, or switch one off:** pick a step to change its discipline, size and done-when lines. Untick **Make this task** to leave it out. What came after it then waits on what it waited on.
- **Create:** "F-3 · Menu icons is made, with 6 tasks. 2 are Ready now." **Expand another** opens the names form again.
- **Cancel:** "Cancelled. Nothing was made."

Task titles are made as "Feature name · step". Editing the template later never changes tasks already made.

### Several Features at once

Leave `name` out. The form "Names, one per line" takes up to 20 names, each up to 60 characters.

- A name typed twice is made once.
- A name that is already a Feature is left out, and the preview says which.
- If the list has a problem, **Fix the list** opens the form again with what you typed.

### The Blank template

**Blank** makes a Feature with no tasks, for work no template fits. Add its tasks from its post's Details, with **Add task**.

## Feature posts and Details

Each Feature gets a post on the dev-board forum. It shows the tasks free to take (each with Claim), in progress, coming up and done, and a status tag. Claim on a post answers privately.

**Details** on the post opens a private card, the same as `/task show task:F-3`:

- Claim beside up to 5 free tasks, then every task with its owner and status.
- **Edit:** its name and priority.
- **Add task:** the new-task form, already part of this Feature.
- **Not needed:** a confirm card first, saying how many open tasks close and who is told. Done tasks stay done. Undo works for 10 minutes.
- **Reopen**, once it is Not needed.

Details needs See the board. A Feature is Done when all its required tasks are Done; optional steps never hold it back.

## /plan queue

Sets the order a discipline's tasks are taken in.

- **Who:** Order queues.
- **Option:** `discipline`. Example: `/plan queue discipline:SFX`
- **You see:** "Queue · SFX": the open tasks in the order people get them, P1 first. Pick a task, then **Top**, **Up**, **Down** or **Bottom**.

A task moves only within its own priority. The card lists the first 20.

## /plan reviewers

Picks who reviews each discipline's work, or switches reviews off.

- **Who:** Set up planning.
- **Options:** `discipline`, `reviewer`, `off`.

| Example | What happens |
|---|---|
| `/plan reviewers` | Shows every discipline and who reviews it, or "no review". |
| `/plan reviewers discipline:Art reviewer:@Kim` | "Art work now goes to @Kim for review." |
| `/plan reviewers discipline:Art off:True` | "Art work no longer needs a review. Done finishes it straight away." |

The reviewer needs Review work and See the board. When the reviewer finished the task themselves, the review goes to the Head.

## Deliveries

Anyone who holds a task can press **Deliver** (on the Brief card or in `/mine`) to hand in files with a note. Blitzo copies the files into a post:

- in the task's Feature post on the dev-board;
- or in #managers, when the task has no Feature.

The post reads "📦 Delivery 2 · T-12 · title", with who sent it, the note, and each file's name and size. The task card and the review request then show "📦 2 deliveries · latest: (link)".

## Reviews: Approve and Changes needed

The reviewer gets a "Request · Review" card: "@Sam finished T-12 · title. Does it meet its done-when lines?", with the lines listed.

- **Approve:** the task is Done. The owner gets "✅ Approved · T-12".
- **Changes needed:** a form asks "What needs to change?" (required, up to 500 characters; "Keep it short and kind."). The task goes back to its owner, in progress, with your note. If the owner has left the team, it goes back to the queue, and your note stays in its notes.

Anyone with Review work can open the reviews they may decide from `/mine`, under Waiting on me. Nobody decides a review of their own task. A review nobody decides in 3 days is marked overdue and goes once to the Head.

## /plan board

Shows the team: who is on what, what is stuck, and who is free.

- **Who:** Assign tasks.
- **You see:** "Team board":
  - **Working:** every started task, oldest claim first, with who has it and since when, whether it is blocked or in review, and "⚠️ no update in 8 days" once a week passes with no change.
  - **Free right now:** people who take a discipline and have nothing started, with how much is Ready for them.

The footer points to `/task assign`.

## Sharing work with contributors

Testers, VAs, contributors and anyone else without See the board see only tasks that have a **Brief**. Writing one is the one step that shares a task.

### Writing a Brief

- **Who:** whoever made the task, or someone with Edit any task. Either way, you need See the board.
- **Where:** open the task with `/task show`, then press **Brief**.

The form "Brief for contributors":

| Field | Limit |
|---|---|
| Title | Required, up to 60 characters. |
| What to do | Required, up to 1,000 characters. |
| Done when, one per line | Up to 10 lines, each up to 150 characters. Starts with the task's own lines. |
| Links, one per line | Up to 5, each starting with http:// or https://. |

The title and What to do start empty, so the dev team's wording is never shared by accident. If a field breaks a limit, the reply names it, like: "Links: 'drive.google' isn't a web link. Start each with https://."

After saving you see the Brief card exactly as contributors will, with "This is what contributors see." and **Stop sharing**. The task card then says "📋 Shared with contributors · Brief by @you".

If a contributor holds the task when you change its Brief, they get "📋 Brief changed · T-12" with the new card.

Tips:

- Don't reuse the task title. Template titles start with the Feature's name. The title field reminds you: "Leave out the Feature's name until it's announced."
- Say what to make in plain words, and put shared folders in Links.
- The done-when lines are what the reviewer checks, so make them testable.

### Stop sharing

Removes the Brief. Contributors can't see the task any more.

- **Who:** the same people who can write it.
- **Where:** the task card, or the reply after saving a Brief.
- **You see:** "T-12's Brief is removed. Contributors can't see it now."

It's refused while a contributor is working on the task: "@Sam is working on this from the Brief. Release it first, then stop sharing."

### /plan delivery

Sets how a discipline's work is delivered: format, naming, sizes. Every Brief in that discipline shows it.

- **Who:** Set up planning.
- **Option:** `discipline`. Example: `/plan delivery discipline:Art`
- **Form** "How to deliver": one field, filled in with the current text, up to 800 characters. For example: "PNG, 1024×1024, transparent background". Saving it empty clears it.
- **You see:** "How to deliver Art work is set. Every Art Brief shows it."

VO starts with "WAV, 48 kHz, 24-bit, mono, one file per line. Name each file after its line." Every other discipline starts empty, and an empty one is left off the Brief card.

### Assigning to a contributor

`/task assign` to someone without See the board needs a Brief first: "T-12 has no Brief, so @Sam can't see it. Press Brief on its card, then assign." They get the Brief card with Accept and Decline.

## The rank rule

You can assign tasks only to people below your rank, and release only their tasks. The Head is exempt.

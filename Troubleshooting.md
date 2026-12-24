# Troubleshooting

Every refusal from Blitzo starts with "⛔ Can't do that" and ends with **Next:**, the step to take. A warning starts with "⚠️ Heads up". This page lists the common ones, shortened. `@Sam` and `T-12` stand for whoever and whatever the message names.

## Access

| Blitzo says | What to do |
|---|---|
| This only works for members of the team server. | Join the team server, then try again. |
| This is for staff only. | Blitzo doesn't see a staff role on you. Ask your lead for yours. |
| Your Co-Owner role is waiting for the Head to confirm it. | A Manager-tier role. Try again once the Head has confirmed. |
| You don't have permission for this (Assign tasks). | You lack the power in brackets. `/perms check` shows yours. Ask your lead if you think you should have it. |
| This only works inside the team server. | `/plan`, `/setup`, `/export` and `/dev` work only there. |
| That command isn't available right now. | Wait a minute for Discord to refresh its command list, then try again. |
| This part of Blitzo is switched off for now. | Try again later. The bot admin can switch it back on. |
| Something went wrong. Error code: A1B2C3 | Try again in a minute. If it keeps happening, send the code to the bot admin. |

**I can't find `/plan` in the command list.** Discord hides it until your roles are allowed in Server Settings → Integrations. See [[Setup]].

## Finding work

| Blitzo says | What to do |
|---|---|
| You haven't picked the work you take yet, so Blitzo can't pick tasks for you. | Pick it with `/profile edit`, then run `/next` again. |
| UI isn't offered to you: it's Studio work, and taking it needs Studio access. | It comes with a level, and the Head decides who has which level. Pick other work, or ask your lead. |
| None of the work you picked is open to you. | Everything you picked is Studio work. Pick other work with `/profile edit`. |
| T-12 is Studio work (UI), and claiming it needs Studio access. | Ask your lead for a task you can take. |
| T-12 was just taken by @Sam. Here's what else is Ready. | Someone was quicker. Pick another. |
| T-12 isn't Ready any more. | It changed since your list. The reply shows what else is Ready. |
| T-12 isn't shared with you any more. | Its Brief was removed. See what else is Ready with `/next`. |
| Hold up. You have 2 tasks in progress, and the limit is 2. | Finish or release one first, or press Claim anyway. |

## Working on a task

| Blitzo says | What to do |
|---|---|
| Blitzo can't find that task any more. It may be marked Not needed. | Look for it with `/task show`. |
| T-12 is marked Not needed, so it can't be changed or given to anyone. | See it with `/task show`. Someone with Mark not needed can Reopen it. |
| Only its owner or someone with Assign tasks can finish T-12. | The same for release, block and unblock. Ask its owner, or your lead. |
| T-12 isn't in progress any more. | Someone else moved it. Check it with `/task show`. |
| T-12 isn't in progress, so it can't be blocked. | Only started work can be blocked. A task waiting on another one waits by itself. |
| A block needs a reason. | Press Blocked again and say why. |
| You can only release tasks of people below your rank, and @Sam isn't. | Ask them to release it, or ask the lead above them. |

## Undo and Reopen

| Blitzo says | What to do |
|---|---|
| Undo has run out (10 minutes). | Someone with Mark not needed can Reopen it from `/task show`. |
| Only @Sam can undo this. | Undo is only for whoever pressed. Ask them, or use Reopen. |
| T-12 changed since then, so Undo can't put it back safely. | See it as it is now with `/task show`. |
| T-12 is already undone. | Nothing else to do. |
| It is waiting for review. Its reviewer can send it back with Changes needed. | Ask the reviewer. |
| F-3 is marked Not needed, so T-12 can't come back on its own. | Someone with Mark not needed reopens F-3 from its Details first. |
| Reopen needs a note, so its owner knows what to fix. | Press Reopen again and say what still needs doing. |

## Making and changing tasks

| Blitzo says | What to do |
|---|---|
| A task needs a title. | Run the form again and give it one. |
| Only its maker, its owner or someone with Edit any task can change T-12. | Ask one of them, or your lead. |
| T-12 changed since you opened it, so your edit wasn't saved. | Press Edit again to start from what it says now. |
| Blitzo can't find a task called "…". | Start typing its ref or title, then pick it from the list. |
| Only someone with Mark not needed can drop T-12 now: @Sam has started it. | Ask your lead to mark it, or ask them to Release it first. |
| T-12 is Done, so there is nothing to drop. | Someone with Mark not needed can Reopen it if it isn't really done. |

## Assigning and reviewing

| Blitzo says | What to do |
|---|---|
| You can only assign tasks to people below your rank. | Ask them to claim it from `/next`, or ask the lead above them. |
| @Sam isn't on the staff team. | Pick someone with a staff role. |
| @Sam doesn't have Studio access, and T-12 is Studio work (UI). | Give it to someone with Studio access, or pick a task that isn't Studio work. |
| T-12 can't be assigned now: @Kim already has it. | Pick a task nobody has started. For a Done task the reason reads "it is Done, closed or parked". |
| T-12 has no Brief, so @Sam can't see it. | Press Brief on its card, then assign. |
| You asked for this, so you can't decide it. | Nobody decides their own request, such as a review of their own task. |
| This was already decided. | Nothing else to do. The card updates. |
| Deciding this needs the "Review work" power, and you don't have it. | `/perms check` shows your powers. |
| @Kim can't review work: they don't have the Review work power. | Pick someone who has it, or ask the Head to give it to their level. |
| @Kim can't see the board, so they can't review others' work. | Pick someone with See the board. |

## Briefs

| Blitzo says | What to do |
|---|---|
| Only whoever made T-12, or someone with Edit any task, can write its Brief. | Ask one of them, or your lead. You also need See the board. |
| Title: it's empty. Say what they're making. | Press Brief again. Each field's problem is named the same way. |
| Links: "drive.google" isn't a web link. Start each with https://. | Press Brief again and fix the link. |
| @Sam is working on this from the Brief. Release it first, then stop sharing. | Release it from `/task show`, or ask them to. |
| T-12 has no Brief. | Nothing to stop sharing. |

## Contributors

| Blitzo says | What it means |
|---|---|
| Feature details are for the dev team. | Your tasks are in `/mine`. |
| T-12 isn't shared with you. Ask a lead if you need it. | That task has no Brief for you. |
| Leave Feature empty. | Make the task without a Feature. |
| This task's Brief is written by the dev team. | You can change only tasks you made. The reply names who to ask. |
| T-9 isn't shared with you, so Blitzo can't link it. | Pick the person it waits on instead, or say what it is in the reason. |

## Planning

| Blitzo says | What to do |
|---|---|
| There's no template called "…". | Start typing, then pick one from the list. |
| There's no discipline called "…". | Start typing, then pick one from the list. |
| The name needs 1 to 60 characters. | Run it again with a shorter name. |
| Priority is 1, 2 or 3. | 1 must have, 2 should have, 3 could have. |
| Line 3 is longer than 60 characters. | Press Fix the list. The form opens with what you typed. |
| Every step is off, so there is nothing to make. | Pick a step from the list, tick Make this task, then press Create again. |
| Every name is already a Feature, so there is nothing to make. | Run `/plan expand` again with new names. |
| This preview has expired, so nothing was made. | Run `/plan expand` again. |
| T-12 can't go higher within P2. | It's already at the top of its priority. |

## Profile

| Blitzo says | What to do |
|---|---|
| That isn't a time zone I know. | Pick one from the list as you type, like America/Los_Angeles. |
| Quiet hours need two 24-hour times, like 22:00-08:00. | Run `/profile notifications` and try again. |
| Hours a week must be a whole number from 0 to 80. | Run `/profile edit` and try again. |

## Setup

| Blitzo says | What to do |
|---|---|
| That's a text channel; this slot needs a forum channel. | Pick another one, or press Create it for me. |
| That channel no longer exists. | Pick another one, or press Create it for me. |
| That role no longer exists, so nothing was saved. | Pick the roles again with `/setup roles`. |
| @Role already gives Tester. A role can give only one level. | Pick other roles, or take that role off the other level first. |
| Someone got one of these roles after your preview, so nothing was saved yet. | Check the list again, then press Save. |
| This preview has expired. | Pick the roles again with `/setup roles`. |

## Shifts

| Blitzo says | What to do |
|---|---|
| You can't clock in: no shift type comes with your level. | Ask the Head which shift types your level should have. |
| You can't clock in as Dev: your level doesn't come with that shift type. | Pick one of yours from Clock in on the staff panel. |
| You're already clocked in as Dev, since 14:00. | Press Clock out on the staff panel when you stop. |
| You aren't clocked in. | Clock in from the staff panel, or with `/shift in`. |
| You aren't clocked in, so there's no shift to pause. | Clock in first, then use Break. |
| Start: "2.30" isn't a time. Use 24-hour HH:MM, like 14:30. | Press Fix it again with the real times. The same goes for End. |
| That shift ends in the future. Put the time it really ended. | Press Fix it again. |
| You can fix only your own shifts that have ended. | See your shifts with `/shift me`. |
| You already asked to fix this shift. It waits for a decision. | You hear back when someone decides. |
| There's no shift type called "…". | Start typing, then pick one from the list. |
| The staff panel's channel isn't set. | The bot admin sets #staff-panel in `/setup channels`, then runs `/shift panel` again. |

## Deliveries

| Blitzo says | What to do |
|---|---|
| T-12 isn't yours to deliver: only its owner can, while it's in progress. | See your work in `/mine`. |
| T-12 isn't in progress, so it can't take a delivery now. | If it was sent back to you, it's in `/mine` again. |
| A delivery needs at least one file. | Press Deliver again and add the files. |
| "take3.wav" is 24.0 MB, and Discord takes up to 20 MB a file. | Send smaller files, or split them over two deliveries. |
| These files add up to 31.5 MB, and one delivery carries up to 20 MB. | Split them over two deliveries. |
| Blitzo has nowhere to hand this in. | Ask your lead to take the files, or ask the bot admin to set #managers. |
| Blitzo couldn't hand this in: Discord didn't accept the files. | Try again in a minute. Nothing was saved. |

## Game commands

`BobsName` and `title` stand for whoever and whatever the message names. Blitzo often shows a Roblox id instead of a name.

| Blitzo says | What to do |
|---|---|
| `@Bob` is not a member Discord knows. | Pick the member from the list Discord shows after `@`, or type their Roblox username without the `@`. |
| @Bob is not linked to a Roblox account yet. | Type their Roblox username instead, or add them with both `who` and `roblox` once. |
| There is no Roblox account called `BobsName`. | Check the spelling, or use their Roblox id. |
| Roblox's name lookup is not answering. | Use their Roblox id, or try again in a minute. |
| 123456 is already linked to @Kim. | One account belongs to one member. Ask a Dev or higher to fix it with `/link`. |
| 123456 has a staff rank in the game, so only a Dev or higher links it to a member. | Ask a Dev to use `/link set`. |
| Dev and up gives out title. | Ask one of the people it names. |
| Only @Kim gives out title. | It's locked to them. Ask them. |
| 123456 is already on title. | Nothing to do. |
| 123456 is on title, but was not added by you. | Game admins take off only the people they added. Ask someone who gives it out. |
| 10 of 10 picks used on title. | Remove one of your picks, or ask someone who gives it out. |
| You can add at most 25 people at once. | Split them over two commands. |
| 123456 is blacklisted from whitelists. | Only a Head Dev or higher can lift it. |
| Only a Manager+ can … | Manager+ means Head Dev and up. Ask one of them. |
| That person has a rank equal to or higher than yours. | Ask someone above them. |
| Roblox allows two ban changes for one account each minute. | Wait a minute and try again. |
| Your Discord account is not linked to a Roblox account, so a message cannot be sent in your name. | Ask a Dev or higher to link you with `/link set`. |
| No servers are reporting. | Nobody is playing, or the servers started before the last game update. |
| Sent, but the server did not answer. | Press Refresh. If the player is still there, try again. |

**I can't find `/whitelist add-all` or `/whitelist clear`.** They're now `/whitelist add whitelist:all` and `/whitelist remove whitelist:all`. If Discord still shows the old ones, restart the Discord app.

## My pings aren't arriving

1. Run `/profile show`. Under Pings it says where they go.
2. If it says your DMs are closed, open DMs from the server in its Privacy Settings, then pick **Direct messages** again in `/profile notifications`.
3. Check your quiet hours and time zone: pings wait until quiet hours end.
4. After 5 DMs in a day, the rest post in your private thread.
5. Some pings always post in your thread. See [[Notifications and Privacy]].

# Powers and Levels

Your **level** comes from a Discord role. The Head maps roles to levels in `/setup roles`. Each level gives **powers**, like Claim tasks.

- Powers add up across every level you have.
- Your rank is your highest level's rank. You can assign or release tasks only for people below your rank.
- The Head holds every work power and outranks everyone. Blitzo knows the Head by Discord account, not by role.

## /perms check

Shows levels and every power, with where each one comes from.

- **Who:** anyone on staff.
- **Option:** `user`. Leave it empty to check yourself.
- **Example:** `/perms check user:@Sam`
- **You see:** "Powers · Sam": their levels and rank, then each power with its source, like "✅ Claim tasks (via Tester)". A Manager-tier role still waiting shows "⏳ Waiting for the Head: Co-Owner".

## The default levels

These are the levels Blitzo starts with.

| Level | Rank | Manager-tier |
|---|---|---|
| Head | 100 | yes |
| Co-Owner | 90 | yes |
| Lead-Developer | 80 | yes |
| Head Moderator | 70 | yes |
| Developer | 60 | no |
| In-Game Moderator | 50 | no |
| Discord Moderator | 40 | no |
| Tester | 30 | no |
| VA | 20 | no |
| Contributor | 10 | no |

Contributor is for artists and other outside help.

### Manager-tier

A Manager-tier role gives no powers until the Head confirms it. When someone gets one from anyone but the Head, the Head gets a request: "@Sam got Co-Owner from @Alex. Confirm?" Until the Head approves, Blitzo tells them "Your Co-Owner role is waiting for the Head to confirm it."

Saving a role mapping in `/setup roles` counts as the Head's confirmation for everyone it lists. Losing the role ends the confirmation, so getting it back needs the Head again.

## Work powers

Leads below means **Co-Owner and Lead-Developer**. The Head holds every work power too.

| Power | Lets you | Default levels |
|---|---|---|
| See tasks | Use `/next` and `/task show` | Leads, Head Moderator, Developer, Tester, VA, Contributor |
| See the board | See every task, Feature, owner and note, and the dev channels | Leads, Developer |
| Create tasks | `/task new`, and Add task on a Feature | Leads, Developer, Tester |
| Claim tasks | Claim a Ready task | Leads, Developer, Tester, VA, Contributor |
| Studio access | Take Studio work: Scripting, VFX, Building, UI, Animation and Modeling | Leads, Developer |
| Assign tasks | `/task assign`, `/plan board`, and Done, Blocked or Release on others' tasks | Leads |
| Edit any task | Edit tasks someone else made or owns, and write any task's Brief | Leads |
| Mark not needed | Not needed and Reopen | Leads |
| Review work | Approve or send back finished tasks | Leads |
| Order queues | `/plan queue` | Leads |
| Plan Features | `/plan expand` | Leads |
| Set up planning | `/plan reviewers` and `/plan delivery` | Leads |

In-Game Moderator and Discord Moderator hold no work powers by default. Anyone on staff can use `/mine`, `/profile`, `/perms`, `/help` and `/privacy`.

## See the board

See the board decides how much of the plan you see.

**With it** (Developer, Co-Owner, Lead-Developer and the Head), you see everything: every task and Feature, who owns what, notes, the dev-board and the other dev channels.

**Without it** (Head Moderator, Tester, VA, Contributor, and any level not given it), Blitzo shows you only:

- tasks you hold;
- tasks you made;
- Ready tasks that have a Brief, in disciplines you take (and that you're allowed to claim).

Each of those shows as its Brief, by its Brief title. Features never show. See [[For Contributors]].

It also sets a few rules:

- Writing a Brief, and Stop sharing, need See the board.
- A reviewer must have See the board.
- `/task assign` to someone without it needs a Brief on the task first.
- Dev channels Blitzo creates are visible only to Blitzo, the Head and the levels with See the board. See [[Setup]].

Pings are built for the person who gets them. Blitzo notes whether each person sees the board whenever it checks their roles. Someone it hasn't checked yet counts as not seeing it, so a ping never says too much.

## Admin powers

These come from who you are, and can't be given to a level.

| Power | Who |
|---|---|
| Edit all permissions | The Head and the bot admin |
| Export data | The Head and the bot admin |
| Run setup | The bot admin |
| Dev tools | The bot admin |
| Handle data requests | The bot admin |
| Choose game admins, and lock whitelists | The Head and the bot admin |

## Shift powers

| Power | Lets you | Default levels |
|---|---|---|
| Clock in | `/shift in` and Clock in on the staff panel | Leads, Head Moderator, Developer, In-Game Moderator, Discord Moderator, Tester |
| See shift totals | `/shift report` | Leads, Head Moderator |
| Approve shift fixes | Approve or deny a shift fix | Leads, Head Moderator |

See [[Shifts]].

## Game commands

The Roblox commands don't use the powers above. They follow your level, and some people get extra rights as a whitelist owner or a game admin. See [[Game Commands]].

## Other powers

`/perms check` also lists powers for parts of Blitzo that aren't in use yet, such as Triage bugs, Request leave and Approve publishes. No command uses them today.

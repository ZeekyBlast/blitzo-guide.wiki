# Setup (Head and bot admin)

Setup works only inside the team server. Any step can be run again later.

| Step | Who |
|---|---|
| `/setup overview` | The Head or the bot admin |
| `/setup channels`, Create it for me, Make it private, Send roles to Head | The bot admin |
| `/setup roles` | The Head |
| `/setup audit`, Re-check | The Head or the bot admin |

## /setup overview

Shows every setup step and what is left.

- **You see:** "Setup", with eight numbered steps:
  1. **Audit:** open findings, and how many are critical.
  2. **Channels** (bot admin): how many of the channels needed now are set.
  3. **Levels and roles** (Head): how many levels have roles.
  4. to 7. Marked 🔒 "comes later".
  8. **Backup and heartbeat** (bot admin): when each last worked.
- **Buttons:** Channels, Roles, Send roles to Head.

**Send roles to Head** pings the Head with "Setup · Your turn", asking for `/setup roles`. It sends at most once a day.

## /setup channels

Picks or creates the channels Blitzo uses.

- **Who:** the bot admin (Run setup).
- **You see:** "Setup · Channels", in two lists. Pick a slot, then pick an existing channel, or press **Create it for me**. The picker offers only the right kind of channel.

| Needed now | Kind | Used for |
|---|---|---|
| #staff-inbox | text | Each member's private thread lives under it. |
| #managers | text | Approvals, audit results and the permission-change log. |
| #bot-log | text | Errors and deploy notes. |
| dev-board | forum | One post per Feature. |

The list also shows #staff-panel, where the staff panel lives (see [[Shifts]]); once it's set, `/shift panel` posts the panel there. The slots #plan, #dev-updates, bugs, decisions, ideas and wip are needed later.

### Who can see them

When Blitzo creates a channel for you:

| Channel | Visible to |
|---|---|
| #managers | The Head, and the roles of the Manager-tier levels outside Moderation |
| #bot-log | The bot admin |
| dev-board, #plan, decisions, ideas, wip | Blitzo, the Head, and the roles of the levels with See the board |
| The rest | Whoever the server lets in |

When the Head saves roles for a Manager-tier level, Blitzo adds those roles to #managers. When the Head saves roles for a level with See the board, Blitzo adds them to every dev channel that is set. Both only ever add. If Discord refuses, the reply says how to add them by hand.

### Picking a dev channel that others can see

If you pick an existing channel for a dev slot and people without See the board can see it, the reply is a warning instead, naming who. For example: "dev-board is now #dev-board, but everyone in the server can see it, and it will hold the roadmap." It carries **Make it private**.

**Make it private** hides the channel from @everyone and lets in Blitzo, the Head and every role with See the board. It never removes a permission someone set. Then it checks again:

- "✅ #dev-board is private now: only Blitzo, the Head and the levels that see the board can see it."
- Or it lists the roles that can still see it, with the fix by hand:
  - a role with its own View Channel allow: remove it in the channel's Permissions;
  - a role with Administrator: turn that off in Server Settings → Roles.

## /setup roles

Maps Discord roles to staff levels.

- **Who:** the Head.
- **You see:** "Setup · Levels and roles": every level and the roles that give it. Pick a level, then pick its roles (up to 10).
- **Preview:** before anything is saved, Blitzo shows who that affects: "These 3 people will become Tester: …". Press **Save** or **Cancel**.

Rules:

- Several roles can share one level. A role can give only one level.
- Saving makes a profile and a private thread for everyone the mapping covers.
- For a Manager-tier level, saving counts as the Head's confirmation for everyone listed. If someone got one of the roles after the preview, Blitzo shows a fresh preview first.
- For a level without See the board, the reply warns when its roles can see a dev channel, with the fix.

## /setup audit

Checks that Blitzo can work in this server.

- **Who:** the Head or the bot admin.
- **You see:** "Server audit", worst problems first. The first few show why they matter, numbered steps, and a line for phones. **Re-check** runs it again in place.

Blitzo also runs the audit every 24 hours. It posts what changed to #managers, and DMs the Head and the bot admin about new critical problems, even during quiet hours. Until the critical ones are fixed, the overview's Audit step shows 🛑.

### What the audit checks

| Problem | How bad |
|---|---|
| Blitzo's role is too low: only the Head's own roles may sit above it | critical |
| Blitzo is missing Administrator | critical |
| The Head is missing: not set, or not in the server | critical |
| The bot admin isn't in the server | warning |
| A channel isn't set | critical for the four needed now, info for the rest |
| A channel Blitzo used was deleted | critical or warning |
| A channel is the wrong kind | critical or warning |
| A dev channel is open to people without See the board | critical when everyone can see it, else warning |
| A staff level has no role | warning |
| A role that gave a level was deleted | warning |
| The nightly backup hasn't run in 26 hours | warning |
| Blitzo's down alarm (the heartbeat monitor) isn't working | warning, or info when none is set |
| Nobody besides the Head has Approve publishes, or Approve leave | warning |
| Someone's DMs are closed, so their pings go to their thread | info |

## Letting staff use /plan

Discord shows `/plan`, `/setup`, `/export` and `/dev` only to server admins at first. To let leads use `/plan`, someone who can manage the server allows their roles for it in **Server Settings → Integrations → Blitzo**. Blitzo still checks each person's powers every time.

## /export

Downloads all of Blitzo's data as JSON and CSV files.

- **Who:** the Head and the bot admin (Export data), inside the team server.
- **You see:** "Export", with the files attached, privately. "Keep these files private: they hold every staff member's profile." History from channels you can't see is left out. Every export is logged.

If the data is too big for one Discord message, the reply says so. Ask the bot admin for last night's backup instead.

## /dev preview

Shows every Blitzo card with sample data.

- **Who:** the bot admin (Dev tools), inside the team server.

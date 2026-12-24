# Getting Started

Blitzo knows you are on the team from your Discord staff role. When you get one, Blitzo makes your profile and a private thread for your pings. Three short steps get you going.

## 1. Pick the work you take

### /profile edit

Picks your disciplines and the hours you can give.

- **Who:** anyone on staff.
- **Options:** none. It opens the form "Edit your profile":
  - **Hours a week you can give:** a whole number from 0 to 80, or leave it empty.
  - **What work do you take?:** pick every discipline you work in.
- **You see:** "Your profile is saved."

Blitzo offers you tasks only from the disciplines you pick. Until you pick some, `/next` asks you to.

| Discipline | Studio work? |
|---|---|
| Design | no |
| Scripting | yes |
| Animation | yes |
| VFX | yes |
| SFX | no |
| UI | yes |
| Building | yes |
| Modeling | yes |
| Art | no |
| Testing | no |
| VO (voice-over) | no |
| Balance | no |
| Ops | no |

Studio work needs the Studio access power, which Developer and up have. If you pick Studio work without it, `/next` says it isn't offered to you.

## 2. Set your time zone

### /profile timezone

Sets your time zone, so pings wait for your night.

- **Who:** anyone on staff.
- **Option:** `zone`. Start typing a city, then pick it from the list. Each choice shows the time there now.
- **Example:** `/profile timezone zone:Europe/London`
- **You see:** "Your time zone is now Europe/London. It's 14:05 there."

Until you set it, Blitzo uses the team default, New York time, and your profile says so.

## 3. Choose where pings go

### /profile notifications

Picks DMs or your private thread, your quiet hours, and which pings stay out of your DMs. The details are on [[Notifications and Privacy]].

By default, pings come as DMs, and quiet hours are 22:00 to 08:00 in your time zone.

## See your profile

### /profile show

Shows your profile.

- **Who:** anyone on staff.
- **You see:** "Your profile": your status, disciplines, hours, time zone, quiet hours, where pings go, what you moved to your thread, and a link to your private thread. Buttons: **Edit profile** and **Notifications**.

## Get help

### /help

Finds the command for what you want to do.

- **Who:** anyone, anywhere, even after leaving the team.
- **You see:** "What do you want to do?" with a list. Pick one, and Blitzo shows the command (tap it to run it) and a tip.

The list: Find and claim work · See my work · Make or look up a task · Plan a Feature (leads) · Fix a mistake on the board · Set up my profile · Set my time zone · Choose where my pings go · See what I can do · See or delete my data · Set up Blitzo (Head and bot admin) · Share work with contributors · Clock in and out · Show my answers to everyone.

### /perms

Shows your levels and every power you hold. See [[Powers and Levels]].

## Who sees the answers

### /visibility

Blitzo's answers are private at first. This switches yours.

- **Who:** anyone on staff, and game admins.
- `/visibility`: shows them to everyone in the channel. The team server has one switch, and DMs and other servers share another. It changes the one for the place you run it in.
- Run it again in the same place to make them private again, everywhere.

Some answers always stay private, like `/privacy` and `/export`. [[Game Commands]] follow the switch in every server, so think about who is in the channel: some cards show ban reasons and linked accounts.

## Where commands work

| Commands | Where |
|---|---|
| `/next`, `/mine`, `/task`, `/profile`, `/perms`, `/shift`, `/visibility`, `/help`, `/privacy`, and the [[Game Commands]] | The team server, DMs, and other servers if you added Blitzo to your own Discord apps |
| `/plan`, `/setup`, `/export`, `/dev` | Inside the team server only |

Next: [[Finding and Doing Work]].

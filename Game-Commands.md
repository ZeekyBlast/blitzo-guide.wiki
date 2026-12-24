# Game Commands

These commands look after the Roblox game from Discord: who is playing, kicks and bans, whitelists and game ranks. A change usually reaches running servers within seconds, and sometimes takes up to two minutes.

## Who can use what

In these commands, your rank follows your level (see [[Powers and Levels]]):

| Level | Rank here | What it adds |
|---|---|---|
| The Head, Co-Owner | Owner | Everything on this page, except the parts only the Head and the bot admin have. |
| Lead-Developer | Head Dev | Blacklist, longer and permanent bans, lifting bans, ranks, whitelist owners, closing and restarting servers. |
| Developer | Dev | Giving out whitelists, fixing links. |
| Head Moderator, In-Game Moderator | Head Moderator, In-Game Moderator | Seeing players and servers, kicks, bans up to 7 days, messages to servers. |
| Tester, VA, Contributor | the same name | Reading the lists: whitelists, ranks and links. |

Each row also has everything in the rows below it. Two groups can do more than their level says:

- **Whitelist owners** add up to 10 people of their own to the whitelist they own. They don't need a staff role.
- **Game admins** have a personal list of whitelists and powers from the Head or the bot admin. See [Game admins](#game-admins).

You can kick, ban or change only people below your own rank. All of these commands need you to be in the team server.

## Naming a person

Most commands have a `who` option. It takes:

| You type | Example |
|---|---|
| A Discord member, once they are linked | `who:@Bob` |
| A Roblox username | `who:BobsName` |
| A Roblox id | `who:123456` |

- After typing `@`, pick the member from Discord's list. If Discord doesn't offer them, use their Roblox username without the `@`.
- For a username made only of digits, put `@` in front: `who:@123456`.

### Linking someone the first time

A member works in `who` only after Blitzo knows their Roblox account. The first time you give someone a whitelist, name both:

`/whitelist add whitelist:title who:@Bob roblox:BobsName`

From then on, `who:@Bob` is enough.

## Players and servers

### /player

Shows one person: where they are, rank, whitelists, earlier bans and their Discord member.

- **Who:** In-Game Moderator and up, and game admins with a power.
- **Option:** `who`. Players who are in a server now come up as you type.
- **Buttons:** Show their server, Ban…, Refresh. Dev and up also get Link to a member, Change link and Unlink. Head Dev and up get Lift ban.

### /server

Shows one running server and who is in it.

- **Who:** the same as `/player`.
- **Option:** `which`: a server, or a player in it. Leave it empty to see the only server, or to choose one.
- **Pick a player**, then **Kick** or **Ban…**. Both are grey for yourself and for anyone at your rank or higher.
- **Message server:** up to 200 characters, shown to everyone in that server in your name. Your Discord account must be linked to a Roblox account.
- **Close server** (Head Dev and up): asks first. Everyone in it is kicked and can join another server.

### /game

Shows the whole game: how many people play, every server, and which servers run an old build.

- **Who:** the same as `/player`.
- **Open a server…** goes to that server's card.
- **Message all servers** works like Message server, in every server at once.
- **Restart old servers…** (Head Dev and up): now, in 5 minutes or in 10 minutes. Only servers on an old build restart, and their players move to a new one. A restart can't be stopped once it has started.

## Bans

### /gameban

Bans a person from the game, and kicks them if they are playing.

- **Who:** In-Game Moderator and up for 7 days at most. Head Dev and up for any length.
- **Options:** `who`, `length` (like `30m`, `12h`, `7d` or `perm`) and `reason`. Only staff see the reason.
- **Example:** `/gameban who:BobsName length:7d reason:spawn killing`
- **You see:** "… is banned for 7d. Case #41."

#managers gets a line with who banned and the case number. It doesn't name the player.

### /gameunban

Lifts a ban. **Who:** Head Dev and up. **Example:** `/gameunban who:BobsName`

### /bans

- `/bans` lists everyone who is banned now, with the time left.
- `/bans who:BobsName` shows one person's bans, now and before.

**Who:** the same as `/player`. Head Dev and up can also lift a ban from here.

## Whitelists

A whitelist lets a person use one special command in the game, like `title`. Dev and up give out most of them. `/whitelist list` shows who gives out each one.

| Command | Does | Who |
|---|---|---|
| `/whitelist add whitelist:title who:@Bob` | Adds a person. | Whoever gives it out, and its owners |
| `/whitelist add whitelist:title who:@Bob, KimsName 123456` | Adds up to 25 people at once. The reply says who wasn't added, and why. | The same |
| `/whitelist add whitelist:all who:@Bob` | Adds them to every whitelist you give out. | The same |
| `/whitelist add whitelist:all who:@Bob except:title, fly` | The same, without the ones you name. | The same |
| `/whitelist remove whitelist:title who:@Bob` | Takes them off. Owners can take off only their own picks. | The same |
| `/whitelist remove whitelist:all who:@Bob` | Takes them off every whitelist you give out. | Head Dev and up |
| `/whitelist list whitelist:title` | Shows who is on it, who owns it and who gives it out. | Anyone with a rank here, its owners, and game admins who give it out |
| `/whitelist check` | Shows your own whitelists and rank. With `who`, someone else's. | Yourself: any member of the team server. Others: anyone with a rank here, and game admins |
| `/whitelist owner-add whitelist:title owner:@Kim` | Makes someone an owner, with 10 picks of their own. Add `roblox` if they aren't linked yet. | Head Dev and up |
| `/whitelist owner-remove whitelist:title owner:@Kim` | Ends that. Their picks go too. | Head Dev and up |

### Locking a whitelist

A lock means only the people you name can give a whitelist out, whatever anyone's rank is.

- **Who:** the Head and the bot admin.
- `/whitelist lock whitelist:title user:@Kim`: from now on only Kim gives out `title`. Run it again to add someone to the lock.
- `/whitelist unlock whitelist:title`: opens it again. Add `user` to take one person off the lock.

People already on the whitelist stay on, and owners keep their picks. A few whitelists have fixed givers, and these commands can't change them.

### /blacklist

Keeps a person off every whitelist at once. Their rank stays, and they can still play.

- **Who:** Head Dev and up.
- `/blacklist add who:BobsName reason:server hopping`
- `/blacklist remove who:BobsName`
- `/blacklist list`

## Game admins

A game admin can use some of these commands without the rank for them. It's meant for people like community managers. They must be in the team server, but don't need a staff role.

### /gameadmin

- **Who:** the Head and the bot admin.
- `/gameadmin user:@Sam` opens Sam's card. **Make game admin** or **Change** opens a form where you tick whitelists and powers. **Remove admin** asks first.
- `/gameadmin` lists every game admin.

| Power | Lets them |
|---|---|
| Kick, and ban up to 7 days | Kick and ban like an In-Game Moderator, so never a moderator or higher. |
| Message servers | Message one server or all of them, once their account is linked. |
| Fix account links | Use `/link set` and `/link remove`, for people below In-Game Moderator. |

- They can take only the people they added off a whitelist.
- A lock comes before their list.
- If you remove them, the people they added stay on.
- Every change is posted in #managers.

## Ranks and links

### /rank

Saves the rank a Roblox account has inside the game. It doesn't change anyone's Discord roles or level.

- `/rank set who:@Bob rank:Tester`: gives a rank below your own. **Who:** Head Dev and up.
- `/rank clear who:@Bob`: takes the saved rank away. **Who:** Head Dev and up.
- `/rank list`: every saved rank. **Who:** staff with a rank here.

### /link

Fixes which Roblox account belongs to a member. The first link is usually made by `/whitelist add`.

- `/link set user:@Bob roblox:BobsName` and `/link remove user:@Bob`. **Who:** Dev and up, for people below their rank.
- `/link list`: every link. **Who:** staff with a rank here, and game admins who fix links.

## What changed in December 2026

| Before | Now |
|---|---|
| `/whitelist add-all` | `/whitelist add whitelist:all` |
| `/whitelist clear` | `/whitelist remove whitelist:all` |
| `user:` and `roblox:` to name a person | `who:` (`/link` and `/whitelist owner-add` keep separate options) |
| `owner:` and `user:` take only a Discord member | They also take the Roblox username or id the member is linked to (not in `/link set`) |
| `/bans player:` | `/bans who:` |

Something refused? See [[Troubleshooting]].

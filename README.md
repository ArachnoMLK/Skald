# Skald

Your Brawlhalla replays, read on your PC: your stats, your habits, the players you met, and a player that shows the match **without starting the game**.

*First released as "Brawlhalla Stats". The skald was the Viking poet who told the fights after the battle.*

Windows 10 and 11. Free and no account. Your replays never leave your computer. Skald asks the official API of Brawlhalla for the public ratings of the players shown, by their account number; nothing else is sent unless you choose to share your matches.

[Download the latest version](https://github.com/ArachnoMLK/Skald/releases/latest)

> The installer is not signed, so Windows may show a blue window: *More info*, then *Run anyway*.

**The whole story**, from the first idea to today, with our mistakes and our sources: [HISTORY.md](HISTORY.md) ([en français](HISTOIRE.md)).

## What it does

- **You**: the legend you play most, win rate, streaks, last session, the legends you beat and the ones that beat you. Your progress week after week.
- **Brawlhalla**: a tab on every profile with what the official API knows: rating and rank with their curve, weapons, legends, damage, KOs, level and guild. Two players can be compared with it.
- **Matches**: every replay, with filters by mode, patch, period, result, legend, map and player.
- **Player**: watch the match with its real maps, skins, effects, sounds and music. Click a KO to jump to it, step frame by frame, change the speed, set effects and music apart. It uses the files of your own game, changed skins included, and has the background options of the game, blur included.
- **Views** over the match, as many at once as you like: damage and names of the attacks, hitboxes, hurtboxes and stun, paths, and a radar with only the shapes. Follow a player or move the camera yourself.
- **Exchanges** beside the match: every attack that hit or missed, combos with their dodge window, team combos, dashes, jumps and dodges. Search in them, click to watch. A team combo has a link to [Combo Codex](https://combocodex.com/), the community site, with its legends and weapons.
- **Video**: turn a match, or a part of it, into an MP4 with exactly what you chose to show: radar, hitboxes, names of the items, camera, slow motion, sounds and music.
- **The match in curves**: damage, hits and actions of each player, a lane with every blow and stock, and exact numbers such as accuracy, damage per hit, dash jumps or time in stun.
- **Legends**: your results with each one, its maps, its opponents.
- **Players**: everyone you met, with you and against you.
- **Community**: look a player up by name, old name, clan or account number, and search inside their matches by player, clan, legend or map: legends, maps, modes, teammates, opponents, hours, attacks and dodges, and how the two of you did together and against each other. See what everybody plays. Under each match, a summary tells how the stocks went and what spoke for each side. Any player also has a card: one picture with their legend and their figures, to paste in a conversation. Two players can be put face to face, with a card of their duel. It holds the matches of the people who chose to share theirs. The players can also be looked up from a phone or any browser, at **[skald.skald-app.workers.dev](https://skald.skald-app.workers.dev)**: free, no account, and it goes on the home screen like an application. Link your phone in *Settings* and it also shows your training between two matches: why you get hit, your goals and your dearest mistakes.
- **Training**, inside your matches: each match lists its mistakes, the hits you took. Click one and it plays beside the same moment with another action, then go on to the next. It also tells why you get hit: an attack that touched nobody, a jump into the blow, a dodge that was read... An action is only blamed when the same scene without it spares you. Every other action is tried with the rules of the game. A profile tells your strengths and weaknesses against the opponents of the same matches, and what changes when you lose, and sets goals for the week. When you lose a stock by falling, the ways back to the stage are tried too, and played beside what happened. From patch 11.00 on.
- **Exercises**: play inside Skald. Take the keys just before a mistake, against the same opponent, who does again what they did; come back to the stage; land a combo; or go on from any moment of a match, in the place of either fighter. Skald shows the actions that work, draws your keys under those of the match, goes frame by frame, and tells how many frames late each action of a combo was. A session of the day brings your five dearest mistakes, and those you master come back a week later. The keys are the ones you chose in Brawlhalla, gamepads work too.
- **Openings**: every time an opponent missed near you while one of your attacks would have touched before they could move. Skald proves it by playing the scene with that attack, and lets you play it yourself.
- **Reads and reactions**: an opponent in front of you dodges, jumps, waits or attacks on wake-up. Catch them after you saw it, or find their habit and go before they do. They can also answer like someone you met. Skald lists what catches every dodge, for each legend and weapon.
- **The sheet of an opponent**: how to beat them. Their habits that clearly stand out from most players, what they hit you with, what works on them, and the legend that works best for you. Yours too, as an opponent would read it.
- **Your place among the players**: who touches first, attacks that touch nobody, openings punished and more, each compared with 1,021 players met in the matches of one person: mostly one level, not all of Brawlhalla.
- **A session at a time**: your wins beside what was to be expected against these opponents, and a word after four losses in a row when they usually cost you more.
- **Your saga of the year**, in December and January: the year told page after page, with cards to turn over and a picture to share.
- **The next rank**, for who shows ratings: points left, matches it takes at your pace, and your place among the ranked players.
- **Combos**: what really follows each attack, for every legend and weapon, at every damage. Skald tries every follow-up with the rules of your own game against an opponent who keeps dodging, plays each combo on screen with what to press and when, up to five attacks long, for each stance of the legend, and counts those you do and those you miss in your matches.
- **Your profile**, for who shares: on a page of its own: any legend, skin, colours, weapon in hand, pose or emote of the game, moving or stopped at the picture you choose; a title to earn, and a background, some of which follow your guild, your rank or your legend. The first 20 to share stay *Founders*.
- **Habits**: where you dodge, in or out (from patch 11.00), which attacks you use, when you play, and a table to cross your data.

The application finds your replays by itself and reads new ones as soon as the game saves them. It speaks English, French, Spanish, Portuguese, German, Italian, Polish, Turkish, Russian, Japanese, Chinese and Arabic, and has eleven themes, one that follows the colours of your legend and one of glass over a map or a picture of yours. The main colour, the corners and the size of the text are yours to choose.

## Which replays can be watched

Stats work for old patches too. The player needs:

- a replay from patch **11.00** or later;
- the files of the Brawlhalla version that recorded it. Yours is found through Steam. Skald keeps what it needs of each version by itself, so that today's replays still play after the next patch: about 340 MB for the first version, much less for the next ones. You can turn this off in *Settings*.

If the player finds KOs that differ from the ones written in the replay, it says so.

## Your files stay yours

The application reads your replays and your own copy of the game on your PC. The game folder and the keys you chose in the game are only read, never changed, and no picture, sound or file of Brawlhalla is in the installer. On the internet, it only reads its updates from this page and the Community page, and the ratings if you ask for them.

This repository holds the installers. The source code is not public.

## Sharing, only if you say yes

The application asks once, at the first start. Nothing is sent before you press *Accept and share*. Then, for each online match, rooms with friends included, it sends its date, map, mode, length and result, and for every player their name, account number, legend, stocks and what they do with the keys. Anyone can look these players up, in Skald or on its [public site](https://skald.skald-app.workers.dev). Search engines are asked not to list the pages of players. In matches older than patch 10.09, which hold no account number, a player is recognised by their name when there is no doubt.

The server also asks the official API of Brawlhalla for the rating of the players of the Community, and keeps it day after day, and for the name of the guild of those who have a profile.

**Ratings** are public data of Brawlhalla, always shown since version 3.14.2: Skald asks the official API of Brawlhalla about the players shown, by their account number. If you also share your matches, the history of a rating comes from the server of Skald.

**Your phone** is a separate choice too. When you link one, this PC sends a summary of your training: the causes of the hits you took, your goals, and, for the last 72 hours, your last 30 mistakes and the 15 dearest with their opponent, each with a film of five seconds. The films are encrypted on this PC, so even the server cannot watch them. They are made after your matches, or while you play if you choose so. The server keeps it encrypted, without the key, which only your PC and your phones hold. *Unlink* deletes it, and it is forgotten after 90 days without news.

**Clicks** are counted once you accept the terms: which pages are opened and which buttons are clicked, as sums by groups (country, rank, how often Skald is used, language, version). No name, no account number and no internet address go with them. *Count clicks* in the settings, or at the bottom of the site, says no.

**Closed with the cross**, Skald stays near the clock to read your matches and prepare the films. A right click on its icon opens its menu, with *Quit*; the settings can turn this off.

Never sent: your replays, your files, offline matches. To watch over its limits, the server also keeps for 90 days how many matches each copy of Skald sent, hour by hour. If you agreed before version 1.5.1, rooms and older matches only leave if you accept again.

In *Settings* you can stop whenever you want: what was already sent stays. Under *My data* you can ask for your identity to be erased: your name and account number leave the servers for good, and the matches stay with a "Hidden player" in your place. If you do not want to appear at all, [open an issue](https://github.com/ArachnoMLK/Skald/issues) with your account number and you will be removed.

## Talk about it

The guild VALHOST has a channel for Skald and a forum for your suggestions on its Discord: [discord.gg/DTDHGbA9he](https://discord.gg/DTDHGbA9he).

## Thanks

- [vgmstream](https://github.com/vgmstream/vgmstream) decodes the sounds (ISC licence).
- [Mediabunny](https://github.com/Vanilagy/mediabunny) writes the videos (MPL 2.0, used unmodified, source at this link).
- [Tauri](https://tauri.app) and [Preact](https://preactjs.com) (MIT licence).
- Fonts: Londrina Solid and Schibsted Grotesk (SIL Open Font License).

## Legal

Unofficial project, not affiliated with or endorsed by Blue Mammoth Games or Ubisoft. Brawlhalla and its characters belong to their owners.

See [LICENSE](LICENSE): free to use, not to resell, modify or republish.

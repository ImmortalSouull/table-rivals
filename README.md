# Table Rivals

**A fan-made Versus mode for Gamble With Your Friends.**  
English | [Русский](README.ru.md) | [Polski](README.pl.md)

> **Fan-made mod.** Not an official update of the game, and not made, endorsed or supported by TENSTACK or the
> developers of Gamble With Your Friends.  
> **Every player needs the mod** (the same version). **The host picks Versus in the game's main menu (or presses F7 in the game).**  
> **Public beta (0.9.2):** tested with 2-4 players over a local network (LAN copies of the game). Playing through the
> game's normal Steam lobby has **not been tested yet** - if you try it, please tell me how it went
> ([issues](https://github.com/ImmortalSouull/table-rivals/issues) or the Nexus Mods comments).

Your friends are no longer your teammates. Everyone starts with the same money, and the only way to get rich is to
win it from each other: duels at the casino's tables, open tables with a stake on a sign, loans, the pawn shop,
side jobs and a debt collector who always comes back.

## Download
[Releases](https://github.com/ImmortalSouull/table-rivals/releases) -> `Table-Rivals-v0.9.2.zip` (also on [Nexus Mods](https://www.nexusmods.com/gamblewithyourfriends/mods/57)).
This repository holds the documentation only; the mod is closed source.

## What's in it
- **Versus mode**: in the game's main menu the host picks **Versus** (right under "Create game"), sets the rules and
  presses "Create Versus game"; Versus starts by itself once the game is up. Or F7 in the game. Everyone gets their own wallet.
- **16 duels, player vs player**: coin flip, higher/lower, blackjack, revolver duel (every pull costs more), liar's dice,
  Texas hold'em, checkers (English or Russian rules), chess (5-minute blitz), and three speed duels: quick draw,
  react (press when the called card turns up) and catch (grab the falling die under the ring),
  **darts** (301: aim every dart - treble 20, a single, the bull or a finish) and **arm wrestling** (press [1] and [2]
  in turn, fast).
  Duels are played at a real casino table: both players step up to it, and the game's own cards, dice, revolver,
  checkers board and chess pieces appear on the felt. **New in 0.8.0:** darts are thrown at a 3D dartboard standing
  on the table (every dart flies to the board and sticks where it landed, the score is on a slate beside it), and arm
  wrestling is two locked arms on a stand on the table with a push meter. The keys 1-5 only pick the move.
- **Challenges**: look at a player, press G, pick a game and a stake. They accept, refuse or raise (x2).
  A few free refusals, then refusing costs a fine.
- **Open tables** with your stake on a sign; **poker for up to 6** at the casino's poker tables.
- **Practice tables**: any duel against a bot for free (easy / normal / tricky), with a one-line rule hint.
- **Roulette and craps friend vs friend (new in 0.9.0)**: challenge someone to a **roulette duel** (they have red, you
  black; zero = nobody wins) or to **street craps** (you shoot, they fade you: 7 / 11 you win, 2 / 3 / 12 you lose,
  else make your point before a 7). Both of you step up to the casino's roulette or craps table, its own wheel spins /
  the game's dice are thrown from your hand, and the winner takes the stake when the ball or the last die stops.
- **House games**: European roulette and craps against the casino, both played on the casino's own tables. Roulette spins the table's own wheel: the ball really lands on your number (0.8.0). **New in 0.8.1:** craps is thrown onto the craps table - the game's own dice fly from your hand, bounce, roll and stop on the numbers you rolled, one throw after another until the line is decided; the table's own boards show the point. Everyone nearby sees the same throw.
- **Bets**: on the game's duck race against the other players, and on your friends' duels (20 seconds to bet).
- **Tournaments**: the host picks a game and an entry fee; the bracket plays itself out, the champion takes the fees.
- **Casino events**: one a day - happy hour, a kind loan shark, double contracts or a jackpot.
- **Loan shark and pawn shop** (L): borrow (the host sets the interest) or pawn items - anyone can buy them back.
- **The collector**: once a debt doubles, he comes to collect: an organ or an item you carry (in your hands or
  pockets); a taken item goes to the pawn shop, so anyone can buy it. Nothing left to give and you
  are **eliminated**: you fly around as a ghost, bet glory on the living and can scare them.
- **Side jobs**: unloading crates, cleaning up, serving drinks to the casino's guests. **Finds** on the floor to sell.
- **Stealing**: knock a rival over with the casino's bat and take 10% of their cash (the host can turn it off).
- **Starting bonus**, one each at random: insurance, lucky charm, pardon, +2 refusals, a **gift** (a game item in your
  hands), **peek** (once, the other's hidden card or dice in a duel) or **reroll** (once, roll your dice again / a new
  open card in higher/lower). Peek and reroll show up as an extra move on your turn.
- **Daily allowance** (double for the poorest), **daily contracts**, **achievements**.
- **How it ends (host picks)**: by default the **richest after 2 days** wins; the host can switch to more days, the
  first to a target, or the last one standing.
- **Camera mode (F8)** for videos. **7 languages**: English, Russian, Polish, German, Spanish, Portuguese (Brazil),
  Chinese (Simplified) - the mod follows the game's language.

## Install
1. Close the game.
2. Unpack the zip and run **install.bat**. It finds the game in Steam and installs BepInEx 5 and the mod.
3. **Every player** installs it (the same version). The mod warns when versions differ.

Uninstall: run **uninstall.bat**.

## Controls
| Key | What it does |
|---|---|
| Main menu -> Versus (host) | the rules (click = next, right click = back), "Create Versus game" |
| F7 (host) | Versus menu in the game: start money, checkers rules, refusals, win condition, days / target, loan interest, allowance, contracts, events, stealing, tournament; Enter = start / stop |
| G at a player | challenge to a duel |
| Y / N / Shift+R | accept / refuse / raise x2 |
| 1-5 | moves in a duel; spectators: bet on a duelist; ghosts: glory bets |
| G at a casino table | practice vs a bot / open your table / sit at someone's table / house games |
| G at the duck race | bet against the other players on the next race |
| L | loan shark, pawn shop, sell finds |
| G at a crate / mess / the bar / a find | side jobs, pick up finds |
| G at a knocked-down player | take 10% of their cash |
| F8 | camera mode |

## Good to know
- The game's own quota still counts: if the shared balance misses it, the run is lost. That's why Versus lasts
  2 days by default (the first quota check is after day 3).
- A player who joins without the mod is not sent anything while Versus is off. Once the host starts Versus,
  everyone needs the mod - a game without it can't understand the mod's messages and drops out of the session.
- **Error reports**: when the mod hits an error, or the game crashed the last time, the mod sends a short report to
  the author (Sentry): the error, the mod's own log lines, game / mod / Unity / BepInEx versions, host or client,
  player count, transport and scene. No player names, no chat, no IP addresses, no Steam ids.
  Turn it off with `send_reports = false` in `BepInEx\config\immortalsouull.tablerivals.cfg`.
- When a newer version is out, the main menu and the Versus page say so. The mod asks GitHub for the version number once
  per start and sends nothing about you; `check_updates = false` in the same file turns it off.
- Problems: send `BepInEx\LogOutput.log` and `BepInEx\TableRivals\session.log`, and say what happened.

## License
Table Rivals is free for personal use, but it is **not open source: all rights reserved**. You may play it, show it
in videos and streams (with the mod's name, author and a link to the official page), and add it to Nexus Mods
Collections. You may not re-upload it, publish forks, translations or modified versions, reuse its code, or sell it
without permission (Discord: `immortal_souul`). Full terms: [LICENSE](LICENSE); bundled third-party components:
[THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt).

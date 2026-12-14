# ❓ RhymeTime — FAQ

---

## 🛠️ Setup & Configuration

**Q: Where are the files stored?**

Under your Streamer.bot base directory:

```
Chat Games/RhymeTime/RT-settings.json                    ← settings and every chat message
Chat Games/RhymeTime/RT-wordbank.json                    ← the three word banks
Chat Games/RhymeTime/UIFramework/uiframework.layout.json ← your layout of the window: theme, renamed or hidden pages and fields
UIFramework/lib/<version>/UIFramework.dll                ← the settings window, downloaded on first open
```

Editing them by hand is never necessary — the settings window writes all of it.

***

**Q: Nothing happens when I type `!Rhyme`.**

The commands ship disabled. Open Streamer.bot's `Commands` tab and enable `!Rhyme` and
`!RhymeBattle`. If they are enabled and still silent, check that the `RhymeTime Game` and
`RhymeTime Battle` actions are enabled too, and that the chosen word bank has words in it.

***

**Q: How do I open the settings window?**

`Actions` → `[RT] - Settings` → right-click the `Test` trigger → `Test Trigger`. Only one window
opens; triggering it again brings the one you have to the front.

***

**Q: What is UIFramework.dll, and why does the window want to download something?**

The settings window is no longer part of the import. It lives in [UIFramework for streamer.bot](https://github.com/aaskjer/UIFramework-Streamer.bot),
one window shared by all of these chat games, so a fix or a new feature there reaches every game at once. The
`[RT] - Settings` action only loads that DLL and hands it the game's settings table.

The first open asks before fetching anything. `Yes` downloads the file from the UIFramework releases, checks it
against the SHA-256 published next to it and puts it in `UIFramework\lib\<version>\` under your Streamer.bot
folder. `No` opens that folder so you can place the file yourself. Later releases are offered in a dialog of their
own: `Yes` takes one, `No` skips it, `Cancel` asks again at the next open, and the dialog says whether
Streamer.bot has to be restarted for it. A `UIFramework\loader.json` under your Streamer.bot folder holding
`{ "autoUpdate": false }` stops the check for every game. If the log says `UIFramework.dll was not found`, open
the window again and answer `Yes`, or put the DLL from the
[releases](https://github.com/aaskjer/UIFramework-Streamer.bot/releases) into that folder by hand.

***

**Q: Can I rearrange the window?**

Yes. The pencil at the bottom left switches to the customise mode: drag a field onto another to reorder it, onto a
page in the rail to move it there, right-click for *Rename*, *Hide* and *Move to page*; pages can be renamed,
reordered, given another icon or hidden the same way. The bar on top picks the accent colour, and *Reset layout*
puts everything back. It all lives in `UIFramework\uiframework.layout.json` next to `RT-settings.json`, so an
update of the game never undoes it. A hidden field keeps its value.

***

**Q: The settings file is damaged. Did I lose everything?**

No. Every save keeps the copy it replaced as `RT-settings.json.bak`. If the file cannot be parsed,
the window sets it aside as `RT-settings.json.broken`, loads the `.bak`, and tells you which of the
two happened. The game itself falls back to the defaults for that round rather than failing, so a
damaged file never leaves chat without an answer. `RT-wordbank.json` is kept the same way: a `.bak`
beside it, a damaged file set aside as `.broken`, and the round plays on the backup or the shipped words.

***

**Q: How do I reset the settings?**

The circular arrow at the bottom left resets every page, the half arrow only the page in front of
you. Both ask first. Neither touches the word banks — those have *Restore defaults* on the Word banks
page, per bank.

***

**Q: I saved but the game still behaves the old way.**

It should not: the game reads the settings fresh on every command, so the next round already runs on
the new values. Nothing needs restarting. The two cooldowns are the exception worth knowing about —
they are written onto the `!Rhyme` command when you save, which is where Streamer.bot reads them.

---

## 🎮 Starting & Ending a Round

**Q: Who may start a round?**

Anyone, unless you say otherwise. Permissions live on the command in Streamer.bot's `Commands` tab —
set a group there and only that group can run `!Rhyme`. `!RhymeBattle` ships restricted to the
`Moderators` group the same way.

***

**Q: Can two people play at once?**

Yes. Every chatter has their own round, with their own word, clock and attempts. Running `!Rhyme`
while your own round is still open gets you *you already have an active round!* and nothing else.

Battles are the opposite: one per platform at a time, for everyone.

***

**Q: How do I stop a round?**

There is no kill command — a round ends when the clock runs out, when the attempts are used up, or
when it is won. Rounds live in memory only, so restarting Streamer.bot clears whatever was running.

***

**Q: Does the game reply when the command is on cooldown?**

Yes, with the two Cooldown messages, and the stake is not taken. Set either cooldown to `0` to turn
it off.

---

## 💬 Commands & Answering

**Q: What are the in-chat commands?**

| Command | Who | What it does |
|---|---|---|
| `!Rhyme` | Everyone | Starts a round at the default bet |
| `!Rhyme 250` | Everyone | Starts one at 250, within the minimum and maximum |
| `!Rhyme all` · `half` · `third` · `quarter` · `random` | Everyone | Stakes a share of what they have |
| *just type in chat* | Everyone | Your answer |
| `!RhymeBattle` | Moderators | Opens a battle paying the battle reward |
| `!RhymeBattle 500` | Moderators | Opens one and stakes 500 of their own |
| `!SetFreeRhyme` · `!EndFreeRhyme` | Moderators | Turns Free mode on or off, with a message to chat |

These are the names as they come in the import; rename them in Streamer.bot's `Commands` tab if you
like. The scripts follow the command, not its name.

***

**Q: How do chatters answer?**

In ordinary chat, no command. Only the **last word** of the message is read, so "hmm maybe DREAM"
answers `DREAM`. A line to finish reads the **whole** message instead.

Punctuation and symbols never get in the way: `dream!`, `(Dream.)` and `dream :)` all answer `DREAM`,
and a line to finish is compared word by word, so double spaces and an apostrophe in the answer you
typed into the word bank make no difference either.

***

**Q: Does every wrong guess cost an attempt?**

No — only guesses that look like an attempt. A guess counts as an attempt when it at least ends with
the same two letters as one of the accepted endings; in a line to finish it is the last word of the
message that has to end like the last word of one of your answers. Anything else in chat is ignored,
so normal conversation does not burn through a round. The attempt limit is on the Game page.

***

**Q: Does the target word itself count as a rhyme?**

No. `DREAM` for `DREAM` is rejected, and it costs an attempt like any other miss.

---

## 🎯 Rhyme Matching

**Q: How does the game decide whether something rhymes?**

In this order:

1. The guess **is the target word** → never counts.
2. The guess **is one of the rhymes you listed** → always counts, dictionary or not.
3. The guess **ends the way the listed rhymes end** → counts if the dictionary agrees it is a word.

***

**Q: Where do the accepted endings come from?**

From the rhymes you listed. The game takes the longest ending enough of them share — at least two
letters — so `BAT, HAT, MAT, FLAT` accepts anything ending in `AT`. A single listed rhyme has
nothing to agree with, so half of it is used, never less than three letters: `DOVE` alone accepts
anything ending in `OVE`.

List two or three rhymes per word and the round behaves predictably. List one and it gets generous.

***

**Q: What is the dictionary check?**

*Check guesses against a dictionary* on the Game page. A guess that merely ends the right way is
looked up at [wordotron.com](https://wordotron.com) before it counts, so `FLAT` wins and `XQAT` does
not. Each word is asked once and the answer is remembered for the session.

It **fails open**: if the lookup is slow or unreachable, the guess is accepted. A dictionary outage
can let a nonsense word through, but it will never reject a correct rhyme. Switch the check off and
anything with the right ending wins.

***

**Q: What is a line to finish?**

A target with spaces in it. *ROSES ARE RED VIOLETS ARE BLUE …* is not a word to rhyme but a line to
complete, and the rhymes you list for it are the full answers. The chatter's whole message has to
match one of them; endings and the dictionary play no part.

---

## 💰 Points, Bets & Payout

**Q: What currency does the game use?**

Whichever one you have. The game looks for them in this order:

| | Where it looks | What it takes |
|---|---|---|
| 1 | **Currency Core** by StreamUP | `currency_ProductSettings` → `pointsVar`, `pointsName` |
| 2 | **LOYALTY POINTS** by tawmae | `tawmae_Settings_LOYALTY POINTS` → `globalVariableName`, `pointsName` |
| 3 | tawmae's older globals | `loyaltyPointsVariable`, `loyaltyPointsName` |
| 4 | The settings window | *Points variable* and *Points name* on the Game page |

The first one that answers wins, and the Streamer.bot log says which it was. Neither product needs
anything configured here; the two fields on the Game page are for a points system of your own — the
variable is the Streamer.bot user variable the stake comes out of, the name fills `{currency}` in
chat.

***

**Q: How is a win calculated?**

```
payout = stake × the multiplier of the bank the word came from
```

Defaults are 1.5× easy, 2× medium and 3× hard, all on the Game page. A lost round costs the stake.

***

**Q: Can I run the game without points?**

Yes. Switch on **Free mode** on the Game page, or put the **default bet** at `0`, and the game is free:
nothing is staked, nothing is paid out, and an amount typed after the command is ignored. The window
shows a *Free game on* pill while the switch is on. `!SetFreeRhyme` and `!EndFreeRhyme` (moderators)
flip the switch from chat and tell chat so; your own actions can listen to `RT: Free Game Start` and
`RT: Free Game End`, or flip it themselves with an Execute C# Method on `StartFreeGame` or `EndFreeGame`.

***

**Q: Can my own actions react to a round or a battle?**

Yes. Every settled round fires a custom trigger (Custom > Chat Game > RhymeTime): `RT: Round Won`,
`RT: Round Lost` or `RT: Round Timeout`, and `RT: Round Settled` every time, with `roundOutcome`,
`roundUser`, `roundWord`, `roundGuess`, `roundBet`, `roundAmount`, `roundNewPoints` and more as
arguments. A battle fires `RT: Battle Won` or `RT: Battle Timeout` and `RT: Battle Settled`, with
`battleWinner`, `battleWord`, `battleReward` and the rest. `GetLastRoundResult` and `GetLastBattleResult`,
run with an Execute C# Method sub-action on the game or battle action, hand the same arguments to any
other action.

***

**Q: What can a chatter type as a bet?**

A number, or `all`, `half`, `third`, `quarter`, `random` — each a share of what they actually have.
A bet below the minimum, above the maximum, above their balance, or not a number at all is refused
with the matching reason and no round starts. Set the minimum or maximum to `0` to turn that limit
off.

***

**Q: When is the stake taken?**

On a loss, not at the start. A won round adds the payout, a lost one subtracts the stake, and a
round that never starts — refused bet, cooldown, blocked user — costs nothing.

---

## ⚔️ Battles

**Q: What is a battle?**

One word for the whole chat. A moderator runs `!RhymeBattle`, everyone answers in chat, and the
first valid rhyme takes the prize and closes the battle. Nobody but the moderator stakes anything,
and losing costs nothing.

***

**Q: What does a battle pay?**

The **battle reward** on the Battle page (500 by default). `!RhymeBattle 500` instead stakes 500 of
the moderator's own points, and the winner takes that — the minimum and maximum bet from the Game
page apply to it. A battle nobody wins hands a staked amount straight back to the moderator who put
it up.

With the default bet above `0`, a bare `!RhymeBattle` stakes the default bet rather than paying the
reward.

***

**Q: Can two battles run at once?**

One per platform. Twitch, YouTube and Kick each have their own, so a battle on Twitch does not block
one on YouTube. A second `!RhymeBattle` on the same platform gets *a battle is already in progress*.

***

**Q: How long is the answer window?**

The same *Seconds to answer* as a normal round, and the word comes from the same banks and
difficulty.

---

## 📚 Word Banks

**Q: Where do the words come from?**

`RT-wordbank.json`, edited on the **Word banks** page. Three banks — easy, medium and hard — each a
list of targets with their rhymes beside them, separated by commas. The picker chooses which bank
you are editing; all three save together.

***

**Q: How many rhymes should I list?**

Two or three. They are examples the game learns the accepted ending from, not the whole answer, so
one rhyme on its own makes the round generous and five near-identical ones make it strict.

***

**Q: A row is in the bank but never comes up.**

A row only reaches the game once it has a target **and** at least one rhyme. The pill above the
table counts the usable rows, so compare it with what you see.

***

**Q: Which bank does a round draw from?**

*Difficulty* on the Game page. `Random` picks one of the three that actually has usable words in it.
If the chosen bank is empty the round does not start and chat gets the *Empty word bank* message.

***

**Q: Can I get the shipped words back?**

*Restore this bank* on the Word banks page, per bank — the other two are left alone, and nothing is
written until you save. Resetting the settings does not touch the word banks.

---

## 👥 Access & Cooldowns

**Q: How do I keep someone out of the game?**

The **Access** page. A name on the blocked list is ignored when they run the command, with no reply
in chat, and so is everyone in a blocked Streamer.bot group (`Settings` → `Groups`). A group that
does not exist is skipped and logged rather than failing the round. It holds for a battle as well:
a blocked chatter who types the winning rhyme does not win it.

***

**Q: Why are permissions not in the settings window?**

Because Streamer.bot already has them, per command, with groups and users. Everything the game does
hangs off `!Rhyme` and `!RhymeBattle`, so restricting those is the one place that cannot be
contradicted.

***

**Q: Which cooldown applies to what?**

Both sit on the Game page and both belong to `!Rhyme`: one for the whole chat, one per chatter. The
window writes them onto the command when you save. `!RhymeBattle` keeps its own cooldowns in
Streamer.bot.

---

## 💬 Messages

**Q: Can I change what the game says?**

All 19 lines, on the **Messages** page, grouped into Round, Battle, Bets and Cooldown. The preview
under the box shows how the line will read in chat, and the chips insert the placeholders that line
accepts. A placeholder a message does not accept is left as text.

***

**Q: What are the four Bets reasons for?**

*Bet refused* is the frame; the four reasons fill its `{reason}` depending on what was wrong —
not a number, cannot afford it, under the minimum, over the maximum. Rewriting the frame keeps all
four.

***

**Q: How do I stop the examples after a lost round?**

Empty *Examples after a loss*. An empty message posts nothing.

***

**Q: Why does `/me` do nothing on YouTube and Kick?**

They have no `/me`. The toggle is Twitch only, as the pill beside it says; elsewhere the message
goes out as plain chat. The bot account and `/me` apply separately to the game's messages and to the
cooldown replies.

---

## 📺 OBS Overlay

**Q: What is the overlay?**

A browser source that puts the round on stream: the word with its ending picked out, the countdown,
the attempts left, and then the rhyme that won it and what it paid. It ships inside the import —
the **Overlay** page writes the page out for you, and it talks to Streamer.bot's own WebSocket
server, so there is nothing else to install.

***

**Q: How do I add it to OBS?**

Switch *Send rounds to the overlay* on, then switch Streamer.bot's WebSocket server on under
`Servers/Clients` → `WebSocket Server` with *Auto Start* ticked. Then press **Set the overlay up in
OBS**: it creates the scene and puts a browser source in it the size of your canvas, pointed at the
overlay. OBS has to be connected in Streamer.bot under `Stream Apps` ▸ `OBS Studio`.

By hand: press *Copy URL*, add a **Browser** source in OBS, untick *Local file*, paste the URL and
set it to 1920 × 1080. *Try the demo* plays sample rounds in your browser so you can place the
source before anyone plays, and **Show a sample round** plays one on the overlay already in OBS. The *Overlay on* /
*Overlay off* pill in the window's header says whether real rounds reach it.

***

**Q: The OBS button says a source of that name already exists.**

Source names are global in OBS, not per scene, so a name that is taken anywhere is left alone rather
than overwritten. Either rename *Source* on the Overlay page and press the button again, or point
the browser source you already have at the URL from *Copy URL*.

***

**Q: The overlay stays empty.**

In order: *Send rounds to the overlay* is off; Streamer.bot's WebSocket server is off or on another
port than the one on the Overlay page; its authentication is on and the URL has no `&password=`.
Add `&debug=1` to the URL and the overlay says which of those it is in the corner.

***

**Q: Two chatters are playing — which round does the card show?**

The newest one. Each chatter has their own round, but there is one card, so a round that starts
takes it from the one before, and a battle takes it from a single-player round that is still
running. The round that lost the card still finishes normally in chat.

***

**Q: Can I move it or restyle it?**

The Overlay page does most of it: *Place*, *Size %*, the four switches for what the card shows, and
the four colours. Those travel with the round, so a change shows up the next time somebody plays —
OBS needs nothing done to it. Anything else goes in the Browser source's own *Custom CSS*, which is
read after those settings and wins: `--rt-width`, `--rt-edge` and `--rt-radius` are the ones worth
knowing. `&lang=de` switches the few words the card says itself. Nothing on the card is fetched from
the internet, fonts included.

---

## 🌐 Multi-Platform

**Q: Which platforms play?**

Twitch, YouTube and Kick, always. There is no platform selection — if you want the game off a
platform, restrict the commands in Streamer.bot.

***

**Q: Are points shared between platforms?**

No. Points are Streamer.bot user variables, and those are per platform. A viewer on Twitch and the
same person on YouTube are two players with two balances.

***

**Q: Does the answer go back to the right chat?**

Yes. The platform is read from the event, and the reply goes to the chat the command came from.

---

## 🔔 Update Notifications

**Q: How do I know when there is a new version?**

Opening the settings window asks GitHub for the latest release in the background. If there is a
newer one, a pill appears in the header and a click opens the releases page. The check never holds
the window shut — if GitHub is slow or unreachable, the pill simply does not appear.

***

**Q: Does updating lose my settings?**

No. `RT-settings.json` and `RT-wordbank.json` are yours and stay where they are; the import replaces
the actions, not the files. A setting a new version adds arrives at its default.

---

# Is RhymeTime an AI Slop?

Partially, yes. This script grew out of input from the Streamer.bot community with AI along for the ride.
But i put a lot of heart and time into it, with the goal of building a chat game that is robust, fair and easy to use for everyone.
I understand that people, especially IT savvy people, will dislike the project because of the use of AI, and i absolutely understand and support their point of view.
Still, i had a lot of fun making it, as with all my other projects — i used it to "learn" coding and put AI to something worthwhile.

AI can create bugs, and i am not a developer in classical terms. But i spend a reasonable amount of time fixing any bug that turns up while testing.
If you still find bugs or have something to say, please let me hear it :)

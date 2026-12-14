# Changelog

Releases are in the [release notes](https://github.com/aaskjer/RhymeTime/releases).
The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [2.4.3] - 2026-12-14

### Changed

- The settings action is 1.0.0, the host block UIFramework 3.0.1's. The window offers UIFramework 3.0.1 on its next
  open. Nothing in your settings changes.
- **The window's layout file has moved.** `uiframework.layout.json`, which keeps the theme and your layout of the
  window, lies in the folder `UIFramework` next to `RT-settings.json` now. The window moves it there by itself.
- **An update straight from a version before v2.0.0** starts the window dark: `DarkMode` in the old settings file is
  no longer taken over. The button at the bottom left picks the theme; the settings themselves are read as before.

## [2.4.2] - 2026-11-15

### Added

- **aaskjer on Twitch** is back among the links of the About page.
- **The window in French and Brazilian Portuguese.** Beside English, German and Spanish, the window's language
  (the pencil, then *Language*) now offers French and Brazilian Portuguese. Buttons, dialogs, pages and the
  settings these chat games share follow the language you pick; RhymeTime's own settings and messages read in
  English, or in German.

### Changed

- **A line to finish no longer loses a round to ordinary chat.** Every message from the player used to count as a
  failed attempt, so three lines of talk ended the round. A message counts now when its last word ends like the
  last word of one of your answers, the same two letters a word needs.
- **One listed rhyme gives a longer ending.** Half of the word, but never less than three letters: `DOVE` on its
  own accepts anything ending in `OVE` instead of in `VE`, which used to let `HAVE`, `GIVE` and `MOVE` win.
- **The attempt limit of a running round is the one it started with.** Changing it in the settings mid-round takes
  effect with the next round, so the dots on the overlay and the limit always agree.

- **The update question says when Streamer.bot needs a restart.** A newer UIFramework can be used at once only
  while none is running in your Streamer.bot; otherwise it takes effect after a restart. The dialog now says which
  of the two it is, and after such a download a note says it again: restart when it suits you, everything goes on
  as before until then.
- **Closing the update question means "not now".** *Yes* takes the new UIFramework, *No* skips that version, and
  *Cancel*, the X and Esc ask again at the next open. Closing the dialog used to skip the version for good.
- **A skipped version is skipped in every game.** It is kept once, in `UIFramework\loader.json` beside
  Streamer.bot, and so is `"autoUpdate": false`. What a game's `uiframework.layout.json` holds is still read.
- The settings action is 0.3.2, the host block UIFramework 2.0.0's, and the next open of the window offers
  UIFramework 2.0.0. Nothing in your settings changes.

### Fixed

- **A rhyme with a `!` behind it counts.** Punctuation and symbols are dropped from a guess, on both sides of
  every comparison: `dream!`, `(Dream.)` and `dream :)` all answer `DREAM`. They used to miss the word and not
  even count as an attempt, so the chatter saw nothing happen at all.
- **A line to finish is compared word by word.** Double spaces in what was typed, and an apostrophe or a comma in
  the answer you wrote into the word bank, used to make the right answer unreachable.
- **A free round needs no points.** A chatter whose points variable does not exist yet was turned away with
  nothing in chat to say why, even when nothing was at stake. A free round no longer asks for a balance at all,
  and a chatter who has never earned any counts as 0 in a game with stakes.
- **A balance that cannot be read is left alone.** Winning, losing, a battle's stake and its refund worked from 0
  when Streamer.bot could not hand over the current balance, which wrote that 0 back and wiped what the chatter
  had. Nothing is written now, and the log says what was not paid.
- **A round pays out to the chatter it belongs to.** Every chat line is handled on a thread of its own in one
  shared instance, so a round that was settling could take its name, its id or its settings from whatever line
  arrived meanwhile. A round and a battle now carry their player, platform and settings with them.
- **The block list holds in a battle.** Somebody who may not play could still type the winning rhyme and be paid
  the prize.
- **A battle that times out reports the stake going back.** `battlePreviousPoints`, `battleNewPoints` and the log
  line showed zeroes for the moderator who got their stake returned.
- **The dictionary check is no longer switched off by TLS.** Where something pinned Streamer.bot to an older TLS,
  the lookup at wordotron.com failed and every guess with the right ending passed unchecked.
- **The word bank is written beside the file and swapped in**, the replaced file kept as `.bak`, so a write cut
  short cannot leave half a word bank behind.
- **Seconds to answer and how long the result shows keep the window's limits** when the file was edited by hand;
  a hand-written number used to be able to stop a round from starting at all.
- **The overlay stops waiting for an answer that never comes** (five seconds), so a dropped reply no longer
  leaves it without the round it should pick up after a reload.
- **A message whose platform cannot be told is not played.** It used to leave a round nothing could answer and a
  state under a name no overlay asks for.
- **A download GitHub does not deliver is tried three times** before the settings action gives up, also one that
  breaks off halfway.
- **No answer from the game shows as no answer.** A Try button said "done" and a table showed as empty when the
  game action did not answer.
- **A late answer is not taken for the next one.** Every request to the game has a variable of its own.
- **Saving leaves no moment without settings.** A round that started while the window swapped the new
  `RT-settings.json` in was played on the defaults; the game now waits for the file. With only
  `RT-settings.json.bak` left, the window reads it as the game does, where it showed the defaults and its first
  save wrote them over your settings.
- **Reset all keeps the word bank rows you have not saved yet.** The word banks are not reset, as the question
  says, but rows typed and not saved were thrown away without a word.
- **The questions after the check before saving stay with the window.** When you went to another window while
  the game checked, *Check your settings* belonged to none: the settings window could be closed under it and not
  opened again until it was answered.
- **The Log page's folder button opens `Chat Games\Logs` beside Streamer.bot**, also after the window's Export or
  Import, which used to make it create an empty folder elsewhere. Rounds settled in the same second show newest
  first.
- **The update notice names only a UIFramework the window would offer.** A version skipped with *No*, or any
  while `"autoUpdate": false`, was named in chat at every start.
- **A UIFramework another game installed for a newer settings action is left alone.** This game's update notice
  loaded it as Streamer.bot started, and the settings window then would not open; the notice now loads the newest
  one that fits. A damaged `UIFramework.dll` is passed over and set aside, so its version is offered again.

## [2.4.1] - 2026-11-12

### Fixed

- **The settings action passes over a UIFramework it is too old for.** Every game in a Streamer.bot shares the
  installed UIFramework.dll. Should a later one need a newer settings action than this game's, the action now
  leaves that file alone and opens the window with an older one that fits, with a line in the log; it used to
  load whatever was newest. (Settings action 0.2.1.)
- **The update notice works with a UIFramework.dll you put in by hand.** A file saved from the browser carries
  Windows' "downloaded from the internet" mark, and the game did not load it: the notice at Streamer.bot's start
  never came. A file damaged since its download is no longer loaded for it.

### Changed

- The host block is UIFramework 1.8.4's. Nothing in your settings changes.

## [2.4.0] - 2026-11-08

### Added

- **Tells you about updates.** Once per Streamer.bot start, about 20 seconds in, one notice names new releases of
  this game, of the other UIFramework games and of UIFramework: in every chat whose broadcaster account is
  connected (Twitch, YouTube, Kick), or as a Windows notification while none is. The links are in Streamer.bot's
  log. *Tell me about updates* on the About page turns it off for this game. The game action is precompiled on
  application start, so the notice starts with Streamer.bot.
- The host block is UIFramework 1.4.0's; the settings window offers the newest UIFramework on its next open.

## [2.3.0] - 2026-11-07

### Added

- **A Log page.** The game and the battle write a log file per day, `Chat Games\Logs\RT-log-yyyy-MM-dd.txt`: every
  settled round and battle (win, loss, timeout) with the word, the guess, the bet and the points that moved. The
  settings window's new Log page reads it, with filters by result, platform and day; *Write a log file per day* on that
  page turns it off.
- **A tour of the settings window.** The first time the window opens, a short tour rings one part after the other
  (the pages, saving, the customise mode) and says what it does; the **?** at the top right shows it again.
- **UIFramework 1.0.0.** Problems the window finds sit behind a red **i** in its header instead of on the About or
  Log page, and *How to play*, *Log* and *About* sit together at the foot of the page list. The settings action
  offers the new framework on its next open.

### Changed
- **The settings action is UIFramework's stub 0.2.0.** When the game action hangs, the settings window waits 30
  seconds for its answer, then carries on and can be closed; before, it waited for good. A game that has not
  described itself for a minute no longer locks the settings until Streamer.bot restarts: the next run opens the
  window.
- The host block is UIFramework's current one (1.0.0). It names every type in full, so it no longer depends on the
  action's `using` lines, and it can declare a tour of the window. Nothing changes in the window.

## [2.2.0] - 2026-11-07

### Added
- **Custom triggers.** Every settled round fires `RT: Round Won`, `RT: Round Lost` or `RT: Round Timeout`, and
  `RT: Round Settled` every time (Custom > Chat Game > RhymeTime), with the round as arguments: `roundOutcome`,
  `roundUser`, `roundUserId`, `roundPlatform`, `roundWord`, `roundGuess`, `roundDifficulty`, `roundBet`,
  `roundAmount`, `roundAttempts`, `roundPreviousPoints`, `roundNewPoints`, `roundCurrency`, `roundFree`. A battle
  fires `RT: Battle Won` or `RT: Battle Timeout` and `RT: Battle Settled`, with `battleOutcome`, `battleWinner`,
  `battleWinnerId`, `battlePlatform`, `battleWord`, `battleGuess`, `battleDifficulty`, `battleStake`,
  `battleReward`, `battleStarter`, `battleStarterId`, `battlePreviousPoints`, `battleNewPoints`,
  `battleCurrency`. `GetLastRoundResult` (RhymeTime Game) and `GetLastBattleResult` (RhymeTime Battle), run
  with an Execute C# Method sub-action, hand the same arguments to any other action.
- **Free mode, and from chat.** A *Free mode* switch on the Game page (a default bet of 0 is free as before);
  `!SetFreeRhyme` turns it on and `!EndFreeRhyme` turns it off (moderators; two new commands in the import,
  disabled until you enable them). The switch is written into the settings file, so the window's pill shows it,
  and chat gets the new Started and Ended messages (Messages page, Free mode). An action of your own can do the
  same with an Execute C# Method on `StartFreeGame` or `EndFreeGame`. `RT: Free Game Start` and
  `RT: Free Game End` fire with it.
- **Show a sample round.** A new button beside *Set the overlay up in OBS* plays one made-up round on every overlay
  that is open, the one in OBS included, in the look saved on the Overlay page, so you can see where the card sits
  without anybody playing. It waits while a real round or battle is on the overlay. *Try the demo* still opens the
  overlay in your browser with sample rounds; the overlay buttons now sit in two rows.
- **An Overlay pill in the window's header** says whether rounds reach the OBS overlay (*Overlay on* / *Overlay
  off*), like the Free game pill.

### Changed
- **The word banks are a table.** One line per word, edited where it stands, with a search box above; Delete
  removes the picked rows.
- The host block in `RhymeTime Game` and `RhymeTime Battle` is UIFramework's current one (0.9.11). Nothing changes
  in the window; it needs UIFramework 0.9.11 or newer, which the settings action fetches.

## [2.1.0] - 2026-11-07

### Changed
- **The settings action is UIFramework's generic stub.** `[RT] - Settings` carries no layout and no game code any
  more: `RhymeTime Game` declares its window (pages, the `!Rhyme` cooldowns, help and about) beside its settings
  table and answers the window itself (the Overlay page's buttons, the check before saving). Needs UIFramework
  0.9.3 or newer, which the stub fetches; the overlay URL reaches the clipboard through the window.
- **German.** With the window's language set to `de` (the pencil, then *Sprache*), every setting, section, page
  and message of the window reads in German. The help and about pages stay English.

## [2.0.0] - 2026-11-01

The settings window moved into [UIFramework for streamer.bot](https://github.com/aaskjer/UIFramework-Streamer.bot),
one window shared by all of these chat games. The game and the battle play exactly as before; what changed is how
the settings are shown and stored.

### Changed

- **One DLL, downloaded on first open.** `[RT] - Settings` is now a small stub. The first time you open the window
  it asks whether to download `UIFramework.dll` from GitHub (about 190 KB, checked against its published SHA-256)
  or to show the folder it belongs in, `UIFramework\lib\<version>\` next to Streamer.bot. Nothing is fetched
  without that click. When a newer UIFramework is published, opening the window offers it once: *Yes* downloads,
  *No* asks again next time, *Cancel* skips that version.
- **The window is built from the game's own settings table.** The game declares every setting once and answers the
  window's `uiframework.describe` request with it, so the window and the game can never disagree about a key, a
  default or a range again.
- **The word banks are edited in place.** All three sit on the Word banks page, each with *Add row* and *Restore
  defaults*, still in `RT-wordbank.json`, the file the game and the battle read. Empty rows are dropped on save.
- **Customise mode.** The pencil at the bottom left lets you rename, reorder, hide and move pages and fields by drag
  and drop or from the context menu, and pick the accent colour. It lives in `uiframework.layout.json` next to
  `RT-settings.json` and survives every import of the game.
- `RT-settings.json` keys are camelCase now (`useBot`, `minBet`, `globalCooldown`, `overlayAccentColour`). An
  existing file keeps working: the old names are read through aliases, and the first save writes the new ones.
- Light/dark and the rainbow mode live in `uiframework.layout.json` and are shared with every other window built on
  UIFramework. An existing `DarkMode` is taken over on the first open.
- Values typed out of range are pulled back into range when the game reads them, not only when the window saves.
- The overlay page is carried by the `RhymeTime Game` action now and written when the window asks for it (copying
  the URL, the demo, the OBS setup) or when a round with the overlay on finds it missing.
- Closing the window with unsaved changes asks first, from Cancel and from the title bar's X alike; a recompile or
  shutdown in Streamer.bot closes it without asking.

### Fixed

- **A damaged `RT-wordbank.json` is no longer quietly thrown away.** The game sets the damaged file aside as
  `RT-wordbank.json.broken`, falls back to the `.bak` from before the last save, and never writes the shipped words
  over a file somebody typed into. The window shows the defaults for that bank until you save.

### Removed

- The window's own WPF code and update check (about 4,500 lines) left the import; the DLL carries them now.

## [1.1.0] - 2026-10-30

### Added

- **An OBS overlay.** A browser source that shows the round on stream: the word with its ending
  picked out, the countdown, the attempts left, and then the rhyme that won it and what it paid, or
  the examples after a lost one. Battles get the same card in their own colour. It ships inside the
  import — the new **Overlay** page writes the page out, copies the URL for OBS and opens a demo
  that plays sample rounds — and it listens to Streamer.bot's own WebSocket server, so there is
  nothing extra to download or install. Off until you switch it on.
- **One button sets the overlay up in OBS.** Over Streamer.bot's OBS connection it creates the scene
  and puts a browser source in it, the size of your canvas, pointed at the overlay. A source name
  OBS already knows is left alone rather than overwritten.
- **The overlay is yours to style from the window.** Where the card sits, how big it is, how long a
  result stays up, whether it shows the ending, the attempt dots, the stake and the rhymes after a
  loss, and four colours with a picker behind each swatch. All of it travels with the round, so a
  change is on screen the next time somebody plays and OBS is never touched again. The Browser
  source's own Custom CSS is still read afterwards and still wins.

## [1.0.0] - 2026-10-29

The first release. Three actions — `[RT] - Settings`, `RhymeTime Game` and `RhymeTime Battle` — and
two files of your own under `Chat Games/RhymeTime`.

### Added

- **Single-player rounds.** `!Rhyme` draws a word from one of three banks and gives the chatter a
  clock and a handful of attempts to rhyme with it. Answers go into ordinary chat: only the last
  word of the message is read, so "hmm maybe DREAM" counts. A win pays the stake times the bank's
  multiplier, running out of time or attempts costs it, and up to five of the rhymes you listed are
  posted after a loss.
- **Rhymes the game was never told about.** The rhymes you list are examples: the longest ending
  enough of them share becomes what the round accepts, so `BAT, HAT, MAT` takes any dictionary word
  ending in `AT`. A listed rhyme always counts, the target word itself never does, and a guess that
  does not even end the right way is ignored instead of costing an attempt.
- **A dictionary check** against [wordotron.com](https://wordotron.com) for guesses that merely end
  the right way, one lookup per word and cached for the session. It fails open, so a slow or
  unreachable dictionary never rejects a correct rhyme. Switchable.
- **Lines to finish.** A target with spaces in it is a line to complete rather than a word to rhyme.
  The whole reply is read, punctuation and double spaces ignored, and it has to match one of the
  answers you listed.
- **Battles.** `!RhymeBattle` opens one word to the whole chat and the first valid rhyme takes the
  prize; nobody else pays anything. Moderators only, set on the command. The prize is a flat reward,
  or the moderator's own stake with `!RhymeBattle 500` — which goes back to them if nobody rhymes in
  time. One battle per platform at a time.
- **Bets.** A number, or `all`, `half`, `third`, `quarter` and `random`, framed by a minimum and a
  maximum, with a reason in chat for every refusal. Put the default bet at `0` and the whole game is
  free: nothing staked, nothing paid.
- **Three word banks** in `RT-wordbank.json` — easy, medium and hard, each with its own payout
  multiplier. A round draws from the one you pick, or randomly from whichever have usable words.
- **A settings window** on seven pages: Game, Battle, Word banks, Access, Messages, How to play and
  About. `Ctrl+1`…`Ctrl+7` jump between them, `Ctrl+S` saves, light and dark both included. It
  counts what you have changed, warns about settings that cancel each other out, and resets either
  one page or all of them.
- **A word-bank editor** on its own page: add and remove rows per bank, a count of how many are
  usable, and *Restore this bank* for the words RhymeTime ships.
- **19 chat messages** in one place, grouped into Round, Battle, Bets and Cooldown, each with the
  placeholders it accepts as clickable chips and a live preview of how the line will read in chat.
  The number format, the bot account and `/me` sit beside them, separately for the game and the
  cooldown replies.
- **Twitch, YouTube and Kick**, always, with the reply going back to the chat the command came from.
  There is no platform selection — restrict the commands in Streamer.bot instead.
- **An access page**: blocked viewers and blocked Streamer.bot groups are ignored without a word in
  chat. A group that no longer exists is logged rather than failing the round.
- **Cooldowns written onto the command.** The two cooldowns on the Game page are saved onto `!Rhyme`
  itself, so Streamer.bot's own fields follow the window instead of fighting it.
- **Currency detection.** Currency Core by StreamUP is picked up from its `currency_ProductSettings`
  global, LOYALTY POINTS by tawmae from `tawmae_Settings_LOYALTY POINTS` or the older
  `loyaltyPointsVariable` / `loyaltyPointsName` globals, in that order. Whichever answers first
  supplies both the variable the points live in and the name chat sees; the Game page is only for a
  points system of your own.
- **An update check** in the background when the window opens, as a pill in the header rather than a
  popup that blocks the window.
- Settings and word banks are written atomically: the previous copy is kept as `.bak`, and a damaged
  file is set aside as `.broken` instead of being overwritten. The game falls back to the defaults
  for the round rather than leaving chat without an answer.

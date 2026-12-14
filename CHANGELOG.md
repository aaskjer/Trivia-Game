# Changelog

Earlier releases are in the [release notes](https://github.com/aaskjer/Trivia-Game/releases).
The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [9.3.4] - 2026-12-14

### Changed

- The settings action is 1.0.0, the host block UIFramework 3.0.1's. The window offers UIFramework 3.0.1 on its next
  open. Nothing in your settings changes.
- **The window's layout file has moved.** `uiframework.layout.json`, which keeps the theme and your layout of the
  window, lies in the folder `UIFramework` next to `configs.json` now. The window moves it there by itself.
- **An update straight from a version before v9.0.0** starts the window dark: `DarkMode` in the old settings file is
  no longer taken over. The button at the bottom left picks the theme; the settings themselves are read as before.

## [9.3.3] - 2026-11-15

### Added

- **The window in French and Brazilian Portuguese.** The pencil now offers English, German, Spanish, French and
  Brazilian Portuguese. The window's own texts and the settings every chat game shares come in all five; Trivia's
  own settings, help and messages are English, or German in the German window.
- **The group fields suggest your Streamer.bot groups.** *Blocked groups* and *Addicted groups* on the Access page
  and *Allowed groups* on the Suggestions page list the groups you have not added yet, narrowed by what you type.
  Up and Down pick one, Enter adds it; a name typed in full still works.

### Changed

- The settings action is 0.3.2, the host block UIFramework 2.0.0's, which the settings fetch by themselves. Nothing
  in your settings changes. The rest of what 2.0.0 brings to the window is in
  [its changelog](https://github.com/aaskjer/UIFramework-Streamer.bot/blob/main/CHANGELOG.md).

### Fixed

- **Every save reaches the game.** When the game was still busy with another request from the window, it never
  heard of the save, and the overlay and the automatic rounds went on with the old settings. The save is now passed
  on up to three times, and if it still does not arrive, a note beside the window says so.
- **What the Difficulty slider fills in during a save is kept.** Numbers that came in while the settings were being
  checked were shown as saved but never written. They now count as unsaved, and *Save & Exit* asks before it closes.
- **Fire with sample values on the How to play page no longer freezes the window** while the game is busy, and
  says why when the game did not answer.
- **Log page:** the folder button opens the log folder beside Streamer.bot, also after an export to another folder,
  and lines written in the same second show newest first.
- **Another game's newer UIFramework no longer locks this window.** The update notice and the live check loaded
  the newest UIFramework.dll installed, also one a later game had fetched for a newer settings action, and after
  every start of Streamer.bot the window then failed to open. They now load the newest one this game fits. The
  update notice also leaves out a version you skipped, or any while the update check is off.

## [9.3.2] - 2026-11-12

### Added

- **aaskjer on Twitch** is back among the links of the About page.

### Changed

- **The update question says when Streamer.bot needs a restart.** A newer UIFramework can be used at once only
  while none is running in your Streamer.bot; otherwise it takes effect after a restart. The dialog now says which
  of the two it is, and after such a download a note says it again: restart when it suits you, everything goes on
  as before until then.
- **Closing the update question means "not now".** *Yes* takes the new UIFramework, *No* skips that version, and
  *Cancel*, the X and Esc ask again at the next open. Closing the dialog used to skip the version for good.
- **A skipped version is skipped in every game.** It is kept once, in `UIFramework\loader.json` beside
  Streamer.bot, and so is `"autoUpdate": false`. What a game's `uiframework.layout.json` holds is still read.
- The settings action is 0.3.1, the host block UIFramework 1.9.0's. Nothing in your settings changes.
- **The monthly reset never takes wins from the new month.** It used to run only at the first scoreboard command,
  and wiped every win since the reset day along with last month's. Now the game applies it too, just before it
  writes a win, so the reset lands at the first win or scoreboard command on or after the day. Switching a reset
  off and on again arms it afresh instead of wiping the board mid-month.
- **Tied viewers share their place** on the leaderboard (1, 2, 2, 4) and their medal, instead of being ranked in
  no particular order.
- **The Relaxed difficulty lets two characters differ, not three.** Three on words of three letters let any
  three-letter word through ('lol' counted as 'Red'), which the window's own check warned about.
- **First reminder at 0 sends no reminders.** It used to fall back to half the round.
- **A topic of a generated source plays only that source.** With your questions mixed in, `!trivia pokemon` was
  sometimes answered with one of yours from any category. The categories of your own questions, which chat is
  offered beside the topics, can now be picked too.
- **Saving the settings restarts the automatic-round timer only when its schedule changed.** A save of a message
  pushed the next automatic round a whole interval further out.
- **Set it up in OBS leaves a source of another kind alone.** An image or text source with the overlay's name
  used to be "pointed at the overlay", which did nothing; the window now says so. A browser source of that name
  is checked after it is repointed.
- **The Addicted usage message names `!TA`.** It said `!addicted`, a command the import does not have. A message
  you saved yourself keeps its text.

### Fixed

- **A download GitHub does not deliver is tried three times** before the settings action gives up.
- **No answer from the game shows as no answer.** A Try button said "done" and a table showed as empty when the
  game action did not answer.
- **A late answer is not taken for the next one.** Every request to the game has a variable of its own.
- **`!trivia` starts rounds on YouTube and Kick again while channel points start them on Twitch.** With
  *Channel points start a round* on, every start without a reward was ignored, whatever the platform, although
  redemptions only exist on Twitch. The round count and the category typed after it work there too.
- **A skip, a force end or a winning blitz answer while the question goes out** no longer ends in "Failed to fetch
  a trivia question" and a cancelled series for a round that was running.
- **`!trivia custom` plays your questions that have no category.** They were offered to chat as *Custom* but never
  matched it.
- **Chat noise is no answer.** A lone "?", ":)" or an emoji counted as any option made of symbols and locked the
  viewer out of the round. Text that fits two options alike ('C#.' for C, C# and C++) counts as neither.
- **A number in an answer is right or wrong, never close.** 'PlayStation 3' counted as 'PlayStation 4' when the 3
  was not offered, and 'Generation V' as 'Generation IV'.
- **Generated questions no longer give their answer away.** PokeAPI asked which Pokémon evolves into Pidgeot
  (Pidgeotto), what type Steelix is (Steel), which is the Ninja Pokémon (Ninjask); IGDB which studio made Sonic
  Adventure (Sonic Team) and on which platform Mario Kart Wii came out (Wii). Nor does an evolution question offer
  the stage before last as a wrong answer.
- **IGDB's "which came out first" question is rated by the difficulty it was drawn for**, not always medium, so it
  pays like the others. An answer from IGDB that is no game list keeps the stored list instead of costing the round
  its question.
- **A source that does not answer is left alone for a while.** After a failure, PokeAPI is not asked for ten
  minutes, IGDB for half an hour and the OdeNet download for a quarter of an hour; every round used to wait out the
  full timeout again. A stalled OdeNet download is now cut off at its limit instead of holding up every generated
  source.
- **PokeAPI keeps what it learnt.** Types fetched for a stored Pokémon and a refreshed species count are saved too.
- **One payout that fails no longer stops the round.** The other winners are paid, and chat, the overlay and the
  triggers get the result.
- **A very large payout no longer wipes the winner's points.** It is capped instead of overflowing to a negative
  number, which set the balance to 0.
- **Text is decoded once.** A question about `&amp;nbsp;` showed as a blank; your own questions copied out of
  opentdb, with their `&quot;` and `&amp;`, show as text on the overlay too.
- **Two YouTube viewers with the same name answer separately.** Answers are told apart by the viewer's id, not the
  display name. The Addicted list takes a viewer's id as well as their name.
- **A long message is never cut inside an emoji.**
- **A blocked viewer who redeems a trivia reward gets the points back**, as for any redemption that starts nothing.
- **`!trivia ３` is no request for a few billion rounds**, and a 0 typed into the multi-round reward plays one
  round, not the most.
- **A round with an answer time of 0 ends by itself.** It stayed open until someone wrote in chat.
- **An automatic turn that finds a round under way keeps the chat lines counted** for the next one, and the
  announcement of a random-time round says when the next one really comes.
- **Two `!TA` at once both land, and one that cannot be saved changes nothing.** The list is changed in
  configs.json under its lock. A configs.json that does not parse is no longer replaced by a file holding the
  Addicted list alone.
- **Saving configs.json is tried again** when a chat line happens to be reading it at that moment.
- **Rounds of an ad break are planned with the time the overlay's result takes**, so they no longer run on well past
  the ads.
- **An own question whose wrong answers only repeat the right one** is not played as a one-option round.
- **The opentdb check says when opentdb only asked to slow down**, instead of reporting it down.
- **The log's file names and times are the same on every PC**, whatever calendar Windows uses.
- **Scoreboard:** a bot or broadcaster that connects after the first command is left off the board; the command
  that triggers the monthly reset shows the new board, not last month's; the blocked list and `!TSS` find viewers
  by login as well as display name; the reset month is the same under every calendar.
- **Overlay:** another platform's result no longer replaces a round that is still running; after a reload a running
  round wins over a finished one; after a lost connection the overlay picks up what happened meanwhile; a wrong
  password no longer makes it sign in again every second.
- **Help texts and guides** name the pages, labels and commands as they are now.

## [9.3.1] - 2026-11-12

### Fixed

- **The settings action passes over a UIFramework it is too old for.** Every game in a Streamer.bot shares the
  installed UIFramework.dll. Should a later one need a newer settings action than this game's, the action now
  leaves that file alone and opens the window with an older one that fits, with a line in the log; it used to
  load whatever was newest. (Settings action 0.2.1.)
- **The update notice works with a UIFramework.dll you put in by hand.** A file saved from the browser carries
  Windows' "downloaded from the internet" mark, and the game did not load it: the notice at Streamer.bot's start
  never came, and the window could not tell whether you are live. A file damaged since its download is no
  longer loaded for either.
- **The timer for automatic rounds stays off once you switch it off.** A run that came in just after had
  switched it on again.

### Changed

- The host block is UIFramework 1.8.4's. Nothing in your settings changes.

## [9.3.0] - 2026-11-10

### Added

- **The Addicted cut is a setting.** Viewers on the addicted list always lost half of every win. *Addicted cut*
  under *Addicted* on the Access page now says how much: 50 as before, 20 for a lighter touch, 0 for none. The
  message for a viewer added to the list names it as `{addictedCut}`; one saved with "50%" written out follows the
  setting too.
- **Rounds while Twitch runs ads.** Under *Ad breaks* on the new Automation page: *Start a round when ads start*
  plays as many rounds as fit the ad break, *Announce it before the ads* says so in chat 1 to 5 minutes ahead,
  *Bonus during ads* makes rounds started during a break pay more, and *Rounds only during ads* keeps viewers'
  starts to the breaks. Twitch only; the import brings the *Ad Run* and *Upcoming Ad* triggers for it, and
  `Trivia: Ad Break Started` and `Trivia: Ad Break Ended` are there for your own actions.
- **An Automation page.** The rounds that start themselves moved there from the Game page, next to the ad breaks.
- **Rounds at random times, and only once chat has been talking.** Under *Rounds that start themselves* on the
  Automation page, *Random time* draws every wait anew between *Every* and *At most*, and *Only after chat lines* holds a round
  back until a platform's chat has written that many lines since its last automatic round. Together with the fixed
  interval these are the three ways a Streamer.bot timer can run.
- **`StartRound` for your own actions.** An Execute C# Method sub-action on the game action starts a round from any
  action: a hotkey, a Stream Deck button, a raid. Optional arguments `triviaPlatform`, `triviaRounds` and
  `triviaCategory`; it sets `triviaStarted` and `triviaStartedOn`. No cooldown and no moderator check apply.
- **Triggers and methods on the Help page.** The page now ends with every custom trigger and its arguments, and
  the methods for your own actions. *Fire with sample values* under a trigger fires it once, so an action of
  yours that listens to it can be tried without playing. Needs UIFramework 1.6.0, which the settings fetch by
  themselves.

### Changed

- **The live check is UIFramework's.** Asking Twitch and Kick whether you are live moved into UIFramework 1.6.0,
  where Hangman uses it too. Until the settings have been opened once with that version, recent chat decides in
  its place, and Streamer.bot's log says so once.

## [9.2.2] - 2026-11-08

### Fixed

- **Every time field says its unit.** Answer time, first reminder, delay between rounds, the blitz times, both
  cooldowns and the overlay's result time carried no unit in the settings window, while the automatic-round fields
  said "(minutes)". They now read "(s)", and those two "(min)".

## [9.2.1] - 2026-11-08

### Added

- **The overlay names the platform.** A chip in front of the question says whether it went to Twitch, YouTube or
  Kick, for streaming to more than one at once, where every platform plays a question of its own. *Which platform it
  came from* under *What it shows* on the Overlay page turns it off.

### Fixed

- **The overlay follows chat even with `&demo=1` in its URL.** The *Try the demo* answer told you to add `&demo=1`
  to the OBS source to place it, and an overlay with it never listened to Streamer.bot: it played its three sample
  questions on their own 10 to 12 second clocks for every stream after, whatever chat was asked. A demo now listens
  too, and the first real round ends the samples for good. The answer now points to *Show a sample round*.
- **The overlay's result is shown for its full time in a run.** The next question waited for *Delay between
  rounds* alone, 5 seconds by default, and cut a 10 second result short. While the overlay is on, it now waits
  until the result, and the leaderboard after it when that is on, has been up for *Result shown for*.
- **Automatic rounds only go where you are live.** A round was offered to every platform with a connected account,
  or with *Only when chat has been active* off to Twitch, YouTube and Kick alike: chats you were not streaming to got
  questions, and the overlay showed whichever platform's question started last over the one your chat was asked.
  The timed action now asks each platform first: Twitch through its API with Streamer.bot's own login, YouTube
  through the broadcasts Streamer.bot monitors, Kick through its public channel page. Where it cannot be told,
  recent chat decides, as before.
- **The check before saving only asks about what you changed.** It named every problem the settings had on every
  save, so *Save & Exit* right after a save asked again about something you had already kept on purpose, such as
  *Only when chat has been active* switched off. It now asks only about the problems the save brings in.

## [9.2.0] - 2026-11-08

### Added

- **Tells you about updates.** Once per Streamer.bot start, about 20 seconds in, one notice names new releases of
  this game, of the other UIFramework games and of UIFramework: in every chat whose broadcaster account is
  connected (Twitch, YouTube, Kick), or as a Windows notification while none is. The links are in Streamer.bot's
  log. *Tell me about updates* on the About page turns it off for this game. The game action is precompiled on
  application start, so the notice starts with Streamer.bot.
- The host block is UIFramework 1.4.0's; the settings window offers the newest UIFramework on its next open.

## [9.1.0] - 2026-11-07

### Added

- **A tour of the settings window.** The first time the window opens, a short tour rings one part after the other
  (the pages, saving, the customise mode) and says what it does; the **?** at the top right shows it again.
- **UIFramework 1.0.0.** Problems the window finds sit behind a red **i** in its header instead of on the About or
  Log page, and *How to play*, *Log* and *About* sit together at the foot of the page list. The settings action
  offers the new framework on its next open.

### Changed

- **Messages from an old `messages.json` show in the settings window.** Before, only the game read that file: the
  window showed the default texts in their place, and a save wrote those over your messages. The messages now move
  into `configs.json` on the first run of the game or of the window, and the file stays as `messages.json.migrated`.
- **The difficulty slider follows the numbers.** A panel under it, *How a round plays*, shows the answer times,
  the blitz times and the spelling tolerance as they stand, and moves the slider to the stop the numbers match, or
  to *Custom* once one of them is your own. Before, the slider opened on *Standard* whatever the saved numbers were.
- **Only the fields the source uses.** *Fetch ahead* shows for opentdb only, and *Mix in my questions* is gone
  while your own questions are the source; before, they stood there greyed out.
- **The settings action is UIFramework's stub 0.2.0.** When the game action hangs, the settings window waits 30
  seconds for its answer, then carries on and can be closed; before, it waited for good. A game that has not
  described itself for a minute no longer locks the settings until Streamer.bot restarts: the next run opens the
  window.
- The host block is UIFramework's current one (1.0.0). It names every type in full, so it no longer depends on the
  action's `using` lines, and it can declare a tour of the window. Nothing changes in the window.

## [9.0.0] - 2026-11-07

The settings window moves into UIFramework for streamer.bot, so it is the same window every chat game of this
family has, in English or German, and it keeps itself up to date. Nothing changes for chat; an existing
`configs.json` and `Trivia-Questions.json` keep working.

### Changed

- Blitz *Chance*, *Subscriber*, *VIP*, the overlay's *Size* and *Panel opacity* and *Result shown for* no longer
  show their unit twice ("(%) (%)", "(s) (s)"): the field adds it itself.
- The host block in `Trivia Game` is UIFramework's current one (0.9.11). The window needs UIFramework 0.9.9 or
  newer for the question table; the settings action fetches it.
- **Your own questions mix with any source.** *Mine + opentdb* is gone from the source dropdown: **Mix in my
  questions** on the Sources page now mixes your list into whichever source is picked (Wikidata, OdeNet, PokeAPI,
  IGDB or opentdb), **Share of mine** says how often. *opentdb only* is just **opentdb**, *My questions only* is
  **Only my questions**. A `configs.json` with the old mixed source is rewritten as opentdb with mixing on.
- **A tidier Sources page.** Source, language and `Check` share one line, the answer of `Check` shows under them;
  only the description of the picked source is shown; the IGDB keys appear only while IGDB is picked, and the
  Client Secret is masked, as is the overlay's WebSocket password. The share of your own questions no longer reads "Mine (%) (%)".
- **The question list is a table again,** edited in place like before UIFramework: one line per question, a click
  into a cell edits it, a checkbox in every row switches it on or off, Delete removes the picked rows, a search box
  above. *Suggested by* is filled by the game and only read here. Needs UIFramework 0.9.9.
- **The settings window is UIFramework's.** `[TG] - Settings` is now UIFramework's generic settings action: it
  fetches `UIFramework.dll` from GitHub on first use (into `UIFramework\lib` next to Streamer.bot) and keeps it
  current; the window itself is declared once in `Trivia-Game.cs`, as the table of settings the game reads, so
  the window and the game can never disagree. The same pages as before, with the Questions tabs as three pages of
  their own: **Questions** (your own list and which of them may be drawn), **Sources** (where questions come from,
  IGDB access, the reachability check) and **Suggestions**. The rail no longer has keyboard shortcuts.
- **German.** With the window's language set to `de` (the pencil, then *Sprache*), every setting, section, page,
  option and message of the window reads in German; the help and about pages stay English.
- **The questions list** keeps its columns: the switch, the question, the correct answer, the wrong answers as
  `a | b | c`, category, difficulty and who suggested it; `Add row`, `Remove row` and `Restore defaults` (the
  example questions) sit under it. The wrong answers are written to `Trivia-Questions.json` as that `a | b | c`
  text from now on; the game reads both that and the old array, and a question keeps `SuggestedAtUtc`.
- **The difficulty dial** is a slider with the same five stops, Relaxed to Brutal, filling in the same six numbers;
  Custom leaves your own numbers alone.
- **The overlay** is written and set up in OBS by the game action now (the window asks it): `Set it up in OBS`,
  `Show a sample round`, `Copy URL`, `Try the demo` and the folder buttons answer in the window's footer; `Set it up
  in OBS` and the sample use the settings as saved, so save first. A source OBS already has is pointed at the
  overlay again without asking.
- **Settings keys.** The window writes `configs.json` with camelCase keys; the old PascalCase keys are read through
  aliases and moved over on the first save. `CooldownGlobalSeconds`, `CooldownUserSeconds`, `VarName`, `UseBotCD`
  and `SendActionCD` are now `globalCooldown`, `userCooldown`, `pointsVariable`, `cooldownUseBot` and
  `cooldownSendAction`. `DarkMode` and `Egg` move into `uiframework.layout.json` next to it, with the language.
- **Custom triggers carry the round.** `Trivia: Round Won`, `Round Timeout`, `Round Skipped` and `Round ForceEnd`
  fire with `roundOutcome`, `roundPlatform`, `roundId`, `roundBlitz`, `roundQuestion`, `roundCorrectAnswer`,
  `roundCategory`, `roundDifficulty`, `roundSource`, `roundAnswers`, `roundWinners`, `roundWinnerCount`,
  `roundPoints` and `roundCurrency` as arguments, and `GetLastRoundResult` (Execute C# Method on the game action)
  hands the same to any other action. The action log's AWARD line names its change (`Change: +…`), which the Log
  page reads.
- **Tools.** `check-settings.ps1` checks the settings table against the game's and the scoreboard's classes on the
  compiled scripts; `run-window-tests.ps1` opens the real window through the generic stub and writes
  `hosts\trivia\schema.json` in the UIFramework repository; `gui-shots.ps1` photographs the window through the
  framework's preview; `check-defaults.ps1`, `TgShotStub.cs`, `WindowTests.cs` and the page tests, which drove the
  old window, are gone.

### Known gaps (the framework's, for a later release)

- The questions list has a search but no difficulty filter and no Refresh, and no confirmation before deleting
  rows; a question suggested from chat while the window is open is lost when the window then saves the list (the
  old window folded it in).
- The suggestion reward is greyed out, not hidden, while it does not apply.
- The overlay URL is not shown on the page; `Copy URL` puts it on the clipboard and says so.
- The help page is static: the paragraphs that summed up the current settings are gone.
- The placeholder chips under a message explain only the placeholders the framework knows.

## [8.2.0] - 2026-10-30

An overlay for OBS. Nothing changes for an install that leaves it switched off.

### Added

- **An OBS overlay.** A browser source that shows the running round: the question with its options,
  numbered the way chat lists them, a countdown with a bar, and how many have answered. When the
  round ends it marks the right answer and shows the winners with their points, then the top of
  the leaderboard. Blitz rounds are marked in red. It listens to Streamer.bot's own WebSocket
  server, so there is nothing to install beside it.
- **An Overlay page in the settings window.** The switch that turns it on, the WebSocket port and
  password, what the overlay shows, and how it looks.
- **`Set it up in OBS`**, the way Battleship and Blackjack do it: through Streamer.bot's OBS
  connection it adds a browser source the size of the canvas to a scene of your choice, created if
  needed, or to the scene that is live. A source of the same name is pointed at the overlay again
  instead of doubled up, which is also how a changed port or password reaches OBS.
- **`Show a sample round`** plays one made-up round on every connected overlay, to see where it sits
  and how it looks in OBS. `Try the demo` plays them in the browser, the way the page is set.
- **What it shows:** the answer count, category and difficulty, the countdown, the winners and the
  leaderboard each switch on and off, plus how long the result stays up and how many places the
  leaderboard lists. Category and difficulty have their own switch, apart from the chat message's.
- **Look:** the question at the bottom or the top, its size from 50 to 150 %, the animations, and
  five colours with a picker — accent, right answer, blitz, text and panel — plus the panel's
  opacity. A save reaches an overlay already open in OBS, and the labels follow the question
  language. The browser source's Custom CSS still wins over all of it.
- The overlay picks a running round back up when OBS reloads it, from a temporary global the game
  keeps per platform (`Trivia.Overlay.twitch`, `.youtube`, `.kick`), and its look from the
  persisted global `Trivia.Overlay.look` the settings window writes on every save.
- URL options for one platform only, the position and language whatever the page says, sample
  rounds without Streamer.bot, and a connection line for troubleshooting.

### Changed

- The settings window has eight pages. Overlay sits after Messages, so Log, How to play and About
  moved to `Ctrl+6`, `Ctrl+7` and `Ctrl+8`.
- The first tab of the Questions page, where your own questions live, is called **Custom List**
  instead of Question bank.
- **A number box left empty, or holding half a number, stops the save.** It used to go in as 0 and
  come out as whatever floor applies - an empty `Cache size` saved as 1, an empty `Base points`
  as 0. Now Save names the fields and writes nothing until they hold a number.
- **The theme button asks before it switches** when there are unsaved changes: save them, drop them
  or stay. It used to save every page on the way without a word. Only the theme flag is written
  now; the rest goes through Save.

### Security

- Everything the overlay shows goes in as text. A suggested question with markup in it is displayed
  as written, never run.
- The answer only reaches the overlay once the round is over, a skip never sends it, and the
  answer count is never broken down by option.
- A colour that is not `#RRGGBB` never reaches the overlay's styles, and the settings window saves
  it as its default.
- The WebSocket password is kept in `configs.json` and goes into the overlay's URL in OBS, because
  the overlay signs in with it. The settings window shows it masked, in its box and in the URL.

## [8.1.1] - 2026-10-25

Hardening of the settings window. `configs.json` is read as it stands; no setting changes.

### Fixed

- **A damaged `configs.json` took the whole settings script down.** The settings were read into a
  static field, so a file that does not parse threw before anything in the script ran: the window
  never opened, and there was no way back except deleting the file by hand. The window now names
  the damaged file, reads the settings back from the copy beside it or falls back to the defaults,
  and keeps the unreadable one as `configs.json.broken`.
- **Every save leaves `configs.json.bak` behind** — the file as it was before that save, which is
  what the window reads back when the live one turns out to be damaged. The custom questions are
  written the same way. A file that does not parse itself is never kept as the backup, so a broken
  one cannot overwrite the last good copy.
- A `configs.json` the game script happens to be holding open is waited out instead of failing on
  the first try, both when reading and when writing.
- **Only one settings window opens.** A second trigger while it was up opened another one with its
  own copy of the settings, and whichever was saved last won. It now brings the open window to the
  front.
- A name typed into a list on the Access page and not finished with Enter or a comma was dropped
  when Save was clicked straight away.
- The cooldowns and the auto-start interval are handed over as one set, so a save can no longer be
  picked up half-written.

### Changed

- The update check runs beside the window instead of in front of it. A GitHub call that times out
  used to hold the window back for its full three seconds; the Update pill appears once GitHub
  answers.
- The Log page reads the log files the first time it is opened, not while the window is being
  built. Every `Trivia-log-*.txt` in the Logs folder used to be read on every opening, for a page
  most openings never look at.

## [8.1.0] - 2026-10-25

Four new question sources, and the fixes a review of all three scripts turned up. `configs.json`
gains three settings and is otherwise read as it stands.

### Added

- **Four new question sources** in the **Question source** dropdown under **Questions → Sources**:
  - **Wikidata (SPARQL)** — capitals, currencies, continents, cities, World Heritage Sites,
    chemical symbols, moons, painters, authors, film directors and composers, built from Wikidata's
    facts. Chat can pick a topic: `!Trivia geography`, also science, art, literature, film, music.
  - **OdeNet (deutsches WordNet)** — German vocabulary: which word fits a definition, which word
    means the same. The word list (about 4 MB) downloads once, the first time a round needs it.
  - **PokeAPI** — types, generations, Pokédex numbers and entries, evolutions.
  - **IGDB** — release years, studios, platforms, and which game came out first. Needs the Client ID
    and Client Secret of a Twitch developer application; the secret field is masked.
- Every new source asks in multiple choice or True/False as the Game page says, draws its wrong
  answers from facts of the same kind, and ranks difficulty by how well known the subject is.
- **Question language** — English or German for Wikidata, PokeAPI and IGDB.
- **Is the source reachable?** checks whichever source is picked, not only opentdb. For IGDB it
  asks Twitch whether the keys are accepted.
- Fetched facts are kept under `Chat Games/Trivia Game/Sources`; Wikidata's sets fill and refresh in
  the background, one query at a time, so a round does not wait for them.
- About lists the new sources with their licences.

### Fixed

- **`!suggest` from chat never worked.** The script listened for a command id the import does not
  ship, so the message fell through to the answer handler. Only the channel point route got in.
  Suggestions now come from the shipped `!suggest` command and from the suggestion reward, side by
  side, and from no other command.
- The **Brutal** difficulty preset turned into Custom on save: its fuzzy tolerance of 0 was raised
  to 1.
- A number counted as a close spelling of another: `1995` was accepted as the option `1994`.
- Cooldown messages printed the seconds left as the PC's culture wrote them, `4,8276` included.
- The save check, the How to play page and the message help named settings by names they no longer
  have — *Require Mod To Start*, *Only Channel Points*, *Announce Each Answer* "on the Game page"
  among them. They use the labels the window shows now.
- The save check warned about an empty own-question list for any source other than opentdb.
- `!TriviaScoreboard` with a `scoreBoard` argument of 0 or less posted a bare header.

### Changed

- **Both** in the source dropdown is now **Mine + opentdb**, since it is no longer the only mix one
  could mean.
- Settings the picked source does not use — Mine (%), Fetch ahead, the fallback, the language — are
  greyed out instead of looking live.

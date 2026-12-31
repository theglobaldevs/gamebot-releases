# What's new in GameBot

## 0.4.1 (31 Dec 2026)

- Fixed: After a bet, the next stake uses your new balance right away on football.com, MSport and other sites with their own balance. Before, it could use the balance from before the bet for up to 20 seconds. Bets you place by hand count too.
- Fixed: One goal now means one bet on sites that place the bet as soon as Place Bet is pressed. When such a site answered slowly or redrew its button, GameBot could press again and bet more than once.
- Fixed: Stop, and unticking a tab, now also end a goal bet or a Rebet that is still waiting in that tab.
- Fixed: Auto confirm only presses the Confirm of the bet GameBot just placed, never one that was already open, such as a cash-out.
- Fixed: The stake no longer stays wrong when the site redraws the bet slip while the stake is being typed, or keeps an old slip hidden on the page.
- Improved: With Target profit on, GameBot waits when it can't read the odds, instead of betting whatever amount is in the box.
- Improved: When a tab's balance is below the site's minimum stake, the tab now says "no bet" with the balance, instead of keeping the old stake on show.
- Improved: Safer against adverts and pages that try to send GameBot a goal that never happened, and a rare freeze is gone.

## 0.4.0 (30 Dec 2026)

- New: Share a site you taught. When you save what Teach learned, tick "Share this site with other GameBot users". Only where the buttons and boxes are on the site is sent, never your login, balance or bets, and it is checked before anyone else gets it.
- New: When you add a betting site in Settings, GameBot looks for settings already shared for it. If there are some, the site is ready to use without Teach. Sites you don't add are never downloaded.
- Fixed: On sites where one button accepts the new odds and places the bet together ("Accept Changes and Place Bet" on football.com), GameBot now counts it as the bet and doesn't press Place Bet again after it. With Auto accept odds off, it leaves that button to you.

## 0.3.3 (30 Dec 2026)

- Fixed: On football.com, Fit stake to balance now knows your balance on every page, including an open match. Before, it only knew it on pages that show the balance, and typed the full Target profit stake on the others. You don't need to Teach the site again.
- Improved: On any site you taught, GameBot now reads your balance wherever the site shows it, and remembers the last one when a page shows none.

## 0.3.2 (24 Dec 2026)

- Fixed: Teach now works on sites that show the stake as plain text and have their own number keys (football.com). It learns the stake box and the keys, and Target profit and Fit stake to balance then type the stake there by themselves.
- Improved: What Teach learns for a site's odds and balance now hangs on the page's own named parts, so it keeps working when the site changes its look.

## 0.3.1 (24 Dec 2026)

- New: Teach now also learns where a site shows your balance, so Fit stake to balance works on any site you teach, not only SportyBet and MSport. Log in and have your balance showing when you untick Teach; the review screen shows what it found.

## 0.3.0 (20 Dec 2026)

- New: Teach. Tick it, place one small bet by hand, and GameBot learns where the site's stake box, odds and buttons are. You see what it learned before it is saved.
- New: Add another betting site by its address, in Settings. It then appears in each tab's list of sites; Teach it with one bet placed by hand.
- New: The betting sites' settings update by themselves. When a site changes its pages, or a new site is added, GameBot picks up the fix within a few hours, without installing an update or restarting, and never while a match is watched. Sites you changed yourself in Settings are left as you made them.

## 0.2.15 (19 Dec 2026)

- Fixed: When the computer's date or time is wrong, GameBot now says so, instead of asking you to check your internet. Other connection problems now show what went wrong.

## 0.2.14 (16 Dec 2026)

- Fixed: After Log out, logging in on another computer said the login was still used on the old one. Log out now frees it, so you can log in on another computer straight away, and it doesn't count as one of your moves.

## 0.2.13 (12 Dec 2026)

- New: Watch more matches at once. + Match opens another window on its own match, with the same accounts: tab #1 there is the same login as tab #1 here. Each window keeps its own match and settings, even after a restart.
- New: Settings shows how many tabs this computer runs well, in all windows together, and GameBot tells you when you open more than that. It counts how fast the processor is, not just its cores.
- New: Shortcuts: Cmd+T (Windows: Ctrl+T) opens a tab, Cmd+N (Ctrl+N) a match window, Cmd+, (Ctrl+,) Settings. Settings lists them.

## 0.2.12 (11 Dec 2026)

- Fixed: A settings file saved with an older Notepad on Windows was ignored, and the next save put the default settings over yours. It is read normally now.
- Improved: Every release is now tried on Windows itself before it goes out: GameBot is installed and run on a Windows test machine, with bet365 in #0 and SportyBet in the tabs.
- Improved: GameBot's code is reorganised to make room for the next features. Nothing changes in how it works.

## 0.2.11 (11 Dec 2026)

- Improved: Mirror click reaches a button that appears a moment after your click (a panel opening, say) in about 1 ms instead of about 30 ms.
- Improved: When bet365 or Betano redraws its scoreboard at a goal, #0 reads the new score at once instead of up to 100 ms later.
- Improved: Stake entry and the waits for bet buttons react the instant the page changes, with no 10 ms pause in between.

## 0.2.10 (11 Dec 2026)

- Improved: Settings shows only what you need: Tab layout and Fit stake to balance. The technical options are hidden.
- Improved: What's new is no longer in Settings. It still shows once after each update.
- Improved: Sync scroll is part of Mirror click now. With Mirror click, the ticked tabs on the same site follow your scrolling as well as your clicks, so the Sync scroll box is gone.
- Improved: Lighter tabs. Each tab now watches its cash-out amount instead of searching the whole page for it four times a second, and the match recorder costs nothing unless it is switched on.

## 0.2.9 (11 Dec 2026)

- New: #0 has a site picker in its head, like the account tabs. It replaces the red button: pick Betano, bet365, SportyBet or MSport to watch matches on. The address bar stays for exact match links.
- New: SportyBet and MSport can be #0's site too, with "Watch this match" on their live match pages.
- Improved: A site is either watched in #0 or bet on in the tabs, never both at once. #0's picker hides the sites your tabs bet on, and the tabs' pickers hide #0's site. Changing one picker never moves another tab: move it first to free its site.
- Fixed: On Windows, bet365 in #0 stayed on grey placeholders and never showed its live matches. bet365 turns away embedded browsers; #0 now presents itself like Microsoft Edge.
- Fixed: Sync scroll moved every tab, ticked or not, and tabs on other sites too. It now moves only the ticked tabs on the same site, like Mirror click.
- Fixed: On Windows, the tabs' heads (the tick box and the site picker) stayed hidden after opening the app until + Tab was pressed.
- Improved: Your sites and settings carry over. If #0 and a tab were on the same site, #0 moves to another site and the tabs stay as they were.

## 0.2.8 (10 Dec 2026)

- Fixed: On Windows, switching #0 to bet365 left #0 blank. Switching between Betano and bet365 is also quicker now.

## 0.2.7 (10 Dec 2026)

- New: MSport accounts. Each account tab has a site picker in its head (SportyBet or MSport), so some tabs can bet on SportyBet and others on MSport at the same time. The bot follows each tab's own site.
- New: bet365 can be #0. The red button next to the address bar switches #0 between Betano and bet365, and "Watch this match" works on bet365's match pages.
- Improved: Fit stake to balance also works on MSport: each MSport tab reads its own balance from MSport before the goal.
- Improved: The phone, password and Login fields are gone from the tab heads. Log in on the site itself in each tab, once; the tab remembers it.
- Improved: The address bar at the top is now #0's address only.

## 0.2.6 (8 Dec 2026)

- New: Settings → Fit stake to balance. When an account's balance can't cover the Target profit stake, that tab bets its whole balance instead, so you no longer have to lower Target profit by hand and miss the goal. Target profit stays the most any bet aims for. A tab whose balance is below the minimum stake doesn't bet, and the log says why. Tabs that were lowered show "· fit" next to their stake.
- Improved: Bets go in faster after a goal. Each account finds Place Bet and the other buttons before the goal, so it clicks almost the moment the goal is seen, even when the odds change at the goal.
- Improved: While a match is watched, GameBot asks Mac and Windows for full speed and keeps the computer and the screen awake. A dark or locked screen made Confirm late.
- New: A small note beside "Watching" when the laptop is on battery or in Low Power Mode (Battery saver on Windows), since bets go in slower then.
- New: Settings → Record Betano feed (speed test) saves what Betano's page receives during a match, to measure whether goals can be seen earlier.
- Fixed: An unticked account could still bet if its own page showed the goal.
- Fixed: An account tab moved to another match could bet on that match's goals.
- Fixed: A bet is never placed with a stake other than the Target profit stake: if the stake can't be entered, that tab doesn't bet and the log says "Place Bet held".
- Fixed: After a goal, the next goal sometimes didn't click Place Bet when SportyBet kept the same button.
- Fixed: On Windows, the What's new window showed no changes.

## 0.2.5 (7 Dec 2026)

- New: Moving to another computer no longer needs us. Log in on the new computer and choose "Move it to this computer"; the old one is signed out within 5 minutes. A login can move 5 times in 30 days.
- Improved: The app checks your subscription every 5 minutes instead of every 30.

## 0.2.4 (7 Dec 2026)

- New: After an update, a window shows what's new in that version, once.
- New: Settings → What's new lists the changes in every version.

## 0.2.3 (7 Dec 2026)

- New: Account tabs sit in a grid, up to 5 per row and 2 rows on screen. With more tabs, show the other rows with ▲ ▼ next to + Tab, or the mouse wheel over the tab heads.
- New: Settings → Tab layout chooses how many rows are on screen and how many tabs go in a row.
- New: The Betano screen is #0, and account tabs count from #1.
- Improved: The window opens maximized and fits small and scaled-up laptop screens. Settings' Save and Cancel are always within reach.
- Fixed: On some Windows PCs the app didn't start ("VCRUNTIME140_1.dll was not found").

## 0.2.2 (7 Dec 2026)

- Fixed: + Tab didn't open a new tab on Windows.

## 0.2.1 (7 Dec 2026)

- Improved: Updates come from the new download page.

## 0.2.0 (7 Dec 2026)

- New: GameBot for Mac and Windows. Log in with the username and password you were given.
- New: The app updates itself. When a new version is out, an Update button appears at the top.

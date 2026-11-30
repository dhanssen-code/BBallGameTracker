# Knights Bench: Westbrook basketball foul and timeout tracker

## Put it on GitHub Pages
1. Create a new repo (example: `knights-bench`). Upload all six files: `index.html`, `sw.js`, `manifest.json`, `icon-192.png`, `icon-512.png`, `README.md`.
2. Settings > Pages > Deploy from branch > `main` / root > Save.
3. Your link will be `https://YOUR-USERNAME.github.io/knights-bench/`

## Set up the tablet (do this at home on Wi-Fi)
1. Open the link in Silk or Chrome. Wait a few seconds, then reload once.
2. Tap Roster. The Offline line should say "Saved on this tablet. Works with no internet."
3. Browser menu > Add to Home Screen. Launch it from that icon so it opens full screen.
4. Test: turn on airplane mode, open the icon. It should load.
5. Turn off auto-rotate lock in landscape, and set screen timeout long as a backup (the app also asks the screen to stay awake).

## During the game
- Tap a player: adds a personal foul and a team foul for the current quarter.
- Hold a player (half second): technical, flagrant, or remove a foul.
- Undo (yellow) reverses the last entry. It shows what it will undo.
- Tap a quarter at the top when the period changes. +OT appears in Q4.
- Tap a timeout pill to mark it used. Tap a used one to give it back.
- Opponent tab: track their players by number (+ Add number, then tap to foul). Or just use "+ Foul" in the panel.
- Arrow button: tap to flip the possession arrow.
- Log: halftime summary to check against the official book.

Everything saves on every tap. If the tablet dies or the browser closes, reopen and the game is still there. "Start a new game" (Roster screen) keeps the roster.

## Color code
| Fouls | Color | Meaning |
|---|---|---|
| 0 to 1 | White | Fine |
| 2 | Yellow | Watch |
| 3 | Orange | Trouble |
| 4 | Red, "1 foul left" | One away |
| Out | Dark, number crossed out | 5 fouls, 2 technicals, or flagrant |

A black outline plus "Early trouble" means the player has more fouls than the quarter number (2 in Q1, 3 in Q2, 4 in Q3).

## Rules built in (NFHS, which CIAC follows)
- 5 fouls (personal plus technical) = disqualified. 2 technicals or 1 flagrant = ejected.
- Team fouls reset each quarter. 5th team foul = two free throws (no one-and-one). Overtime counts as part of Q4.
- Timeouts: three 60s and two 30s per game. Each overtime adds one 60 for each team. Unused timeouts carry over.
- Head coach: 2 direct technicals, or 3 total direct plus indirect, = ejected. A bench technical adds an indirect technical to the head coach. Coach and bench technicals count as team fouls.

## Updating the app later
After you change `index.html`, open `sw.js` and change `knights-bench-v1` to `v2` (then v3, etc). Open the app once on Wi-Fi and reload to pick up the change.

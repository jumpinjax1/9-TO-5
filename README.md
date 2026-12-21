# ☕ 9 TO 5

![Genre](https://img.shields.io/badge/genre-rage%20platformer-ff6a3d)
![Platform](https://img.shields.io/badge/platform-browser-ffb347)
![Made with](https://img.shields.io/badge/made%20with-HTML5%20Canvas-1f6feb)
![Music](https://img.shields.io/badge/music-Kevin%20MacLeod-8a63d2)

> *Don't spill. Don't be late. Don't ask about the loop.*

**[▶ Play now](https://YOUR-USERNAME.github.io/YOUR-REPO/)**

---

## About

It's 9:00 AM at **Pemberton & Crane Holdings**, and it's always 9:00 AM.

You're **Penny Park**, Intern #4,017. Your job is to carry one piping hot cup of **Ember Roast** from the lobby to the CEO's office on **Floor 50** before 9:15. Spill it and the day resets.

Every jump, bump and sprint sloshes your coffee. Every second cools it down. The tower fights back with wet floors, runaway mail carts, glass walls you can't see, freezing server vents and a VP with a clipboard.

## Features

- **Physics-based rage:** your coffee is your health bar, and it spills the way real coffee would
- **50 floors in 5 zones:** Lobby, Cubicle Maze, Conference Wing, IT Deck and Executive Suite
- **Roguelike perks:** pick 1 of 3 upgrades every 5 floors, like Double-Lid Technology or Noise-Canceling Headphones
- **Permanent upgrades:** spend Intern Points in the Breakroom on mugs and elevator keys
- **Brenda from Wellness & HR:** a narrator who comments on every death and slowly loses her zen
- **Employee Handbook:** a collectible codex of the tower's weirdos
- **Elevator music:** 50 Kevin MacLeod tracks with a now-playing banner for each one
- **Saves in your browser:** points, unlocks and codex entries persist between sessions

## Controls

| Action | Keyboard | Touch |
|---|---|---|
| Move | `←` `→` or `A` `D` | ◀ ▶ buttons |
| Jump | `Space`, `↑` or `W` | JUMP button |
| Sip espresso | `E` | SIP button |
| Mute music | `M` | 🔊 button |
| Skip song | `N` | ⏭ button |
| Retry after death | `R` | Another cup button |

## The Tower

| Floors | Zone | Hazards |
|---|---|---|
| 1 to 10 | The Lobby & Mailroom | Revolving doors, runaway mail carts, wet floor signs that don't help |
| 11 to 20 | The Cubicle Maze | Swivel chairs, loose cables, chatty coworkers |
| 21 to 30 | The Conference Wing | Barely visible glass walls, rolling whiteboards |
| 31 to 40 | The IT & Server Deck | Freezing AC vents, pop-up floor tiles, rogue robot vacuums |
| 41 to 50 | The Executive Suite | Ice-slick marble, priceless vases, the VP of Operations |

## Perks

| Perk | Effect |
|---|---|
| Steady Hands | Less slosh from jumps and landings |
| Non-Slip Loafers | Much better grip on wet floors and marble |
| Double-Lid Technology | The lid absorbs your next bump |
| Oat Milk Foam | Hard landings spill far less |
| Noise-Canceling Headphones | Coworkers can't trap you in small talk |
| Espresso Shot | Press `E` for a big speed boost that costs 15% coffee |
| Thermal Sleeve | Coffee cools slower |
| Charm School | Smaller small talk radius |
| Sticky Palms | Recover faster on slippery floors |

## Breakroom Upgrades

Earn **Intern Points** based on how high you climb, then spend them between runs.

- **Thermos:** harder to spill, lower jump
- **Travel Mug:** 140% coffee, slower movement
- **Elevator Keys:** start on Floor 11 or Floor 21 (Brenda will tease you)

## Cast

Unlock these in the in-game Employee Handbook.

- **Penny Park:** Intern #4,017, and the only intern to ever pass Floor 30
- **Brenda:** Wellness & HR, the only one who remembers every loop
- **Derek from Accounting:** has asked "did you catch the game?" 11,204 times
- **Gary:** a self-propelled mail cart with googly eyes
- **Kevin:** a robot vacuum looking for the exit
- **Priya:** IT, has read the server logs
- **Dolores Crane:** VP of Operations, runs the tower with a clipboard
- **Mr. Pemberton:** the CEO nobody has seen

## Run Locally

The game is a single HTML file with no build step and no dependencies.

```bash
git clone https://github.com/YOUR-USERNAME/YOUR-REPO.git
cd YOUR-REPO
# open index.html in any modern browser
```

## Deploy to GitHub Pages

1. Rename the game file to `index.html` and put it in the repo root
2. Go to **Settings → Pages**
3. Under **Build and deployment**, choose **Deploy from a branch**
4. Select `main` and `/ (root)`, then save
5. Your game goes live at `https://YOUR-USERNAME.github.io/YOUR-REPO/`

Music streams from incompetech.com, so it only plays when the page is served over the web, not inside sandboxed previews.

## Tech

- HTML5 Canvas 2D, vanilla JavaScript, no frameworks
- Procedurally generated floors, seeded per run
- Fonts: Bungee and Space Grotesk via Google Fonts
- Progress saved with `localStorage`

## Credits

**Music:** Kevin MacLeod ([incompetech.com](https://incompetech.com)), licensed under [Creative Commons: By Attribution 4.0](https://creativecommons.org/licenses/by/4.0/).

Please keep this credit if you fork or redistribute the game.

## License

Game code is released under the MIT License. Music is licensed separately as noted above.

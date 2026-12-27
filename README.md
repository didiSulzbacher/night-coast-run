# Arcade

A small collection of browser games. No build step, no dependencies: open `index.html` in a browser and pick a game from the home screen.

## Adding a game
Put it in `games/<id>/index.html`, then add an entry to the `GAMES` list in the root `index.html` (title, blurb and a CSS class that draws its card picture). Link back to the home screen with `href="../../"`.

# Night Coast Run

`games/night-coast-run/` — a retro pseudo-3D driving game in a single HTML file.

## Modes
Endless run (with an oncoming lane and police roadblocks the longer you survive), head-on rush (survive waves of oncoming traffic and roadblocks), time trial, rival race, slalom jump, big jump, bullseye jump, stunt show, demolition derby, getaway and hot pursuit.

## Features
- 7 vehicles with their own stats and abilities, plus garage upgrades bought with coins
- Power-ups, police chases, car damage and repair kits
- Side missions that pay out coins
- Weather: clear, rain, fog, snow or random

## Controls
| Action | Keys |
|---|---|
| Drive | Arrow keys or WASD |
| Drift | Tap brake or Ctrl while steering |
| Jump | Space or J |
| Nitro | Shift or N |
| Fire | F |
| Pause | P or Esc |

On touch screens, on-screen buttons appear automatically.

## Play online
Enable GitHub Pages (Settings, Pages, deploy from the `main` branch) and the home screen is served from `index.html`.

Progress, records and coins are saved in the browser's local storage.

# Gridlock City

`games/gridlock-city/` is a top-down city crime game in the style of GTA 2, in a single HTML file.

- A city of streets, parks, parking lots and alleys, with buildings drawn in fake 3D like GTA 2. The camera zooms out as you speed up.
- Walk around, carjack any car (7 types with drift handling) and pick up a pistol, machine gun or rocket launcher.
- Wanted level of 1 to 5 stars. Cops chase and ram you, get out to arrest you, and shoot from 3 stars. Drive onto a pink SPRAY pad to clear your stars and repair the car.
- Answer ringing phone booths for jobs: courier runs, car orders, hits, taxi fares, getaways and demolition.
- Three gangs split the city: the Neon Serpents, the Iron Crowns and the Dock Rats. Each has its own turf, members, cars and a respect meter. Hurt a gang and its respect drops (its rival likes that); drop low enough and its members shoot on sight.
- **Story mode:** gang phones ring in the gang's colour and offer jobs against its rival: wreck a rival car, wipe out a rival crew, steal a rival car for the gang garage, or run a package. After four jobs a gang offers its big job, taking out the rival boss and their bodyguards, which puts that gang out of business. Two big jobs and the city is yours. Progress, cash and weapons are saved. **Free roam** is a fresh city every time.

| Action | Keys |
|---|---|
| Walk / drive and steer | Arrow keys or WASD |
| Get in or out of a car | E or Enter |
| Fire (on foot) | F, Ctrl or Space |
| Handbrake (in a car) | Space |
| Switch weapon | Q or Tab |
| Pause / mute | P or Esc / M |

On touch screens, on-screen buttons appear automatically. Best cash and jobs done are saved in local storage.

# Texas Hold'em

`games/texas-holdem/` is a no-limit Texas Hold'em sit-and-go tournament in a single HTML file.

- Play heads-up, 4-handed or 6-handed against AI players. Everyone starts with 1,500 chips, the blinds go up every 8 hands, and the last player with chips wins.
- Full rules: dealer button, blinds, minimum raises, all-ins, side pots and split pots. The best five-card hand is highlighted at showdown.
- Each AI player has its own style (tight or loose, passive or aggressive, how often it bluffs). They decide by simulating run-outs to estimate their chance of winning, then weighing that against the pot odds.
- Optional "Odds" readout shows your own chance of winning the hand. "Fast" speeds up the other players.
- Keys: F fold, C or Space check / call, R raise, A all-in, arrow keys to size the raise.

# Neon Breakout

`games/neon-breakout/` is a brick breaker in a single HTML file.

- 15 levels, with a boss fight every fifth level: the Warden, the Hydra and the Overmind. Bosses move, shoot at your paddle (a hit makes it sluggish for a moment) and the Overmind summons new bricks. After level 15 the levels loop, faster.
- Bricks: plain, tough (2 hits), hard (3 hits), steel (unbreakable), explosive (takes out its neighbours) and power-up bricks.
- Power-ups: multi-ball, wide paddle, lasers, slow ball, catch, fireball, extra life, and a narrow paddle to avoid. Breaking bricks without touching the paddle builds a combo multiplier up to x5.
- If you go nine seconds without breaking a brick, lightning starts taking them out for you, so levels don't drag on over the last few.
- Level editor: paint your own level, play-test it, and share it as a level code (`NB1:...`) that anyone can load.
- Controls: mouse, touch or arrow keys to move, click, tap or Space to launch, P to pause. High score and unlocked levels are saved in the browser.

# Star Swarm

`games/star-swarm/` is a vertical shoot-'em-up in a single HTML file.

- Three sectors of enemy waves (drones, fighters, kamikazes, turrets, spinners and cruiser mini-bosses), each ending in a bullet-hell boss with three phases: the Hive Queen, the Dreadnought and the Core. After sector 3 the game loops, harder.
- Your guns fire on their own. Power-ups upgrade them to five levels, add up to three homing missiles, give you a shield or an extra bomb. Bombs clear the screen of bullets and turn them into medals. Beating a boss earns an extra ship.
- Killing enemies in quick succession builds a chain multiplier up to x8, and medals are worth more while it lasts.
- Easy, Normal and Hard difficulty.
- Controls: mouse, or drag anywhere on a touch screen (your finger can stay below the ship), or the arrow keys with Shift to move slowly. X, B, Space, right-click or the BOMB button for bombs, P to pause. The high score is saved in the browser.

# Tank Duel

`games/tank-duel/` is a top-down tank battle in a single HTML file.

- Play against 1 to 3 computer tanks, or with 2 players on one keyboard (plus up to 2 computer tanks). Rounds go to the last tank standing, and a match is first to 3, 5 or 7 round wins.
- Every round gets a new symmetric map: steel walls that shells bounce off, brick walls that break after two hits, and bushes to hide in.
- Power-ups: rapid fire, triple shot, explosive shells (they blast through brick), shield, speed and repair. Each tank takes three hits.
- Computer tanks come in Rookie, Veteran and Ace. They find paths through the maze, shoot their way through brick, look for bank shots off steel walls and dodge incoming shells. Rookies reload slowly, aim badly and don't dodge.
- Controls: player 1 drives with W A S D and fires with Space or F. Player 2 drives with the arrow keys and fires with Enter or /. On touch screens there's a joystick and a fire button. P pauses. On a tall phone screen the arena turns portrait.

# Turbo Cup

`games/turbo-cup/` is a top-down racer in the style of Micro Machines, in a single HTML file. It uses the same car handling as Gridlock City.

- Four tracks: Harbor Loop, Canyon Run, Snow Ridge (slippery) and Neon Nights. Each race is three laps against five rivals.
- Championship: race all four tracks for points (10, 8, 6, 5, 4, 3) with standings after every race. Or pick any track for a quick race.
- Four cars to choose from (Furore GT, Stallion, Zippy, Cosmo) and three rival levels. Rivals brake for corners, swing wide into them, pull out to overtake and recover from crashes. Better rivals carry more speed through corners, and the pack eases off or pushes on to stay near you.
- Grass slows you down and tyre walls bounce you back. Cutting across the infield doesn't count as progress.
- Controls: arrow keys or W A S D, Space to handbrake and drift, P to pause. On touch screens there are on-screen buttons. Lap records and cups won are saved in the browser.

# Slug Wars

`games/slug-wars/` is a turn-based artillery game in the style of Worms, in a single HTML file.

- Teams of slugs take turns on destructible terrain, with a new layout every match. Pick one of seven maps or Random: Garden Island, Desert Mesa, Frozen Peaks, Archipelago, Candy Clouds, City Ruins and Lava Cave (which has a roof, so no air strikes, and lava instead of water). Explosions carve craters, knock slugs flying and can drop them into the sea. Slugs that run out of health pop, which can hurt their neighbours.
- Weapons: bazooka (pushed by the wind), bouncing grenade, cluster bomb, shotgun (two shots), baseball bat, dynamite, air strike and teleport. Crates parachute in with health or extra ammo.
- Each turn has a 45-second timer, with a few seconds to run after you fire. After a few rounds sudden death starts and the sea rises every turn.
- Play against 1 to 3 computer teams (Wobbly, Decent or Deadly aim), or pass and play with 2 to 4 players on one device. The computer plans its shots by simulating them through the terrain, wind included.
- Controls: arrow keys to crawl and aim, Enter to jump, hold Space to power up and release to fire, 1–8 or Q for weapons, click or move the cursor and press Space for air strikes and teleports, drag to look around, P to pause. On touch screens there are on-screen buttons.

# Bumblings

`games/bumblings/` is a puzzle game in the style of Lemmings, in a single HTML file.

- The Bumblings drop out of a hatch and keep walking, off cliffs and into water or lava if you let them. Give individual Bumblings jobs to get enough of them to the exit before time runs out.
- All eight classic skills: Climber, Floater, Bomber, Blocker, Builder (12-brick staircases; give the job again while it shrugs to keep building), Basher, Miner and Digger. The terrain is pixel-precise and destructible, except for steel, which can't be dug. Falls that are too high are fatal unless the Bumbling is a Floater.
- Ten levels that introduce the skills one at a time and then combine them, each with a limited number of each skill and a rescue target. Every level has been checked by a scripted solution, and none can be cleared without using skills.
- Release-rate dial, pause, fast forward, a two-click nuke, and a minimap to scroll the level. Unlocked levels and best results are saved in the browser.
- Controls: pick a skill, then click or tap a Bumbling. 1–8 pick skills, − and + change the release rate, P pauses, F fast-forwards, Esc opens the level menu, and the arrow keys or dragging scroll. Phones work best held sideways.

# Critter Karts

`games/critter-karts/` is a 3D kart racer in the style of Mario Kart, in a single HTML file. It draws with plain WebGL, with no libraries.

- Four tracks: Clover Meadow, Coconut Bay (piers and a jump over the sea), Frostbite Pass (slippery ice) and Starlight Way (a rainbow road with no railings). Each race is three laps with eight karts.
- Grand Prix over all four tracks for points, or a single race. Three speeds: Chill, Zippy and Bonkers.
- Eight critters with their own top speed, acceleration, handling and weight.
- Hold a drift until the sparks turn blue, orange or purple, then let go for a boost. Press the same button on a ramp, or in the air after one, for a higher jump and a boost when you land. Press the gas during the countdown (at about "1") for a rocket start.
- Eight items: soda, triple soda, bouncing acorn, homing bee, jam puddle, bubble shield, star and storm. Karts further back get stronger ones. Coins raise your top speed a little.
- Two players on one screen, split down the middle or across.
- Controls: arrow keys or W A S D, Space to jump and drift, E or Enter for items (hold back to throw behind you), P to pause, M to mute. With two players: player 1 uses W A S D, Space and E, player 2 uses the arrow keys, right Shift or / and Enter. Gamepads work too. On touch screens the kart drives itself and you steer with a slider. Best times and cups won are saved in the browser.

# Putt Island

`games/putt-island/` is 3D mini golf in a single HTML file, using the same small WebGL engine as Critter Karts.

- Nine holes across a beach, a sunset island and a volcano, with windmills, ramps, a water jump, sand, ice, bumpers, moving blocks, spinning bars, boosters and a wormhole.
- One to four players taking turns on one device, with computer players filling in (Relaxed, Steady or Sharp). They plan by simulating shots with the real ball physics.
- Water costs a penalty stroke, and you pick up after 8. Practise any hole on its own; best scores are saved in the browser.
- Controls: drag back anywhere and let go to putt. Turn the camera with the on-screen buttons, a right-drag or two fingers, and scroll or pinch to zoom. On a keyboard, left and right aim, hold Space for power, Q and E turn the camera.
- Holes are drawn as text maps in the `HOLES` list, so adding one is easy.

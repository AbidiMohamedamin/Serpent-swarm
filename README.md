# Serpent Swarm

A 2D top-down survival game where every segment of your snake is an auto-firing weapon.
One self-contained HTML file: plain JavaScript and Canvas 2D, no libraries, no external assets.
Music and sound effects are synthesized live with WebAudio.

## Play

- **Browser:** open `index.html` (or host it on GitHub Pages).
- **Android:** install `serpent-swarm.apk` (allow "install unknown apps"). It is a WebView wrapper around the same game.

## Controls

| Action | Keyboard | Gamepad | Touch |
|---|---|---|---|
| Steer | WASD / arrows | left stick / d-pad | drag anywhere |
| Shed tail (bomb) | Space | A | SHED button |
| Laser (costs 2 segments) | E | X | LASER button |
| Pause | Esc / P | Start | pause button |
| How to play | H | Y | menu |
| Mute / fullscreen | M / F | | |
| Watch the bot play | B | | menu |

## Modes

Open SELECT MODE on the title screen to see every mode with its rules and your best score, then pick one to play. Records are saved per mode.

| Mode | What changes |
|---|---|
| Classic | Survive 3:00, then kill the mini-boss. |
| Boss Rush | Start with 14 segments, boss at 1:00 with less health. |
| Endless | No boss; the swarm keeps ramping. Survival time adds to your score. |
| Laser Duel | Two bosses from the first seconds, no swarm and no rivals. The laser is free (no segments lost) with a 1.4 s cooldown. Kill both to win; faster wins score more. |
| Rival Hunt | No swarm, no boss, no Spitters or Spikes and no shed. Hunt 5 armoured, deadly rival snakes (touch one and you die): only the laser (costs 1 segment) hurts them, and they eat the orbs that rain on the arena and grow longer. One of them is an orange BRUTE: slow, huge, tough, never dodges, counts as 2 kills. |
| Rival Loot | No swarm, points only from orbs on the ground. Killing a rival drops ability pickups (laser charges, freeze, shield). Rivals can grab them and use them on you: red-line laser, freeze. Touching any rival kills you. Kill 5 to win. |
| Hard | Tougher swarm, rivals from 0:12, a faster and tougher boss. |
| Blackout | Classic rules in the dark: you only see a pool of light around your head. Enemies show as red eyes; lasers, blasts and the boss's landing ring light up the dark. |
| Collapse | The deadly border shrinks every 20 s (a white box and a minimap show the next size, 5 s warning). The closing wall crushes enemies. No boss: survive 3:00 to win. |
| Hot Potato | No weapons, no swarm. One snake carries a ticking bomb; touching any part of another snake passes it on (no tag-backs for 2 s, and the carrier is faster). Whoever holds it at zero blows up. Last snake alive wins. |
| Coil | No weapons. Kill a rival by closing a loop of your body around it (head inside, or half its body). Rival heads are deadly, their bodies are safe to cross, and rivals near your body get tangled and slow down. Orbs inside a loop are yours. Coil 5 to win. |
| Ghost Race | 25 gold gates in a fixed layout with deadly wall blocks. Race the clock; your best run is saved and replays as a ghost, with a split time at every gate. |
| Starving | You lose a segment every 2.4 s (faster once you are longer than 12). At zero you die. Food comes from orbs and kills. No boss: survive as long as you can. |
| Gravity Well | Classic plus a drifting black hole that pulls on everything. Enemies that fall in die; touching its core kills you. Flying close gives a speed boost. A second one appears at 1:30. |
| Light Cycle | No weapons. Every head leaves a glowing trail that kills for 4 s, your own included. Whoever drives into a trail crashes. Cut off 5 rivals to win. |
| Herder | Sheep run from your head and body: herd them into the pen in the middle. Wolves eat sheep; they fear your head and the laser (1 segment) kills them. Score = sheep penned in 3:00. |
| Juggernaut | You start huge (60 segments), slow and covered in maces that crush anything touching you. 5 waves of fast laser hunters: a beam on your head costs 5 segments, across your body 2. |
| Crown | One crown. Wearing it scores 1 point a second, but you are slower and everyone chases you. Touch any part of the wearer to steal it (rivals steal from each other too). First to 60 wins. At random moments the crown flashes red and turns into a 7 s bomb: nobody scores, the holder must touch someone to pass it, and if it blows up the holder loses half their points. |
| Infection | A rival turns purple and infects by touch; infected snakes are faster. Stay healthy for 2:00 to win. If you get infected, the others are cured and you have 45 s to infect them all. |
| Tail Thief | Touch the gold tail end of a snake to bite off 3 segments and add them to yours; rivals do the same. Longer snakes are slower. Longest at 3:00 wins. |
| Gem Nest | Carry gems (they slow you) to your nest to bank them. Touching a carrier steals 2 gems. Most gems banked at 3:00 wins. |
| Bounty | Each rival's bounty grows as it eats; laser it to cash in. Drive onto the LASER / SHIELD pads to buy gear. Cashing in raises your own bounty: at 30 they all hunt you. Last 3:00. |
| Bomb Party | Up to 3 bombs with hidden fuses (blue / yellow / red). Passing one onto a snake that already has a bomb cuts 3 s off it. Last snake standing. |
| Daily | 2-3 twists picked from the date (dark, shrinking, starving, black hole, fast, giant, rival pack, early boss, free laser), the same for everyone that day. The daily best resets each day. |

Modes are CONFIG overrides: add an entry to the `MODES` array near the top of the script.

## Experiments

New ideas live on the `experiments` branch (cone laser, boss health bar, laser-only growing rivals, ...). `main` stays the stable, shareable version.

## How it works

- Eat orbs to grow; new segments are Spitters (auto-fire) or Spikes (contact damage). Three Spikes in a row fuse into a Mace.
- Level up for cards, kill the rival snakes, survive until the mini-boss arrives at 3:00 and kill it to win.
- The arena edge, the boss and its walls are deadly.
- All tunables live in the `CONFIG` object at the top of the script.

## Rebuilding the APK

The APK is a minimal Android WebView app (`MainActivity.java` + manifest) with `index.html` bundled as an asset.
Build tools are not included in this repo.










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










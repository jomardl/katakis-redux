# Katakis Redux

A fan modification of **Katakis**, the C64 shoot 'em up by Manfred Trenz and Andreas Escher, with music by Chris Huelsbeck (Rainbow Arts, 1988).
It runs on an unmodified PAL Commodore 64 from an EasyFlash cartridge, on MiSTer and in VICE. The levels, enemy waves and music are those of 1988.
The bosses, explosions, animation, light and controls are new or reworked, and faults of the original are repaired.

<p align="center"><img src="images/title.png" width="640" alt="Title screen of Katakis Redux"></p>

Work in progress. This page shows the state of the game, there is nothing to download here.

**[The full list of changes](CHANGES.md)**, level by level, with the version each one appeared in.

## Plasma fire

Bosses burn away completely in plasma fire: 58 pictures from a fluid simulation, shown on up to 35 sprites. The fire lights up your ship as well.

<p align="center">
<img src="images/plasma_level01.gif" width="400" alt="The boss of level 1 burns away">
<img src="images/plasma_level07.gif" width="400" alt="The boss of level 7 burns away">
</p>
<p align="center">
<img src="images/plasma02.png" width="265" alt="Plasma fire in level 2">
<img src="images/plasma08.png" width="265" alt="Plasma fire in level 8">
<img src="images/plasma12.png" width="265" alt="Plasma fire in level 12">
</p>

## Bosses

All twelve bosses have new moving parts, up to 12 pictures of movement each. Most of them sway, change height, aim at your ship and fire three shots at once.
As they weaken they lose their armour in three stages, and gears, fans and circuit boards show underneath.

<table>
<tr>
<td align="center"><img src="images/boss01.png" width="280" alt="Level 1: The machine with the reactor"><br>1. The machine with the reactor</td>
<td align="center"><img src="images/boss02.png" width="280" alt="Level 2: The walker with the sickle"><br>2. The walker with the sickle</td>
<td align="center"><img src="images/boss03.png" width="280" alt="Level 3: The fish"><br>3. The fish</td>
</tr>
<tr>
<td align="center"><img src="images/boss04.png" width="280" alt="Level 4: The chip station"><br>4. The chip station</td>
<td align="center"><img src="images/boss05.png" width="280" alt="Level 5: The dinosaur tank"><br>5. The dinosaur tank</td>
<td align="center"><img src="images/boss06.png" width="280" alt="Level 6: The alien with eight tentacles"><br>6. The alien with eight tentacles</td>
</tr>
<tr>
<td align="center"><img src="images/boss07.png" width="280" alt="Level 7: The armoured creature"><br>7. The armoured creature</td>
<td align="center"><img src="images/boss08.png" width="280" alt="Level 8: The living organ"><br>8. The living organ</td>
<td align="center"><img src="images/boss09.png" width="280" alt="Level 9: The two heads"><br>9. The two heads</td>
</tr>
<tr>
<td align="center"><img src="images/boss10.png" width="280" alt="Level 10: The warrior with the beak"><br>10. The warrior with the beak</td>
<td align="center"><img src="images/boss11.png" width="280" alt="Level 11: The gun platform"><br>11. The gun platform</td>
<td align="center"><img src="images/boss12.png" width="280" alt="Level 12: The last alien"><br>12. The last alien</td>
</tr>
</table>

## Levels

The drawings of 1988 stay, and now they move: current runs through wires, lamps blink, lava glows, scrap burns, ice glints.

<table>
<tr>
<td align="center"><img src="images/level01.png" width="280" alt="Level 1: Asteroids"><br>1. Asteroids</td>
<td align="center"><img src="images/level02.png" width="280" alt="Level 2: Space station"><br>2. Space station</td>
<td align="center"><img src="images/level03.png" width="280" alt="Level 3: Pipe works"><br>3. Pipe works</td>
</tr>
<tr>
<td align="center"><img src="images/level04.png" width="280" alt="Level 4: Circuit board"><br>4. Circuit board</td>
<td align="center"><img src="images/level05.png" width="280" alt="Level 5: Junkyard"><br>5. Junkyard</td>
<td align="center"><img src="images/level06.png" width="280" alt="Level 6: Giant spaceship"><br>6. Giant spaceship</td>
</tr>
<tr>
<td align="center"><img src="images/level07.png" width="280" alt="Level 7: Machine world"><br>7. Machine world</td>
<td align="center"><img src="images/level08.png" width="280" alt="Level 8: Living cave"><br>8. Living cave</td>
<td align="center"><img src="images/level09.png" width="280" alt="Level 9: Machine city"><br>9. Machine city</td>
</tr>
<tr>
<td align="center"><img src="images/level10.png" width="280" alt="Level 10: Lava cave"><br>10. Lava cave</td>
<td align="center"><img src="images/level11.png" width="280" alt="Level 11: Ice cave"><br>11. Ice cave</td>
<td align="center"><img src="images/level12.png" width="280" alt="Level 12: The hive"><br>12. The hive</td>
</tr>
</table>

## Changes at a glance

**Ship and controls**
- Turns further when it climbs or dives, with light and shadow from a 3D model
- An enemy costs you the ship only where dots of both pictures really meet, no longer when their frames overlap
- Starts slower and gets faster in small steps, one per "S"
- A hit ship wails, coughs and falls in a trail of burning smoke, with a siren that runs down in pitch and a crackling electric arc

**Pickups and satellite**
- The pickup carrier is a spinning metal ball with glowing plates
- The nose cone destroys the carrier and leaves the pickup for you
- The smart bomb spares pickups
- A new satellite flies to the ship and docks by itself, and its second stage turns smoothly

**Explosions**
- Enemies burst into their own pixels, in the style of Dropzone, Defender and Berzerk, with a flash at the centre and debris that slowly goes out
- Cannons and other large ground enemies burn in plasma fire that turns to smoke

**Enemies and landscape**
- More pictures of movement for most enemies: walkers, meteors, ships, missiles, capsules
- Moving light in all 12 levels
- The dark cave wall of level 11 lets ship, enemies and shots stand out

**Title and ending**
- Both aliens beside the logo move
- The space station of the ending burns away in plasma fire, and the credits scroll over three layers of stars

**Speed and picture**
- A level loads in about 0.4 seconds, from disk it took about 14
- The line between playfield and panel no longer flickers, and bosses no longer tear sideways
- Stray characters in the background are repaired while the game runs
- The landscape fades to black and back in clean colours when a ship is lost. In 1988 it broke up into noise

**Repaired faults of 1988**
- Enemies that turned into a box of noise at a wall
- The credits that could hang, and F1 that stopped working after them
- A cannon that flashed up in the spinning ship of level 5
- A boss fight that could crash

Everything else, with numbers: [CHANGES.md](CHANGES.md).

## Technical data

| | |
|---|---|
| Machine | Commodore 64, PAL. On NTSC everything runs 20% faster, as in the original |
| Cartridge | EasyFlash, 1 MB |
| Joystick | As in the original |
| Players | 1, 2, or 2 as a team |

## Rights

This is an unofficial fan project without any commercial purpose. Katakis, its name, code, graphics and music belong to their respective owners.
It is not affiliated with or endorsed by them.

# Katakis Redux

> **Note:** I'm not sure about the copyright situation, so this stays up until someone objects.

A mod of **Katakis**, the greatest C64 shmup by Manfred Trenz and Andreas Escher, with epic music by Chris Huelsbeck (Rainbow Arts, 1988).
Tested on a stock PAL Commodore 64 (EasyFlash cartridge), FPGA and VICE. The levels, enemy waves and music mostly original.
Bosses, explosions, animation, light and controls are new or reworked, with original bugs fixed.

<p align="center"><img src="images/title.png" width="640" alt="Title screen of Katakis Redux"></p>

Work in progress. The latest cartridge is under **[Releases](https://github.com/jomardl/katakis-redux/releases)**.

**[The full list of changes](CHANGES.md)**, level by level, with the version each one appeared in.

## Plasma fire

Bosses burn away completely in plasma fire: 58 pictures from a fluid simulation, using 35 sprites. The fire lights up your ship.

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

All twelve bosses have moving parts, up to 12 frames of movement each. Bosses are generally harder to beat.
As they take damage they lose armour in three stages.

<table>
<tr>
<td align="center"><img src="images/boss01.png" width="280" alt="Level 1: The machine with the reactor"><br>1. The machine with the reactor</td>
<td align="center"><img src="images/boss02.png" width="280" alt="Level 2: The walker with the sickle"><br>2. Crab robot thing</td>
<td align="center"><img src="images/boss03.png" width="280" alt="Level 3: The fish"><br>3. Salmon Rushdi</td>
</tr>
<tr>
<td align="center"><img src="images/boss04.png" width="280" alt="Level 4: The chip station"><br>4. The chip fab</td>
<td align="center"><img src="images/boss05.png" width="280" alt="Level 5: The dinosaur tank"><br>5. The dinosaur tank?</td>
<td align="center"><img src="images/boss06.png" width="280" alt="Level 6: The alien with eight tentacles"><br>6. Half-assed alien (I might tweak this one)</td>
</tr>
<tr>
<td align="center"><img src="images/boss07.png" width="280" alt="Level 7: The armoured creature"><br>7. Another mollusc!</td>
<td align="center"><img src="images/boss08.png" width="280" alt="Level 8: The living organ"><br>8. Brain monster</td>
<td align="center"><img src="images/boss09.png" width="280" alt="Level 9: The two heads"><br>9. The two heads</td>
</tr>
<tr>
<td align="center"><img src="images/boss10.png" width="280" alt="Level 10: The warrior with the beak"><br>10. Nemesis the warlock?</td>
<td align="center"><img src="images/boss11.png" width="280" alt="Level 11: The gun platform"><br>11. The gun platform</td>
<td align="center"><img src="images/boss12.png" width="280" alt="Level 12: The last alien"><br>12. Final boss</td>
</tr>
</table>

## Levels

Level art is mostly the same but enhanced with animation and other excess.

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

## 1988 and Redux, side by side

The same spot in each level, with the map held still and the ship hidden. 1988 on the left, Redux on the right.

<p align="center"><img src="images/compare_level01.gif" alt="Level 1, 1988 and Redux side by side"><br>1. Asteroids (new light and shadow, nothing moves in this landscape)</p>

<p align="center"><img src="images/compare_level02.gif" alt="Level 2, 1988 and Redux side by side"><br>2. Space station</p>

<p align="center"><img src="images/compare_level03.gif" alt="Level 3, 1988 and Redux side by side"><br>3. Pipe works</p>

<p align="center"><img src="images/compare_level04.gif" alt="Level 4, 1988 and Redux side by side"><br>4. Circuit board: the chips are now the MOS 6510 and 6581 of the C64</p>

<p align="center"><img src="images/compare_level04b.gif" alt="Level 4 further on, 1988 and Redux side by side"><br>4. Circuit board, further on: MOS 6569 and 6526</p>

<p align="center"><img src="images/compare_level05.gif" alt="Level 5, 1988 and Redux side by side"><br>5. Junkyard</p>

<p align="center"><img src="images/compare_level06.gif" alt="Level 6, 1988 and Redux side by side"><br>6. Giant spaceship</p>

<p align="center"><img src="images/compare_level07.gif" alt="Level 7, 1988 and Redux side by side"><br>7. Machine world</p>

<p align="center"><img src="images/compare_level08.gif" alt="Level 8, 1988 and Redux side by side"><br>8. Living cave</p>

<p align="center"><img src="images/compare_level09.gif" alt="Level 9, 1988 and Redux side by side"><br>9. Machine city</p>

<p align="center"><img src="images/compare_level10.gif" alt="Level 10, 1988 and Redux side by side"><br>10. Lava cave</p>

<p align="center"><img src="images/compare_level11.gif" alt="Level 11, 1988 and Redux side by side"><br>11. Ice cave</p>

<p align="center"><img src="images/compare_level12.gif" alt="Level 12, 1988 and Redux side by side"><br>12. The hive</p>

## Changes

**Ship and controls**
- Turns further when it climbs or dives, with light and shadow from a 3D model
- More precise collision detection
- More balanced speed-up
- Your ship crashing is more dramatic

**Pickups and satellite**
- The pickup carrier is a spinning metal ball with glowing plates
- A new weapon flies to the ship and docks by itself, some enhanced animations.

**Explosions**
- Enemies explode into their own pixels, like Dropzone, Defender 
- Cannons and other large ground enemies get plasma / fire

**Enemies and landscape**
- More aninmation frames most enemies: walkers, meteors, ships, missiles, capsules
- Moving light effects
- The dark cave wall of level 11 has better visual contrast

**Title and ending**
- Aliens animated
- The space station of the ending burns away in plasma fire, and the credits scroll over three layers of stars

**Speed and picture**
- Level loads in about 0.4 seconds
- The line between playfield and panel no longer flickers, eliminated boss tearing
- Stray characters in the background repaired during runtime
- The landscape fades to black and back in clean colours when a ship is lost. Original had noise.

**Fixed bugs+*
- Enemies that turned into a box of noise at a wall
- A boss fight crashes (rare, but happened)

Everything else, with numbers: [CHANGES.md](CHANGES.md).

## Technical data

| | |
|---|---|
| Machine | Commodore 64, PAL. On NTSC everything runs 20% faster, as in the original |
| Cartridge | EasyFlash, 1 MB |
| Players | 1, 2, or 2 as a team |

## Rights

This is an unofficial fan project without any commercial purpose. Katakis, its name, code, graphics and music belong to their respective owners.
It is not affiliated with or endorsed by them.

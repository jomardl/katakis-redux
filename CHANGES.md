# Every change in Katakis Redux

Compared with Katakis for the C64 (Rainbow Arts, 1988). State: v65, 28 December 2026. The numbers in brackets are the version in
which a change first appeared. "Cartridge" marks what only the EasyFlash version has.

## Cartridge

- Runs from an EasyFlash cartridge of 1 MB (all 1024 KB used). Working on disk version and Tapecart maybe.
- The disk version will lack effects marked "cartridge".

## Title screen

- Both aliens beside the logo move.

## Ship

- Turns further when it climbs or dives, drawn from a 3D model. (v5)
- New light and shadow on the hull, and its two halves change colour with the tilt: dark while climbing, bright while diving.
  Player 2 has its own set. (v10)
- When it is hit: a siren wails, the ship tries to stay in the air, coughs twice, gives out, and drops into a plasma fireball.
  About 3 seconds, music paused. The original had a plain explosion. (v11 to v13, cartridge)
- Falling, it trails burning smoke: 25 pictures from a fluid simulation. The two sprites of the ship keep one set of colours meanwhile, so no
  line shows between them. Before, flames in two colours sat on the tail. (v43)
- The siren wails three times, each time lower, and then runs down until it is a growl (760 to 45 Hz). It replaces the beep of two notes. (v53)
- With the siren you hear an electric arc: a 100 Hz buzz that breaks up at random into noise and silence, and a whoosh of fire at the hit,
  at each cough and for the fall. (v48, v50)
- The jet engine sound is switched off for now. (v43)
- Speed: starts slower than original -- on purpose, and it builds up in small steps. At the start and after a lost ship 1.5 pixels per frame
  (75 per second on PAL). An orange "S" adds 0.25, up to 3 (150 per second) after six of them. A brown "S" takes 0.25 off, never below the
  start, as in 1988. There it was 2 at the start, 3 after the first "S" and 4 after the second (100, 150 and 200 per second). (v52, cartridge)
- Accurate collision detection (v47 +)
- The ship breaks up when it is hit: three booms while it falls, the hull glows and cracks, breaks in two, and 16 plates tumble apart. Then the
  fireball with three deeper booms. This replaces the siren and the electric arc. (v64, cartridge)
- The area where the ship can be hit is 2 pixels smaller than its picture on every side. Bosses, landscape and shots now cost you the ship only
  where dots really meet, as enemies do since v47. (v64, cartridge)
- The nose cone stays in its place at the edges of the screen. It used to sink or rise by up to 4 pixels, and its laser came out one row off. (v64, cartridge)
- The nose cone's laser also shows and hits when the ship is close to the right edge. It used to be drawn and wiped off in the same frame there.
  The same goes for a cone behind the ship near the left edge. (from 1988, repaired in v65, cartridge)

## Pickups and satellite

- The craft that brings the pickups is a spinning metal ball with glowing plates, see level 1. What it carries, how it flies and how much it takes are those of 1988. (v44, spin, size and pulse in v53)
- The second powerup nose-cone turns smoothly, in front of the ship and behind it: 8 pictures where 1988 had 4, two of them the same. The
  three different ones of 1988 are still among them. The cartridge brings each picture in when it is needed, because the memory
  has room for 4. (v51)
- A new satellite flies to the ship and docks by itself. In the original it drifted until you touched it or pressed SPACE. I might add that back.
  Throwing it and calling it back work as before. (v8+)
- The speed pickup always makes you faster while you are at the lowest speed. In the original it could be "slower" there, which did
  nothing, so the pickup seemed broken. At higher speeds it is still random. (v18, cartridge)

## Explosions (cartridge, all levels)

- Enemies burst into their own pixels, in the style of Dropzone, Defender and Berzerk. Every coloured dot gets its own speed. (v1+)
- A short white and yellow flash at the centre. (v3+)
- The dots slow down, spread wider and go out one by one as dark debris. (v4)
- Large bursts cover four sprites, and up to four large and four small ones run at once.
- Cannons and other large ground enemies in levels 1, 5, 7 and 12 burn in plasma fire that turns to smoke. The two halves of the
  level 5 cannon burn together. (v15, v16)
- Bosses burn in plasma fire: 58 pictures from a fluid simulation, shown on up to 35 sprites. The fire also lights the ship.
  The whole boss burns away and nothing is left of it. (v6, v9, and the redrawn bosses since v34)
- Kept as in the original, on purpose: the explosions of the walkers, the pickup carriers, and bosses that fly past while the level scrolls.

## Bosses (cartridge)

- **They lose their armour as they weaken.** At 3/4, 1/2 and 1/4 of their strength the boss shakes, and a plate is gone. Under it
  are gears, fans, coils and circuit boards. The gears and fans turn. The living bosses have the same machinery under their skin. From the third stage
  whole pieces are missing: horns, guns, a leg, branches. Three stages, three or more holes per boss. A new fight starts with whole armour.
- **It glares when a piece comes off.** The whole boss lights up three times: white, orange, yellow, then red while it cools down, together
  about half a second. At a normal hit only one of its colours turns white. The blast lights the ship as well, because all sprites share two
  greys. (v54)
- Before, each boss had one damaged picture at half strength.
- **Steady movement.** In v53 the bosses of levels 1, 2 and 4 shook 3 lines up and down without end, because they never quite reached the
  height they were flying to. And their moving parts stuttered: a picture stayed for 4 frames, then 6, then 5, because the holes in the armour
  take time to draw. Now each boss has one rhythm per armour stage, a little slower with every stage. Ten of the twelve keep it nearly
  exactly. In levels 5 and 10 a picture still comes 1 to 3 frames late now and then: these two have the least time left. (v54)
- **No more loose dots around a boss.** Four causes, all repaired:
  - Every hit drew a ring of sparks into the landscape. The boss stands in front of the landscape, so only bits of it showed around the boss and through
    its gaps. This is how the original did it too. A shot that hits now disappears, and the boss flashes as before.
  - Shots that flew behind the boss showed through its gaps. They disappear too, and the landscape under them comes back.
  - Under the bosses of levels 3, 6, 7 and 11 a line of dots moved along that belonged to no part of them. (since these bosses were redrawn)
  - Single dots that belonged to nothing are gone from the drawings of all twelve.
- Behind the tank of level 5 stood three white skulls in the landscape. They looked like parts of the boss, and are now scrap metal.
- **They fire as in 1988 again, with the aimed shots on top.** Ten bosses, levels 2 to 5 and 7 to 12, have their own shot patterns of 1988 back: up to 263 shots in 12
  seconds, where it was 17 to 27 before. (v63)
- **Dead shots no longer stay on the screen**, where they stopped the shots of the ship. (v63)
- Strength, music and the number of hits are unchanged.

## Level 1

Meteors, cannon, capsule, dart and boss are modelled in 3D, lit from the upper left, then reduced to C64 dots. (v28, capsule and dart again in v29)
The star and the claw ship went back to the drawings of 1988 in v29, with extra pictures added. The 3D versions of v28 lost their shape at this size.

| enemy |  before | now |  changed |
|---|---|---|---|
| Three-bladed star | 6 | 7 | Original drawings, one size added in between, so it grows and shrinks more evenly |
| Capsule | 4 | 6 | Redrawn: a light ring swings up and down around the glowing ball, the outline stays the same |
| Claw ship | 7 | 9 | Original drawings, two added where the roll used to jump. Rolls back and forth as in 1988 |
| Ring meteor | 4 | 6 | Turns, with rounded light and shadow |
| Boulder, cross, pebble | 1 each | 4, 3, 3 | They tumble now. They were still pictures |
| Single rock chunk | 1 | 1 | Redrawn |
| Cannon | 5 | 5 | Redrawn: heavier barrel, base and lamp |
| Pickup carrier (all levels) | 1 | 8 | New in v44, a metal ball in two halves, modelled in 3D. Since v45 it is a clean, round ball without the four aerials of 1988. Since v47 the light is modelled again: a bright side, a chequered step, a dark side and a second light from behind on the far edge. The first orb of level 1 comes 27 columns later, because small star craft kept flying right behind it and stuck out like aerials. Since v53 it fills a whole sprite, 24 x 21 dots (about 15% wider), and turns fast: glowing plates and metal plates with a bright edge run round it while the light stays in place. The glow pulses through the colours of the full-power nose cone of 1988 |
| Dart (all levels) | 6 | 6 | Redrawn: red above, dark below, light wing edges, so you can see the roll |

- **Landscape:** asteroids, spires and cliffs have a lit side and a shadow side. Outlines, map and collisions are unchanged, so it plays the same.
- **Enemy waves, positions, speed, strength and shots** are those of the original.

### Level 1 boss (cartridge)

- Same idea as the original machine (ribbed shell, pistons, blue canister), redrawn as a 3D model.
- Moves all the time: 12 pictures in which the shell curls, the pistons pump and plasma runs through the canister. The original boss had one
  picture per sprite.
- The eye follows your ship and blinks.
- The red reactor is the weak spot. It loses its armour in three stages, see Bosses.
- **New behaviour:** it sways, changes height, aims two guns in turn and fires three shots at once from the lower gun. It shoots faster once damaged.
  Strength and music are the original's.

**Mistake in v28 to v30, repaired in v31:** the new enemies of level 1, and the claw ship and ground gun of level 2, stood still in one picture.
In level 1 all pickup carriers also held the same pickup. Now they move, and the carriers hold what they held in 1988.

## Level 2 (v30)

- **Station:** the drawing of 1988 stays. Its bare white plates have seams, rivets, hatches, warning lamps and the number 02. The dark
  edges have lit windows that go on and off, and masts with a blinking red lamp stand on the roofs. The masts are only decoration: you fly through them.
- **Tunnel:** current runs through the blue and red wires. Wires and city lights stay about 20 columns longer before they fade out for the boss. (cartridge)
- **Claw ship:** the smoother roll of level 1, 9 pictures instead of 7.
- **Ground gun:** its eye lights up and goes out again, 4 pictures instead of 1.
- Pickup carrier and dart as in level 1. The brown walkers and grey mushrooms were redone in v42. The green domes are still the original's.
- Enemy waves, positions, speed, strength and collisions are those of the original.

### Level 2 boss (cartridge)

- Head, armour and arm are the original drawing, dot for dot. New are the parts that move, in 12 pictures:
  five legs that walk (a 3D model) and the sickle, which swings.
- A pupil follows your ship, and it blinks. The mouth glows before it fires.
- It loses its armour in three stages, see Bosses.
- **New behaviour**, as in level 1: it sways, changes height, aims shots from the sickle and the jaw, and fires three at once from the mouth. The weak spot is at
  the height of the eye. Strength and music are the original's.

## Level 3 (v31)

- **Landscape:** the drawing of 1988 stays. Energy runs through the yellow pipes, the gems of the big ships and the lamps of domes and
  modules go on and off. (cartridge)
- **Arrow ship:** turns round in 9 pictures instead of 5.
- **Heavy cannon:** its coils charge up, 3 pictures instead of 1. The plasma bolt ripples, 4 pictures instead of 1.
- The lift platforms are still the original's. The walkers and grey mushrooms were redone in v42.
- Enemy waves, positions, speed, strength and collisions are those of the original.

### Level 3 boss, the fish (cartridge)

- The drawing of 1988, with new moving parts in 12 pictures: the jaw opens and closes, the turbine in the belly turns, light runs over the rings of the neck,
  the engine at the back glows and three valves pump. The original boss had one picture per sprite.
- It loses its armour in three stages, see Bosses.
- **New behaviour**, as in levels 1 and 2: it sways, changes height, aims its shots and fires three at once. The weak spot is the mouth.
  Strength and music are the original's.

## Level 4 (v32)

- **Circuit boards:** the drawing of 1988 stays. Signals run through the tracks and the cables. The red LEDs light up one after the other,
  the lamps in the chips blink. (cartridge)
- **New detail:** the four large chips are marked MOS 6510, 6581, 6569 and 6526, the processor, sound, picture and I/O chips of the C64.
- **Green ship:** a pulse runs from its middle to the edge, 4 pictures instead of 1.
- **Large red ships:** light sweeps over the hull and the engines flicker, 3 pictures per half instead of 1.
- **Blue ship:** stripes of light run over it, 4 pictures instead of 1.
- **Flying LED:** lights up and goes out, 3 pictures instead of 1. **Small loose chips:** their pins move, 2 pictures instead of 1.
- The two halves of the large chip, the lightning and the shared enemies are still the original's.
- Enemy waves, positions, speed, strength and collisions are those of the original.

### Level 4 boss, the chip fab (cartridge)

- The drawing of 1988, with new moving parts in 12 pictures: the aerial turns, plasma rises in the three tubes, the ball of the gun charges, light runs over
  the dome, the gripper opens and closes and the coils of the engine glow. The original boss had one picture per sprite.
- It loses its armour in three stages, see Bosses.
- **New behaviour**, as in the levels before: it sways, changes height, aims its shots and fires three at once. The weak spot is the red core.
  Strength and music are the original's.

## Level 5 (v33)

- **Junkyard:** the drawing of 1988 stays. 18 fires of two sizes burn on the scrap, in 16 pictures: a fluid simulation like the plasma, with
  yellow flames, red tips, dark smoke and glowing scrap below. (v34) Lights run through the wrecked towers, the red warning lamps blink
  and the metal of the crashed ships glints. (cartridge)
- **The destroyed city, new artwork:** ruins stand where the towers stood: snapped office blocks with shell holes, bare steel skeletons, leaning towers. Behind them the
  skyline of the dead city in front of a burning horizon, which you fly through. The scrap is concrete grey now instead of light blue. Only the fires
  move, 22 of them: the lights and lamps on the buildings are gone. Some ruins are one to three characters wider than the old towers. (v61, cartridge)
- **Red gliders:** their lamps and the glint on top blink, 2 pictures instead of 1.
- **Spinning ship:** a mistake of 1988 is repaired. One of its pictures was a piece of a cannon, which flashed up once per turn.
  Its real front view was in the game but never shown.
- The red ball, the propeller and the biting skull already moved well and are unchanged. So are the cannons.
- Enemy waves, positions, speed, strength and collisions are those of the original.

### Level 5 boss, the dinosaur thing (cartridge)

- The drawing of 1988, with new moving parts in 12 pictures: the tracks run, ten wheels turn, and the jaw opens and closes. The eye glows red and follows the ship.
  The original boss had one picture per sprite.
- It loses its armour in three stages, see Bosses.
- **New behaviour:** it rolls forwards and backwards, aims its shots and fires three at once. It stays on the ground, as in 1988. The weak spot is the mouth.
  Strength and music are the original's.

## Level 6 (v35)

- **Giant spaceship:** the drawing of 1988 stays. Light runs along the blue pipes and the yellow engine bars, signals flash through the circuits,
  lights go on and off behind the windows, the red lamps blink and the chain in the hangar moves. (cartridge)
- **Arrow ship:** it turns round in 9 pictures instead of 5.
- **Turbine:** redrawn with clean blades, 6 pictures instead of 3.
- **Capsule:** light runs round its hull, 4 pictures instead of 1.
- **White beams:** they pulse, 2 and 3 pictures instead of 1.
- **The two blue fighters (second boss):** light runs back through the coils of their engines. Drawing, behaviour and explosion are those of 1988.
- The green machines with chains (first boss) and the spinning diamond are unchanged. The diamond already had 8 pictures.
- Enemy waves, positions, speed, strength and collisions are those of the original.

### Level 6 last boss, green alien (cartridge)

- The body is the drawing of 1988. The arms used to stand still and were cut off at the edge of the picture. Now eight tentacles with real tips sway
  like in water, in 12 pictures. The maw opens and closes in 12 pictures instead of 4.
- It has an eye that follows the ship and blinks. The original had none.
- **New body, more tentacles:** a rounded 3D model with wet skin, boils, veins and dripping slime, and 13 tentacles. Nine hold on to the hangar, four feel around. The eye is
  smaller, deep under its brow, and throbs like an ember. (v61)
- **It spits its stream of slime again**, as in 1988: straight ahead, 150 drops in 12 seconds. This replaces the aimed shots and the three at once. (v62)
- **It sits at the rear of the giant ship**, where 1988 put it, and the map stops there. (repaired in v60)
- **New behaviour**, as in the levels before: it aims its shots and fires three at once from the maw. The weak spot is the maw.
  Strength and music are the original's.
- With 2 players, the pictures of the two earlier bosses are put back when the turn changes, because the alien uses their memory.

## Level 7 (v36)

- **Machine world:** the drawing of 1988 stays. The coils heat up and cool down, belts run, dashes chase each other round the reactor frames, the
  green lamps and the eyes of the machines glow, and the small displays count. (cartridge)
- Corrected in v37: in v36 light pulses tore the red web in the background apart. The original already moves this web at its own speed, for
  depth, and it does so undisturbed again.
- **Beetles:** light runs over their shells, 4 pictures per direction instead of 2.
- **Cross turrets:** the core glows and sparks run along the aerials, 4 pictures instead of 1.
- **Missiles:** they fly with a burning engine, 3 pictures instead of 1.
- The turning cannons and the missile's turn already moved well and are unchanged.
- Enemy waves, positions, speed, strength and collisions are those of the original.

### Level 7 boss, mollusc (cartridge)

- The drawing of 1988, with 12 pictures of movement: the legs paddle in a wave, the jaws work and the feelers sway.
- The eye socket was empty. It has a red eye now that follows the ship and blinks.
- It loses its armour in three stages, see Bosses.
- **New behaviour**, as in the levels before: it sways, changes height, aims its shots and fires three at once. The weak spot is the eye.
  Strength and music are the original's.

## Level 8 (v37)

- **Living cave:** the drawing of 1988 stays. Thoughts run through the folds of the brains, light runs along their bands and down their chains, the
  green spirals turn, slime runs down and the red throats work. (cartridge)
- **Bubbles:** light runs round the large ones, 7 pictures instead of 5.
- **Worms:** the head bites, 3 pictures instead of 1.
- **Capsules:** something swims in them, 3 pictures instead of 1.
- **Flying machine (first boss):** its engine flickers. Drawing, behaviour and explosion are those of 1988.
- The brains with legs, the jaws and the tadpoles already moved well and are unchanged.
- Enemy waves, positions, speed, strength and collisions are those of the original.

### Level 8 last boss, brain (cartridge)

- The drawing of 1988. In the original only its colour changed. Now it beats like a heart in 12 pictures, two beats and a pause, and with every beat
  blood runs up and down through its arteries.
- An eye opens in it that follows the ship and blinks.
- It loses its armour in three stages, see Bosses.
- **New behaviour**, as in the levels before: it sways, changes height, aims its shots and fires three at once. The weak spot is the eye.
  Strength and music are the original's.

## Level 9 (v38)

- **Machine city:** the drawing of 1988 stays. The windows go on and off one by one, red lamps chase each other, the blue eyes of the towers look
  round, lifts run in the shafts, the green meters move and the aerials send. (cartridge)
- **Red walkers:** light runs over them while they walk, 4 pictures per direction instead of 2.
- **Orange ships:** light runs along the hull, 4 pictures instead of 1.
- **Red walkers at a wall:** they turn round and walk back. In 1988 they became a box of noise there. (v56)
- The jaws and the green trails are unchanged.
- Enemy waves, positions, speed, strength and collisions are those of the original.

### Level 9 boss, the two heads (cartridge)

- The drawing of 1988. Each jaw opens and closes in 10 positions instead of 4. The new ones are calculated from the old ones.
- Both heads have eyes that follow the ship and blink. The red one glows.
- It loses its armour in three stages, see Bosses.
- **New behaviour**, as in the levels before: it sways, changes height, aims its shots and fires three at once. The weak spot is the open mouth.
  Strength and music are the original's.
- **The second head** comes back alone afterwards, as in 1988, now with the red eye. Its behaviour and strength are unchanged.

## Level 10 (v39)

- **Lava cave:** the drawing of 1988 stays. The lava glows on the rocks around it, current runs through the wire mesh, the dishes send, light runs through
  the pipes, the yellow gauges move and the lamps of the machines blink. (cartridge)
- **Electric gates:** the sparks jump, 4 pictures instead of 1.
- **Blue craft:** light runs over the hull and the drive flickers, 4 pictures instead of 1.
- **Bubbles:** they grow as in 1988 and then shimmer, 4 pictures instead of 1.
- **The machine that flies past:** its fire flickers and its core pulses.
- The yellow heads and the turning rings are unchanged.
- Enemy waves, positions, speed, strength and collisions are those of the original.

### Level 10 boss, nemesis the warlock? (cartridge)

- The drawing of 1988. The gun has 9 positions instead of 3, the head 7 instead of 3. The new ones are calculated from the old ones.
- **The gun aims at your ship.** In 1988 it moved up and down without looking. The shots come out of the muzzle, wherever it points.
- **It appears out of nothing**, flickering in white and red, as in 1988.
- **New behaviour:** it changes its place in the same way, about every 4 seconds, and every 3 seconds once half its strength is gone. It also fires three
  shots at once from the beak. It does not sway like the other bosses, because it stands on its feet.
- It loses its armour in three stages, see Bosses.
- The weak spot is the head. Strength and music are the original's.

## Level 11 (v40)

- **Ice cave:** the drawing of 1988 stays. Light glints on the ice, in five groups one after the other. Light runs through the green pipes and the coils,
  the red lamps and the panels of the machines blink, the domes look round, a reflection runs over the yellow plates and the mines pulse. (cartridge)
- **The web on the cave wall is dark now**, black on blue. In 1988 it was cyan on blue, as bright as the ship, and ship, enemies and shots drowned in it.
  The ice, the machines and the way through are the same. (v56)
- **Darts and rockets:** light runs along the metal and their fire flickers, 4 pictures instead of 1.
- The turning ice stars, the rolling balls and the jaws are unchanged.
- Enemy waves, positions, speed, strength and collisions are those of the original.

### Level 11 boss, the gun thing (cartridge)

- The drawing of 1988. New: the clamp in the middle opens and snaps shut.
- **The guns kick back in the very moment they fire**, in 5 steps. They take turns and aim at your ship.
- The rows of windows and the lance in the middle glow red and flash with every shot. In 1988 everything was grey.
- It loses its armour in three stages, see Bosses.
- **New behaviour**, as in the levels before: it sways, changes height, and fires three shots at once from the lance. The weak spot is the lance.
  Strength and music are the original's.

## Level 12 (v41)

- **The hive:** the drawing of 1988 stays, with its green rain. The yellow rings of the towers light up in turns, light runs over the glass rails and the bulbs,
  energy falls through the yellow bars and climbs the arch, green eyes between the bones close and open, the green stings glint, and the skull in the ceiling
  chatters its teeth. (cartridge)
- **New light in the hive:** every rib, barrel and pod is shaded as a round body under one light from the upper left. The flashing is gone. The pods breathe slowly together and the
  highlight on them follows, and the skull still chatters its teeth. (v61, cartridge)
- **Eggs:** they throb before they open, and in the open egg something moves. In 1988 they stood still before and after.
- **Tadpoles:** the tail beats in 8 pictures instead of 4.
- **Bubbles:** they wobble once they are grown. In 1988 they stood still.
- The brains under glass are unchanged.
- Enemy waves, positions, speed, strength and collisions are those of the original.

### The last boss, another alien (cartridge)

- The drawing of 1988. The head moved between two positions, now there are pictures in between, and the horns, jaws and neck move with it.
- **The second mouth shoots out and bites in the very moment it fires.** Its pictures are those of 1988.
- New: the claw in front swings when the second shot comes, and a heartbeat glows through the ribs.
- It loses its armour in three stages, see Bosses.
- **New behaviour**, as in the levels before: it sways and fires three shots at once from the throat, which is also the weak spot. It stays at one height, because
  it fills the screen.

## Shared enemies and ending (v42)

- **Walkers (levels 2, 3, 7, 11):** 8 pictures per step instead of 4, in the same time. In one of the four pictures of 1988 the walker stood on no leg
  at all, now both legs are always there. Drawing, speed and explosion are the original's.
  When one turns round at a wall it walks back facing that way, also with 8 pictures (4 in level 7). (v56)
- **Grey mushrooms (levels 2, 3, 4, 6, 7):** while the head rocks, a light climbs up and down through the rings in the neck.
- **The space station in the ending lives:** a glow runs over it while your ship flies away. (cartridge)
- **It burns away in the plasma fire of the bosses, at double size.** In 1988 a few simple shapes covered it and the screen flashed white. The fire eats the station
  piece by piece, it shakes, and only the stars are left. (cartridge)
- **Credits:** three layers of stars move behind the text, and the lines come out of the dark and fade away again at the top. (cartridge)
- A line for the Redux version follows the original names. All the texts of 1988 are still there.

## Picture and speed

- **Cheaper boss animation (v40):** a part of a boss that has not changed is no longer copied again. In a test of all twelve redrawn bosses no frame of a
  fight came late once the map stood still. (cartridge) That missed the fault under v43 below.
- The line between playfield and status panel no longer flickers. In busy scenes the original switched too late in up to 70% of the frames.
  Afterwards: 0 of 4,357 checked. (v1)
- Bosses no longer tear sideways. (v1)
- **No more flickering line between the parts of a boss (v41).** One row of dots could show the wrong shape for a moment when your ship was level with it.
  The program that switches the shapes started too late on certain screen lines. It now starts one line earlier and waits more precisely.
  Compared dot by dot: 0 faults in 300 frames for each of the twelve bosses.
- The scroll step every 8 pixels takes about 4,000 processor cycles less. That is what makes room for the effects. (v1, cartridge)
- **No more straight row of dots at the top of the stars.** The picture changes from the score line to the landscape on one exact screen line. When the
  program was busy, about one picture in a hundred changed too late, and the first line of the landscape showed the wrong characters. Easy to see
  in space, at the start of level 2. It was in the original too. The program now starts one line earlier and waits for the right moment:
  0 late in 4,500 pictures of levels 2, 5 and 8. (v58, cartridge)
- **Music starts at once in levels 3, 7 and 11.** They share a song whose first 5.5 seconds were silent, in the original too. The song now
  starts where you can hear it, the notes are unchanged. (v58)
- Music is the original's. The ship is slower than in 1988 on purpose, see Ship.

## Fixed faults of the original

- The level unpacker could put one byte in the wrong place. (v1)
- An enemy whose animation ran longer than its list of pictures showed random memory, a box of noise. Now the last picture stays. (v56)
- The spinning ship of level 5 showed a cannon once per turn. (v33)
- A boss fight could crash if an interrupted program had a certain value in a register. (cartridge and disk)
- After a game the credits page could hang, and F1 no longer worked. (cartridge)

- **The landscape goes dark and comes back in a clean fade**, when a ship is lost and between two levels. In 1988 it broke up into noise and
  came back out of noise. Three tiles never went away and stayed as white blocks, most of them in level 2. In level 2 also 6 to 10 tiles
  came back incomplete, and in level 3 45 dots were missing. Now only the colours change, in 8 steps, and the drawings stay whole.
  The noise of 1988 is still in v54. (v55, all levels, cartridge)

## Bugs in earlier Redux versions, fixed

The first ones were found in a test on MiSTer and a real C64:

- **Title screen and its music ran slowly.** The program waited for one exact line of the picture. When the graphics chip held the processor up at that
  moment, the line had passed and it waited a whole picture for the next one. It now also goes on when the line was missed. (since v28)
- **Entering a name in the high score list destroyed the screen.** The system read the letters from the tape deck, because the game uses the memory cell
  for the input device itself. (in every cartridge version)
- **Losing a ship could freeze the game.** When the screen scrolled one step in the middle of the explosion, it switched off the cartridge page
  the explosion was running from. (since v11)
- **Stray characters in the background**, in all 12 levels, most of them in level 2. Shots, bullets and sparks are characters of the landscape and
  each one puts back what was under it. When the picture scrolled in between, or two met, it went back in the wrong place, and a hit on an
  enemy left a hole. Partly from 1988. Now a small program compares the picture with the map, line by line, whenever the C64 has
  nothing else to do, and repairs what is wrong. It takes no time from the game. In the same test flight of about a minute the number of
  wrong places went from 97 to 0 in level 1 and from 135 to 0 in level 2. (v54)
- **The tunnel of level 2 filled up with solid red and blue blocks.** The counter that turns the pickup carrier sat in a memory place that the
  program of level 2 also uses, to find the drawings of the wires. So the wires were mixed with random memory. In a test flight up to
  464 dots were wrong, now none. The four counters concerned have places of their own, away from what the levels use. (since v53, repaired in v55)
- **Score line and panel were garbled behind GAME OVER.** The picture stopped at a moment when the settings of the landscape were on. Now those
  of the panel are chosen on purpose. (in v43 to v54, perhaps earlier Redux versions too, repaired in v55)
- **Walkers became a box of noise when they turned round at a wall**, in levels 2, 3, 7 and 11. The pictures of a walker to the right had been taken for
  unused, and their place was given away. The turned pictures now lie in the cartridge and are copied when the level starts.
  (since v42, repaired in v56)
- **The missiles of level 7 became a box of noise** after a few frames of straight flight. (since v36, repaired in v56)
- **The last boss of level 6 came loose from the giant ship.** The map did not stop at the hangar wall but ran on through the ship, which cost you
  yours. Now it stops at the same column as in 1988 and the alien stays in its place. (since v35, repaired in v60)
- **Level 6 could hang.** Its second boss flies past. If you shot it down on the way, the last boss disappeared the moment it came
  and the level never ended. In 1988 the last boss then came already beaten. Now you fight it as usual. (since v35, repaired in v51)
- **The nose cone stayed on the screen while the ship burned.** It goes away with the hit now.
- **Shooting a new enemy in its very first frame could crash the game** in the levels with burning cannons (1, 5, 7 and 12). (since v15)
- **Bosses stumbled:** for a moment the picture tore and the fight ran at half speed, up to 37 times per minute and a half of play. Same cause as the slow title. Seen in levels
  3, 6, 7, 8, 10 and 11, gone in the same test afterwards. (since v41)

Fixed in v58:

- **Entering a name in the high score list crashed the game** if a boss had burned before. The plasma fire uses memory that the system needs for the
  keyboard. The title screen now puts the right values back. (since about v32)
- **A rare freeze in crowded levels, seen in level 12.** An enemy that left the screen at the bottom could take the registers of the graphics chip for one
  of your shots and "explode" there, which switched the picture off. Now nothing below the playfield counts as a hit. (from 1988)

Earlier ones:

- If your laser was on screen when a boss caught fire, a row of wrong characters stayed in the landscape. The fire and the laser used the same
  piece of memory. (in v6 to v31, repaired in v32, all levels)
- Enemy animations that stood still in v28 to v30: see level 1. (repaired in v31)
- **Fire at the end of the credits started a garbled level** instead of the title screen. The program of 1988 called the disk loader there.
  Now the title comes back and a new game can start. (in every cartridge version before v42)

- The redrawn bosses of levels 1 to 5 burned down to a skeleton. It covered most of the plasma, and to make room for it the fire was cut into
  pieces that stood in the wrong places. The skeletons are gone and the plasma is whole again. (in v28 to v33, repaired in v34)

## Protection against freezes (cartridge)

- An enemy killed in the middle of the collision check can no longer damage the program. (v2)
- In crowded scenes, enemy movement can no longer pile up and freeze the scrolling. Seen in level 12.
- The parts of an exploding boss can no longer interrupt themselves.

## Where the original is still ahead

- High scores don't save yet
- NTSC is blazingly too fast (I kind of like it)

## Compared with 1988, side by side (v43)

Both games played by the same random joystick, 9,000 frames per level, all 12 levels, PAL. Speed of the ship, speed of the enemies and
the number of enemies on screen agree. (That was v43. Since v52 the ship is slower on purpose, see Ship.) Average number alive at once, 1988 and now:

| Level | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1988 | 3.32 | 3.01 | 1.68 | 2.68 | 4.55 | 2.46 | 3.70 | 4.02 | 2.13 | 3.12 | 3.31 | 5.41 |
| Redux | 3.26 | 3.12 | 1.85 | 2.60 | 4.67 | 2.46 | 3.70 | 4.11 | 2.06 | 3.02 | 3.31 | 5.31 |

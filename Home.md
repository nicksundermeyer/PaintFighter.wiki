## Aesthetics/UI
* Sound
   * Footsteps
   * Paint throwing/landing
   * Enemy sounds - walking, detection, hitting you
   * Death
   * Ambient sounds
* Aesthetics
   * Paintbrush
   * Pickup
   * Particle effect for spraying paint
   * Character models - player and enemies
   * Background buildings
   * Props
   * Differentiation for walking plane
   * Fog
   * Lighting
   * Moving platforms
* UI
   * Menus - main menu, settings menu, pause menu
   * UI for detection, distraction, noise
   * In-game UI - paint indicator, pickup collection indicator
   * Make tutorials switch between controller and keyboard prompts
   * Add UI element to show when something is too far to throw to
   * Add aiming arc indicator

## Bug List
* Figure out bug with not bouncing off paint sometimes
* Pickups going away when dying
* Not respawning pickups on death
* Momentum transfer on moving platforms when jumping

## New/Improved Features
* Smooth out AI turning when reaching patrol points (put interp into tick function)
* Create a way for player to look around further - camera move with aiming, rule of thirds camera
* New sections that combine paint mechanics
* Saving to file
* More complete story - ending, story along the way
* Tutorials for pickups

## Completed Features
* Platforming movement
* Paint mechanics - speed, jump
* Stealth Mechanics - distraction, speed
* Enemy stealth AI - patrols, detection behaviors
* Stealth Indicators - vision, detection
* Checkpoints
* Hazards / multiple platform types
* Multiple levels

# Q2 Week 9 Meeting
**For Week 10**
* Main menu working with controller (Nick)
* Story to set up beginning of game (Nick)
* Pickup system and mural drawing at the end (Eitan)
* Tutorial tweaks - quick throw tutorial, momentum tutorial, adding descriptions for advanced tutorials, move AI closer to broken wall (Ben)

Backlog/stretch
* Make tutorials switch between controller and keyboard prompts
* Fix aiming line bug
* Add UI element to show when something is too far to throw to
* Create a way for player to look around further - camera move with aiming, rule of thirds camera
* Figure out bug with not bouncing off paint when falling quickly
* Smooth out AI turning when reaching patrol points (put interp into tick function)

# Q2 Week 8 Meeting
**For Week 9**
* Make paints erase on overlap instead of eraser paint (Nick)
* Bigger paint hitboxes (Nick)
* Change control scheme for switching paints to bumpers (Nick)
* Make non-distraction paints able to be sprayed by holding down button (Nick)
* Change chase section, shift paint learning to before moving platform (Nick)
* Add momentum jumping sections to level 2 (Nick)
* Add some slower-paced sections in between (Eitan)
* Tweaking moving platforms (Eitan)
* Increase distraction time, have visual indicator for how long they are distracted - make it easier to do intended actions (sneaking), and harder once you get detected (Ben)
* Make enemies always face in their movement direction when distracted (Ben)
* Make enemies stop before reaching distraction (Ben)

# Q2 Week 7 Meeting
**For Week 8**
* More polished, longer second level (Eitan)
* Finish tutorial section - add tutorials for speed paint, quick throw, crouch, switch to level 2 on completion (Nick)
* Camera change - higher angle, further away, no change during aiming (Nick)
* AI tweaks - slower turning, patrol point facing directions, wider field of view? (Ben)
* Adding some indicator for moving platforms (Eitan)
* Crouch hit bug (Ben)
* Make a few level section designs (everyone)

* Weekend - camera angle, tutorial level, reorganized second level, crouch hit bug, playtest with new people at the end of the weekend about flow from tutorial to second level

# Q2 Week 6 Meeting
**For Week 7**
* Tweak current paints (Nick)
    * Paints affecting enemies
    * Basic paint erasing other paints
* Adding crouch (Nick)
* Adding checkpoints (Ben)
* Continuing AI tweaks (Ben)
* New level design (Eitan)
* Tutorial tweaks - for quick throw and speed paint (Eitan)
* Stretch - add level components (extra platforms, hazards) (Eitan)
* Stretch - make things bounce off bounce paint when landing (Nick)

# Q2 Week 5 Meeting
**For Week 6**
* Quick throw
* Only basic paint for distraction (Nick)
* Fix bug with aim trace (Nick)
* Level Design Tweaks (Ben/Eitan)
   * Remove First enemy
   * Make throw tut more obvious
   * Always see platform you are jumping to ( No scary blackness/drops)
   * Improve enemy/wall encounter 
* Improve enemy behavior/make detection more clear (Ben)
* More Paints (Nick)
* Stretch - start working on checkpoints
* Stretch - start thinking level design for paints

** Overall Goals Update **
* Platforming movement
* New Paint Types
* Stealth Mechanics - distraction, speed
* Enemy stealth AI - patrols, stationary
* Stealth Indicators - vision, detection
* One Large Level
* Saving/Checkpoints
* Hazards / multiple platform types

# Q2 Week 4 Playtest

# Q2 Week 3 Meeting
**For Week 4**
* Need a level for playtesting Friday. Meet during week for intensive level design and playtest plan. (everyone - 1/29 7:00 Library)
* Cleanup AI and AI cleanup (Ben)
* Watch critique GDC talk

**Playtesting notes**
* SET A GOAL (don't tell)
* Don't say much (can tell some things like temp art, etc.)
* Listen! and Ask (don't lead)
* We want to facilitate *Critique*
* Consistent feedback 
* Try to get all thoughts as they play


# Q2 Week 2 Meeting
##  Goals update
**By Week 3**
* Finish Distraction / Start new paint type throwing (Nick)
   * Arc trace visual
   * Camera Change
   * Avoid character snapping
   * Distance snapping tweaks
   * Menu work with controller
* Finish Basic Level / Start new paint type effect (Eitan)
   * More interaction of paint and environment (buttons/physics objects/block enemies)
* Finish AI Distraction/vision (Ben)
   * Add noise
* AI Stealth indicator (Ben/Nick)
   * Cone with material?
* Restart level on hit (Eitan)
   * Needs full damage
   * Add delay
   * Don't show menu
* Stretch
   * One more paint type thrown (nick)
   * New paint effect (Eitan)

***
* Notes
  * Push playtest back week? We need to get a better idea of what we like before we test what other people like.
  * Play MotN to see their throwing mech.


# Q2 Week 1 Meeting
##  Revised Goals/Schedule
**By Week 3**
* Finish Distraction / Start new paint type throwing (Nick)
   * Arc trace visual
   * Camera Change
   * Avoid character snapping
   * Distance snapping tweaks
* Finish Basic Level / Start new paint type effect (Eitan)
* Finish AI Distraction / Vision (Ben)
   * 
* Restart level on hit

**By Week 4**
* Finish new paint thrown
* Finish new paint effect
* AI Cleanup, new janitor type?

**Week 5**
* Response to feedback + catch-up/tweak
* More level design

**Week 6**
* Paint #2
* Paint #3

**Notes**
* Shifted Level Design earlier in schedule 
* Playtesting -> Every week after 3.
* Hazards not as important, will come naturally with level design
* High score system not as important with added paint types 
* Saving system ideas: Auto save after each level "section", Save resources to save wherever?
* Infinite paint/no resource meters


# Quarter 2 Goals   
* Platforming movement
* Resource meter
* Stealth-based combat - distraction
* Enemy stealth AI - patrols, stationary
* Stealth Indicators - vision, detection
* Mural high scores
* Paint pickups
* One hand-made level
* Saving/Checkpoints
* Hazards

# Quarter 1 Goals
Short pitch - You are a lonely painter stuck under the weight of an oppressive regime that stifles your creativity. Fight your way through your dystopian city in a Castle-Crashers style beat-em-up to paint your magnum opus on a government building!

Features
* **Platforming movement**
* **“Health” (paint left in bucket)**
* **Basic melee combat**
   * **Light attack**
   * **Heavy attack**
* **Basic enemy combat AI**
* **Basic enemy stealth AI (patrols, vision)**
* **Mural painted at the end depending on health**
* **Health/paint pickups**
* **High score system**
* **One hand-made level**

Stretch goals    
* More in depth stealth elements (hiding places, distractions)
* More in depth platforming elements (hazards)
* Dodge roll
* Sound
* **Paint splatter shader on environment and enemies**
* Enemy’s health represented by how colorful they are
* Multiple playable characters (ranged, “caster”, heavy)
* Select color of paint (character customization)
* Different enemy types
* Multiple unique boss fights
* 1-4 players co-op
* More involved story/NPC characters

## Weekly Stand-up

**Week of Nov 5**

All - think about possible titles and one-sentence slogans   
Nick - heavy attack, level, pause menu/death menu   stretch goal - sounds   
Eitan - paint pickup, high score   stretch goal - soundtrack (music/ambient?)   
Ben - enemy attack animation/doing damage, stealth "detection timer"    stretch goal - idle animation for enemies

**Week of Oct 29**

Nick - starting menu, end of level, starting design/lighting of background   
Eitan - finishing heavy attack, making progress bar, look into tinting mesh based on health
Ben - improving AI, adding combat?    stretch goal - stationary "turret" AI
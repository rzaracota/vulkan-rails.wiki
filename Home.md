Welcome to the vulkan-rails wiki!
Here we will attempt to use github as a platform for designing engine and game.

##### Presumed technologies include:
- Vulkan
- C++
- SCons(debatable but something besides simply make)
- Atom text editor
- evdev for input (keyboard and gamepad)

##### Basic Design
As mentioned in the description, the game is to be simple. We will have a single object on the left side of the screen representing the player. The player can move anywhere in the screen space but the screen will be slowly panning right. Enemies will enter from the right and attack the player.

The player will be able to sustain multiple hits from enemy attacks before being destroyed. The player will be able to attack the enemies to increase their score. Weapon upgrades will become available as the player progresses. The player can be destroyed three times before game over.
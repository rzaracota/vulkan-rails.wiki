Create a 2D space that allows the player's "ship" to fly around in all directions. The ship will be drawn as a diamond for now.

The player should have the choice between using the keyboard or a gamepad to control the ship.

#### Design

In its simplest form this could be done with a single object drawn on screen and the clear color treated as a background. An evolution of using a plane as the background would be prudent as it would be all but required for the further evolution of this project.

Possible hierarchy of classes: PlayerShip -> Ship -> Sprite

###### Sprite
* Vertex Buffer
* Index Buffer
* Texture (reference)
* Uniform buffer
* Descriptor set

A sprite is the most basic object seen on the screen. Anything visible to the player would be a sprite. A ship or player ship would add movement to the sprite.
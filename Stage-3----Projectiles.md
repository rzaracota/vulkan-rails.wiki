##### Scenario

Beside movement, the player's primary action will be to fire their weapons. The player will be able to release an endless barrage of their primary weapon with unlimited ammunition. Their secondary and tertiary weapons will generally have a limited number of uses. A primary example of secondary weapon would be a bomb. The player will be able to easily fire either weapon while moving and not interrupting movement or firing of the weapon.

###### Future Considerations

In later iterations the player will attacked by enemy ships that can move and fire projectiles back at them meaning that the player is not the only source of projectiles.

##### Design Considerations

In order to render something such as projectiles that will be numerous on screen but have a short life span we must take a more careful approach to design. Considering that we will be using the same shapes but changing textures and shaders, it might be beneficial to have a pool of particles so to speak that could be positioned and enabled when needed and then disabled at end of life to be reused later.
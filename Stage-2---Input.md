###### Input Devices
* Keyboard
* Gamepad

Basic keyboard input will allow the player to perform flight operations in 360 degrees as well as perform game functions such as exiting. This will require at least moving in the cardinal directions with wasd or arrow keys and exiting the game with escape. The input library should update state information and leaving interpretation up to the application.

###### Design

We want a single management object that will allow accessing a wide variety of devices including multiple devices of the same type.

Each key will be represented by an identifier and its state of up or down.

Underlying implementation should be abstract to facilitate porting to other platforms (windows in particular)
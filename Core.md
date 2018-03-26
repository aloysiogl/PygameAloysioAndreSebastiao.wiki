## Overview
The core is a static class with a single method, _start_. This method takes a single argument, the game name. The Core code initializes the game.

## Working details

The core code initializes Pygame, sets the display in the renderer, sets the game name and initializes the [SceneManager](https://github.com/aloysiogl/PygameAloysioAndreSebastiao/wiki/SceneManager). _Core.start("name")_ should be called to initialize the game.

OBS.: It is important to set the game scenes using the scene manager before initializing the game.
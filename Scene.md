## Overview
A Scene contains all the game objects running, it is responsible for the management of game resources. This means it runs the game loop, therefore all game objects updates, all rendering on the screen, exit codes and collisions.

## Main methods
The scene has almost the same basic structure of a [GameObject](https://github.com/aloysiogl/PygameAloysioAndreSebastiao/wiki/GameObject), this means it has a _start_ and a _update_. Additionally the Scene has a _loop_ function which handles the game loop.

## Attributes and functionalities

The Scene holds a list of colliders and a list of game objects. It also has the capabilities of adding a game object and ending itself. All the scenes are controlled by the [SceneManager](https://github.com/aloysiogl/PygameAloysioAndreSebastiao/wiki/SceneManager).
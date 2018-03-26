The frame contains core elements of the game, this code is responsible for holding the structure of a game. First of all it's necessary to understand that a game is composed of game objects. All the objects running in a game must inherit from the superclass [GameObject](https://github.com/aloysiogl/PygameAloysioAndreSebastiao/wiki/GameObject). It is also necessary to understand that a game object can have [components](https://github.com/aloysiogl/PygameAloysioAndreSebastiao/wiki/components) and those components are crucial to the behavior of a game object.

Another crucial core element to understand is the [scene](https://github.com/aloysiogl/PygameAloysioAndreSebastiao/wiki/scene). All the game objects are placed in scenes.

It is very important to understand how the folder structure is organized. There are just two folders in the frame: the core folder, which holds the core elements described above and the core elements listed below and the components folder which holds the [components](https://github.com/aloysiogl/PygameAloysioAndreSebastiao/wiki/components) listed below.

Core elements:

* [Core](https://github.com/aloysiogl/PygameAloysioAndreSebastiao/wiki/Core)
* [EventHandler](https://github.com/aloysiogl/PygameAloysioAndreSebastiao/wiki/EventHandler)
* [GameObject](https://github.com/aloysiogl/PygameAloysioAndreSebastiao/wiki/GameObject)
* [Renderer](https://github.com/aloysiogl/PygameAloysioAndreSebastiao/wiki/Renderer)
* [Representations](https://github.com/aloysiogl/PygameAloysioAndreSebastiao/wiki/Representations)
* [Scene](https://github.com/aloysiogl/PygameAloysioAndreSebastiao/wiki/Scene)
* [SceneManager](https://github.com/aloysiogl/PygameAloysioAndreSebastiao/wiki/SceneManager)
* [Timer](https://github.com/aloysiogl/PygameAloysioAndreSebastiao/wiki/Timer)

Components: 

* [Colliders](https://github.com/aloysiogl/PygameAloysioAndreSebastiao/wiki/Colliders)
* [Materials](https://github.com/aloysiogl/PygameAloysioAndreSebastiao/wiki/Materials)
* [Meshes](https://github.com/aloysiogl/PygameAloysioAndreSebastiao/wiki/Meshes)
* [Transform](https://github.com/aloysiogl/PygameAloysioAndreSebastiao/wiki/Transform)

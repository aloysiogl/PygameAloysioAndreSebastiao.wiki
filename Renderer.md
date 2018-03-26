## Overview

The Renderer is responsible for rendering in the screen images. This includes the background and and [Meshes](https://github.com/aloysiogl/PygameAloysioAndreSebastiao/wiki/Meshes).

## Rendering types

The Renderer receives a display and has specific methods for rendering different [Materials](https://github.com/aloysiogl/PygameAloysioAndreSebastiao/wiki/Materials). Currently there are the following render methods:

* _render_background_ - renders the background with a custom material
* _render_simple_circle_ - renders a circle with simple material
* _render_simple_polygon_ - renders a polygon with simple material

All the simple rendering methods offer two modes, _Filled_ and _Outline_. The filled mode fills the shape with a color and the outline mode just draws the edges.
# HELIO · from the core to the Earth

A 3D landing page about the atomic processes of the Sun: fusion in the core, a photon's random walk through the radiative zone, convection, the photosphere, the corona, the solar wind and what reaches the Earth. It ends with an isometric cutaway of the Sun that splits into mirrored halves and loses its colour until only the lines remain.

### [View the site →](https://pizarradas.github.io/helio/web/en.html)

![Exploded isometric cutaway of the Sun, layer by layer](fuente/blender/salida/corte-despiezado.png)

## Open it locally

Download the repository and double-click `web/en.html` (English) or `web/index.html` (Spanish). No server or build step needed. The ES / EN button in the header switches between them.

## Using it

- **Scroll** moves the story forwards and backwards.
- **Drag** to rotate the Sun, and **click** it to launch an eruption.
- **With reduced motion**, the camera has no inertia or shake. **Without WebGL**, the full story is still there to read.

## How it's made

- **three.js** draws the Sun, its interior, the atomic world, the solar wind and the Earth.
- **GSAP + ScrollTrigger** drive all the movement.
- **Blender** was used to model the cutaway, exported to glTF and SVG.
- **[SYX](https://github.com/Pizarradas/syx)**, my design system, provides the front-end architecture, with a custom `helio` theme.
- **STIX Two, Newsreader and IBM Plex Mono** are the typefaces, all under the SIL Open Font License.

Times are given for the worst case. The rest of the figures come from the standard solar model and from NASA, ESA, NOAA SWPC and Borexino.

## Folders

| Folder | What's inside |
|---|---|
| `web/` | The finished page, ready to open or serve |
| `fuente/` | Source code: JavaScript modules, styles, template, English edition and Blender files |
| `tema-syx/` | Two patches that add the `helio` theme to SYX |

## Technical notes

[LEEME.md](LEEME.md) (in Spanish) covers the visual identity, the grid, the camera script, the 3D scene, performance and how to rebuild the page.

## Licence

The code is [MIT](LICENSE). The fonts keep their own licences, included in `web/fonts/`.

Designed and developed by José Luis Pizarro.

# CSW 38 Project Requirements — NORTHBOUND

**Student:** Scott Sievers  
**Course:** CSW 38 — Web Animation  
**Project:** NORTHBOUND — Christmas North Pole Walking Simulator

## Main project rubric

| Instructor requirement | Project implementation |
|---|---|
| Three pages: Home, About, Media | `index.html`, `about.html`, `media.html` |
| Consistent navigation on all pages | Shared Home / About / Media navigation in all three pages |
| Home header and banner | Header and cinematic Canvas hero in `index.html` |
| Home animation | Snow and winter atmosphere in `js/script.js` |
| About creator and topic details | Scott Sievers and project explanation in `about.html` |
| About animation | Animated Canvas Christmas tree in `js/about.js` |
| About date and copyright footer | December 1, 2026 and © 2026 Scott Sievers in `about.html` |
| Media animation and details | Separate winter Canvas animation and rendering explanation in `media.html` / `js/media.js` |
| Embedded video | Local MP4 video in `assets/winter-loop.mp4`, embedded in `media.html` |
| HTML5 Canvas and JavaScript | Canvas animations on all three pages and standalone game |
| Separate CSS for each main page | `css/style.css`, `css/about.css`, `css/media.css` |
| Separate JS for each main page | `js/script.js`, `js/about.js`, `js/media.js` |
| Testing | Automated static checks documented in `TEST-REPORT.md` |
| Deployment | Static files and browser-only GitHub Pages instructions in `README.md` |

## Extra-credit responsive work

- Responsive desktop, tablet, and phone layouts are defined in each stylesheet.
- Mobile navigation is included on all three pages.
- The standalone game resizes its Canvas for the viewport and provides touch movement, touch camera gestures, and a touch interaction control.
- The project includes reduced-motion handling in the main-page animations and game rendering.

The layouts and controls have been implemented for responsive use. Physical-device tests and a live GitHub Pages deployment are still required before claiming the extra-credit testing is fully complete.

## One-file game explanation

`north-pole-game.html` is a standalone game file containing its own HTML, CSS, JavaScript, Canvas 2D renderer, perspective projection, animation loop, procedural scenery, controls, collision checks, gift collection, and synthesized Web Audio chimes. It uses no external game engine or game library. The 3D appearance is created by projecting 3D world coordinates onto a 2D Canvas; it is not a WebGL renderer.

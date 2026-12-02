# NORTHBOUND — CSW 38 Test Report

**Creator:** Scott Sievers  
**Project date:** December 1, 2026

## Automated checks completed for this package

- Parsed the four HTML documents: `index.html`, `about.html`, `media.html`, and `north-pole-game.html`.
- Verified that each main website page links to its own external stylesheet and its own external JavaScript file.
- Verified that each main page links to Home, About, and Media through the site navigation.
- Checked every local `href`, `src`, and video `poster` reference in the HTML documents against files included in the project.
- Ran Node.js syntax checks on all three external JavaScript files and the standalone game's inline JavaScript.
- Parsed all three external CSS files with `tinycss2`; no CSS parse errors were reported.
- Confirmed Canvas elements are present on Home, About, and Media.
- Confirmed the About page displays Scott Sievers, the project creation date, and the copyright footer.
- Confirmed the Media page contains the local MP4 video, poster image, game iframe, and a separate Canvas animation.
- Confirmed the standalone game includes keyboard movement, pointer-drag camera controls, gift collection, a gift counter, cabin collision checks, pause, reset, sound toggle, touch movement controls, and a touch interaction button.
- Verified the bundled winter video is an H.264 MP4, 640 × 360 pixels, with a duration of six seconds.
- Verified all required project files are present before packaging.

## Checks not claimed as completed

- A full interactive browser play-test was not completed in this build environment.
- Physical desktop, tablet, and phone testing was not completed.
- A live GitHub Pages deployment was not created because it requires access to the student's GitHub account.

## Required final manual checks

After uploading and publishing the project, open the live website and manually verify:

1. Home, About, and Media all load.
2. Navigation works on every page.
3. The Home, About, and Media Canvas animations render.
4. The Media page's video plays.
5. The game starts and the WASD / arrow-key movement works.
6. Dragging the game view changes the camera direction.
7. Presents can be collected and the counter updates.
8. Pause, resume, reset, and sound controls work.
9. Touch movement, touch camera movement, and the touch collect button work on a phone or tablet.
10. The layout remains usable at desktop, tablet, and mobile widths.

No claim is made that every device/browser combination has been manually tested. The project is statically checked and prepared for GitHub Pages, but the final published site must still be tested by the student.

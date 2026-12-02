# NORTHBOUND — CSW 38 Web Animation Project

**Creator:** Scott Sievers  
**NORTHBOUND** is a Christmas-themed North Pole walking-simulator demonstration created for CSW 38: Web Animation. It combines a three-page responsive website with a self-contained, Canvas 2D software-rendered 3D-style exploration game.

## Start here

- Open `index.html` to view the website Home page.
- Open `media.html` and play the game in the embedded game window, or open it separately.
- Open `north-pole-game.html` directly to run the standalone game.

The standalone game contains its own HTML, CSS, JavaScript, drawing system, animation loop, world data, collision checks for the cabins, touch controls, and synthesized sound effects in one HTML file. It uses the browser's Canvas 2D API and perspective projection to draw a 3D-style world from 3D coordinates. It is a small software-rendered illustration/game, not a WebGL engine or a full polygon-based commercial 3D engine. No external game engine or game library is required.

## Project structure

```text
northbound-csw38-project/
├── index.html                 # Home page
├── about.html                 # Creator and project information
├── media.html                 # Canvas animation, game, and video
├── north-pole-game.html       # Standalone one-file Canvas game
├── css/
│   ├── style.css              # Home page stylesheet
│   ├── about.css              # About page stylesheet
│   └── media.css              # Media page stylesheet
├── js/
│   ├── script.js              # Home page menu and Canvas animation
│   ├── about.js               # About page menu and Canvas animation
│   └── media.js               # Media page menu and Canvas animation
├── assets/
│   ├── winter-loop.mp4        # Original generated winter scene video
│   └── winter-poster.jpg      # Poster image for the video
├── README.md
├── TEST-REPORT.md
├── LICENSES.md
└── PROJECT-CHECKLIST.md
```

## Website features

- Three linked pages: Home, About, and Media.
- Separate external stylesheet and JavaScript file for each main page.
- Canvas animations on Home, About, and Media.
- Original gift-collection chimes generated with the Web Audio API.
- Responsive navigation and page layouts.
- Embedded local MP4 winter video with browser controls.
- The Media page embeds the standalone game and explains its rendering approach.
- The About page identifies Scott Sievers, explains the project, and includes the creation date and copyright footer.

## Game controls

### Desktop

- **W / A / S / D** or **arrow keys** — move.
- **Mouse drag on the game view** — look around.
- **E** — collect a nearby gift.
- **Shift** — walk faster.
- **Esc** or **Pause** — pause the walk and show the resume screen.
- **Sound** — toggle synthesized collection chimes.
- **Reset** — restart the walk and gift collection.

### Mobile

- Use the on-screen directional pad to move.
- Drag the game scene to look around.
- Tap **E · COLLECT** when near a gift.
- Use Pause, Sound, and Reset as needed.

## Before submitting

1. Confirm the creator name, Scott Sievers, is displayed on the About and Media pages.
2. Open `index.html` in a current browser.
3. Navigate to About and Media.
4. Start the game and test movement, looking, gift collection, sound, and reset.
5. Play the winter video on the Media page.
6. Test the pages at desktop, tablet, and mobile widths.
7. Check the browser developer console for errors.

## Run locally

The website is static and does not need a build process, npm, a backend, Codespaces, or command-line Git. You can double-click `index.html` to start. For a more representative test, serve the folder through any simple local static-file server.

## Publish using GitHub's website only

1. Sign in at [GitHub](https://github.com/).
2. Create a **public** repository, for example `northbound-csw38`.
3. Extract this ZIP on your computer.
4. Open the new repository and choose **Add file → Upload files**.
5. Upload the *contents* of the extracted project folder. `index.html` must be at the repository root, next to `about.html` and `media.html`. Keep the `css`, `js`, and `assets` folders intact.
6. Scroll down, enter a commit message such as `Upload NORTHBOUND project`, and select **Commit changes**.
7. Open **Settings → Pages**.
8. Under **Build and deployment**, choose **Deploy from a branch**.
9. Choose branch `main` and folder `/ (root)`, then click **Save**.
10. Wait for the Pages deployment to complete. The website address will look like `https://YOUR-USERNAME.github.io/REPOSITORY-NAME/`.
11. Open the published Home, About, and Media pages and test them again. Submit the published Home page URL to the course.

All project page and asset references use relative paths for GitHub Pages project-site hosting.

## Notes and limitations

- The standalone game is a compact Canvas 2D perspective renderer. It demonstrates 3D-style projection, a first-person camera, simple cabin collision, movement, and gift collection without an external engine; it is not a true WebGL scene.
- The local MP4 is an original procedural winter animation generated for this project. It has no audio track.
- Google Fonts are requested from Google Fonts when internet access is available. System font fallbacks are provided.
- The project is a course demonstration. Browser, device, and performance differences may affect rendering; retest on the device used for grading.

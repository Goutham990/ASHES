# ASHES

### An interactive digital storytelling experience

**Some truths only survive the fire.**

ASHES is an atmospheric, browser-based story told through a collection of sealed letters from the fictional Ashmore Sound. Open an antique envelope, read a letter, then set the paper alight to uncover the memories, photographs, and hidden truths beneath it.

The experience combines interactive storytelling, a procedural paper-burning effect, archival discoveries, and an original ambient soundscape.

<p align="center">
  <a href="https://goutham990.github.io/ASHES/">Experience ASHES</a>
  ·
  <a href="https://github.com/Goutham990/ASHES">View Source</a>
</p>

---

## The Experience

ASHES unfolds across **three interconnected chapters**, spanning 1948 to 1962. Each chapter is presented as a letter or archival document. What appears on the page is only part of the story: burning the paper gradually reveals the evidence and memories concealed underneath.

The narrative follows the history of Ashmore Sound through letters, harbor records, photographs, and personal revelations. Discoveries made along the way are collected in the Ashmore Archive.

## Features

- **Immersive opening sequence** — begin with an antique sealed envelope and break its wax seal to enter the story.
- **Interactive reading and burning** — switch between reading a letter and igniting the paper to reveal what lies beneath.
- **Procedural fire simulation** — watch the burn spread across the letter, with animated sparks, smoke, and falling ash.
- **Hidden archival discoveries** — recover photographs, notes, stamps, coordinates, and narrative clues as the paper burns.
- **Three connected chapters** — progress through the story as new letters become available.
- **Ashmore Archive** — browse unlocked chapters and review the memories recovered so far.
- **Adjustable burn controls** — pause or resume the fire, change its propagation speed, restore the paper, and monitor burn progress.
- **Paper-lift control** — reveal the underlying content with a dedicated slider, providing an alternative to relying only on the burning animation.
- **Procedural sound design** — enable generated fire and paper sounds, along with an optional ambient musical score.
- **Persistent progress** — chapter unlocks and recovered memories are saved locally in the browser.
- **Accessibility controls** — includes an accessible mode and respects the browser's reduced-motion preference.

## Chapters

| Chapter | Title | Archive date |
|---|---|---|
| I | **The Last Tide** | October 15, 1948 — Ashmore Point |
| II | **The Unmailed Reply** | April 9, 1951 — Saltmere Ledger |
| III | **What Remains** | December 21, 1962 — The Compass Box |

Each chapter contains four recoverable memories, for a total of **12 discoveries** across the archive.

## How to Explore

1. Open the [live experience](https://goutham990.github.io/ASHES/).
2. Select **Break the Seal** or press **Enter** to open the first letter.
3. Use **Read** to read the letter before revealing its hidden contents.
4. Select **Burn**, then click or drag across the paper to ignite it.
5. Use **Pause** to stop or resume the spreading fire.
6. Adjust the **Speed** slider to control how quickly the burn spreads.
7. Select **Restore** to restore the paper surface and explore it again.
8. Open **Archive** to review unlocked chapters and recovered memories.

You can also use the **Lift Paper** slider to reveal the material beneath the letter without depending exclusively on the burning animation.

### Sound and accessibility

The top bar provides separate controls for fire and paper audio, the ambient musical score, and the accessible/reduced-motion experience. Sound is off by default. Enable it through the interface when you are ready.

## Technology Stack

| Technology | Purpose |
|---|---|
| HTML5 | Page structure, semantic content, and canvas elements |
| CSS3 | Visual design, layout, transitions, and responsive styling |
| Vanilla JavaScript | Narrative state, chapter progression, interactions, and animation logic |
| [Three.js r128](https://threejs.org/) | 3D graphics library loaded for the opening scene |
| WebGL | Procedural rendering for the burning-letter experience |
| [Web Audio API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Audio_API) | Generated fire, paper, and ambient music sounds |
| [Lucide](https://lucide.dev/) | Interface icons |
| [Google Fonts](https://fonts.google.com/) | Cormorant Garamond, Caveat, IBM Plex Mono, and Inter |

The project is implemented as a self-contained static web experience. Its application markup, styles, narrative data, and JavaScript are contained in `index.html`. External libraries and fonts are loaded from CDNs.

## Run Locally

### Requirements

- A modern desktop or mobile browser.
- WebGL support for the visual effects.
- Web Audio API support for the optional soundscape.
- An internet connection to load the external libraries and fonts.

### Installation

Clone the repository:

```bash
git clone https://github.com/Goutham990/ASHES.git
```

Move into the project directory:

```bash
cd ASHES
```

Start a local server:

```bash
python -m http.server 8000
```

Open the experience in your browser:

```text
http://localhost:8000
```

You can also open `index.html` directly in a modern browser. Running a local server is recommended for a consistent development experience.

## Project Structure

```text
ASHES/
├── index.html    # Story, interface, styles, graphics, audio, and interactions
└── README.md     # Project documentation
```

The project does not require npm, a bundler, a backend, or a build process.

## Progress and Browser Storage

ASHES saves story progress in the browser using `localStorage`. Saved information includes the current chapter, unlocked chapters, recovered memory IDs, and accessibility preference.

Progress is local to the browser and device being used. Clearing the browser's site data or local storage will remove the saved progress.

To start again, open the **Archive** and choose **Restart Story**. The application asks for confirmation before clearing recovered discoveries and returning the letters to their sealed state.

## Deployment

ASHES is a static website and can be hosted with GitHub Pages.

1. Open the repository's **Settings**.
2. Select **Pages** from the sidebar.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select the `main` branch and the `/ (root)` directory.
5. Save the settings.

GitHub Pages serves the project directly from its root because `index.html` is the entry point. No build command is required.

**Live site:** [https://goutham990.github.io/ASHES/](https://goutham990.github.io/ASHES/)

## Notes

- Audio playback is controlled by the visitor and starts muted.
- The experience uses browser graphics and audio capabilities; performance may vary with device and browser.
- Saved story progress is browser-local and is not synchronized between devices.
- An internet connection is needed to retrieve the CDN-hosted libraries and fonts.

## Contributing

Ideas, feedback, and bug reports are welcome. For larger changes, open an issue before starting work.

1. Fork the repository.
2. Create a feature branch:

   ```bash
   git checkout -b feature/your-improvement
   ```

3. Make and test your changes in a modern browser.
4. Commit your work and push the branch.
5. Open a pull request describing the change.

## License

No license is currently specified in this repository. Please contact the repository owner before reusing, modifying, or redistributing the project.

---

<p align="center">
  Crafted by <a href="https://github.com/Goutham990">Goutham Karamtoth</a>
</p>

# Bean

Bean is a design concept for a thumb-sized speaker that plugs into a phone's USB-C port. This repo is its product-page prototype: a single interactive page used to try out ideas in code. It is a personal concept, not affiliated with or endorsed by Sonos.

## Open it

There is no build step and there are no dependencies. Everything lives in `index.html` (CSS, markup and JavaScript). `sonos.svg` is the source file for the logo, which is inlined into the page.

- **Quickest:** open `index.html` in Chrome, Safari or Firefox (double-click it, or run `open index.html`).
- **From a local server:** run `python3 -m http.server`, then go to http://localhost:8000. This is closer to how GitHub Pages serves the page.

There are no tests. To check a change, open the page and click through the interactions below.

## Main interactions

- **Plug in Bean.** In the "Plug it in" section, the first try fails: Bean bumps the phone's port and drops back, and a short note says it needs a USB-C adapter. "Add adapter" (a button next to the note, and a text link under Bean) attaches one to Bean's plug, and then "Plug in Bean" animates it into the port and enables the sound controls. The volume slider is on the phone screen. Speech boost is a switch. Dropping a file attaches the adapter automatically.
- **Sample mode.** Once Bean is plugged in, this switches the page to dark. The phone shows a player, and pressing play starts a synthesized loop, a canvas light show (a room, a floor grid and a disco ball) and chat bubbles around the phone. Once music is playing, a "Bean color" slider fades in under the phone. It has three stops (White, Black and Sage), starts on the finish picked in Finishes, and recolors only the plugged-in Bean, and the color resets when sample mode ends.
- **Drop a song or video.** Drag an audio or video file anywhere on the page, or use the "choose a file" link above the phone. Bean plugs itself in, sample mode turns on, and the file plays on the phone. A video fills the phone screen with the controls over it.
- **Finishes.** The Black, White and Sage swatches recolor every Bean on the page.
- **Add to bag.** The button follows the chosen finish and costs $21.99. It opens a checkout drawer with a line per color, quantity controls and totals. "Check out" only shows a confirmation; it never asks for an address or payment details.
- **Product tiles.** The three tiles under the hero are drawn in CSS: a 360° spin driven by JavaScript, Bean plugged into a phone, and a close-up of the speaker grille.

The script is split into commented sections. Search for `Sample mode`, `Sound loop`, `Retro sound graphics`, `Drop in your own audio`, `Bag + mock checkout` and `360° turn`.

## Design decisions

1. **One HTML file with no build step.** It opens straight from disk, GitHub Pages can host it as is, and an experiment means editing a single file. The trade-off is a long file. If the prototype grows past experiments, splitting it into CSS and JS files is the natural next step.

2. **Everything is drawn in code, with no image or audio files.** Every Bean is CSS, the light show is a canvas, and the sample loop is synthesized with the Web Audio API. Because of that, each finish is just a set of CSS variables (`--bean-body`, `--bean-edge`, `--bean-grille`), and sample mode only swaps the page's color variables. Changing a color updates everything at once.

3. **All sound goes through one Web Audio chain.** The built-in loop and dropped files both pass through: low-shelf filter → presence EQ (the speech boost) → compressor → analyser → master volume. Speech boost, the volume slider and the visualizer therefore work the same on the user's own media. The built-in loop is capped at a very low level (`MAX_GAIN = 0.035`) on purpose, as the page's joke about Bean being only slightly louder. Dropped files play at a normal level (`FILE_GAIN = 0.9`).

## Things to know

- **Autoplay:** browsers often block sound that starts from a drop rather than a click. When that happens, the note above the phone asks the user to press play.
- **Reduced motion:** with `prefers-reduced-motion` set, animations stop, the 360° spin holds at a three-quarter angle, and the light show draws a single still frame.
- **Nothing is saved:** the bag and any loaded file are in memory only and clear on reload.

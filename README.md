# SESAMOOG

A 4×4 sample-pad instrument that runs in the browser. The pads are windows onto one square skin image.

**Play it:** https://sesame4eva.github.io/sesamoog/

- Click pads, use the keyboard (two layouts in Settings), or play a MIDI controller
- Pads 1–12 play samples from The Sesame Sessions 2; pads 13–16 are synthesized. Drop your own audio files onto pads to replace sounds
- Pads play while held by default, or set them to play the whole sample (Settings → Playing)
- Upload any image as the skin; adjust pad spacing and corner radius
- MIDI setup wizard maps your controller's keys to pads one at a time
- MIDI works in Chrome, Edge and Firefox (the browser asks for permission); Safari doesn't support Web MIDI

Settings are saved in each visitor's own browser. Loaded samples last until the page is reloaded.

No build step: `index.html`, `skins/dog.jpg` and the WAV files in `samples/` are the whole app. A VST plugin version is planned.

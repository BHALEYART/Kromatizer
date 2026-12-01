# Kromatizer

Take a photo, get a song. Kromatizer reads the colors in a photo and writes a full track from them: intro, verse, chorus, verse, chorus, outro, with drums, bass, chords and a melody.

## How colors become music

- **Style** – lightness, saturation, contrast, detail and warmth match the photo to one of 7 styles (pop, lo-fi, synthwave, house, trap, ambient, chiptune), each with its own instruments, drums, bass, chord rhythm, tempo range and song form.
- **Key & mode** – hue and light pick the root; brightness picks the mode (Lydian → Phrygian) within the style's set.
- **Chords** – separate verse, chorus and bridge progressions from the style's set.
- **Melody** – the most varied pixel rows are read left to right (left half = verse, right half = chorus). Hue relative to the photo's main color plus brightness sets pitch, normalized to the full range; notes start where color changes, so busy photos play busy rhythms. Strong beats snap to chord tones.
- **Form** – A B A B′ phrasing for hooks; club styles get builds and drops.
- **Remix** – keeps style and key, varies chords, melody rows, form and phrasing.

The same photo always produces the same song.

## Export

**Export MP3** renders the whole song offline with Tone.js (no need to play it first) and encodes a 192 kbps stereo MP3 in the browser with [lamejs](https://github.com/zhuker/lamejs). Rendering can take a minute or more depending on the device.

## Run

Static page, no build step. Open `index.html` or serve the folder (GitHub Pages / Vercel). Audio uses [Tone.js](https://tonejs.github.io/).

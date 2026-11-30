# Kromatizer

Take a photo, get a song. Kromatizer reads the colors in a photo and writes a full track from them: intro, verse, chorus, verse, chorus, outro, with drums, bass, chords and a melody.

## How colors become music

- **Key** – the dominant hue picks one of the 12 root notes.
- **Major / minor** – warm, bright palettes play in major; cool or dark ones play in minor.
- **Tempo & groove** – brightness, contrast and saturation set the BPM and pick half-time, pop or four-on-the-floor drums. Busy detail adds 16th-note hats.
- **Chords** – a verse and a chorus progression are picked from common pop progressions in the key.
- **Melody** – the left half of the photo writes the verse and the right half writes the chorus. Each column's most vivid pixel becomes a note: hue sets the scale step, brightness sets the octave, and similar neighbors hold the note. Strong beats snap to chord tones.
- **Form** – phrases repeat as A B A B′ for a hook, and the final phrase resolves to the root.
- **Remix** – keeps the key and mood but tries other chords, rhythms and phrasing.

The same photo always produces the same song.

## Run

Static page, no build step. Open `index.html` or serve the folder (GitHub Pages / Vercel). Audio uses [Tone.js](https://tonejs.github.io/).

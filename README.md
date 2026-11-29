# Tuner and Songwriter

Two small web apps that run in the browser, with no install and no build step. Each is a single HTML file.

## Tuner (`index.html`)

- Detects pitch from the microphone using the YIN algorithm
- Guitar tunings: standard, Drop D, half step down, DADGAD, Open G, Open D
- Ukulele tunings: standard (high G), low G, D tuning, baritone
- Chromatic mode for any instrument
- Adjustable reference pitch (A4 = 430–450 Hz), reference tones, and tuning from a recorded file

## Songwriter (`songs.html`)

- Song library with search; everything saves in the browser automatically
- Lyrics in sections (verse, chorus, bridge and more) that you can reorder, duplicate, or repeat without retyping
- Chords placed inline in ChordPro style (`[G]Hello`), a chord bar for the song's key, and one-tap transposing
- Syllable count for every line
- Rhyme and near-rhyme finder using the CMU Pronouncing Dictionary, which downloads once and is then cached; basic rhymes work offline
- Chords in each key, common progressions you can play and add, and a metronome with tap tempo
- Voice memos attached to a song or section
- Export as plain text, a ChordPro file, or print/PDF, plus backup and restore for all songs

## Hosting

Browsers only allow microphone access over https, so host it with GitHub Pages: go to Settings → Pages → Deploy from branch → `main` / root. The repo must be public on a free account.

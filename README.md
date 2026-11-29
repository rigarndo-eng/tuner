# Tuner

A guitar, ukulele and chromatic tuner that runs in the browser. It's a single file, `index.html`, with no install and no build step.

- Detects pitch from the microphone using the YIN algorithm
- Guitar tunings: standard, Drop D, half step down, DADGAD, Open G, Open D
- Ukulele tunings: standard (high G), low G, D tuning, baritone
- Chromatic mode for any instrument
- Adjustable reference pitch (A4 = 430–450 Hz), reference tones, and tuning from a recorded file

Browsers only allow microphone access over https, so host it with GitHub Pages: go to Settings → Pages → Deploy from branch → `main` / root.

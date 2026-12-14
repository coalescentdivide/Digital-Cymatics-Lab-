# Digital Cymatics Lab

A browser lab that uses a phone's own sensors to capture the vibrations behind cymatic patterns.

**Live site:** https://coalescentdivide.github.io/Digital-Cymatics-Lab-/

## Views

- **Sand plate**: matches each frequency the microphone measures to a square-plate vibration mode, and simulated sand settles on the still lines. The spatial pattern is rebuilt from the measured spectrum, because one microphone hears one point, not the whole plate.
- **Laser mirror**: an XY trace of the real waveform against itself a quarter-cycle later. This is the kind of figure a laser bounced off a membrane mirror draws.
- **Camera trace**: tracks a red laser dot and adds the frames into a long exposure, so it records the shape the dot sweeps out.
- **Motion sensor**: raw accelerometer data and its spectrum, showing the real sample rate (about 60 per second in browsers).

## Sound sources

Tone mixer (up to four overlapping tones with presets), live microphone (echo cancelling and noise suppression off), or an audio file.

## Notes

- It's a single static `index.html` file with no build step.
- The microphone, camera and motion sensor need HTTPS and a permission prompt. GitHub Pages provides HTTPS.
- On iPhone, motion access needs an extra tap to allow.

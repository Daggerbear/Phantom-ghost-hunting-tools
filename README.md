# PHANTOM — Paranormal Investigation Suite

An experimental, local-first investigation toolkit. PHANTOM is designed to help collect and examine measurements while preserving uncertainty and alternative explanations.

## v0.2
- Live microphone frequency spectrum
- Dominant frequency and approximate input level readouts
- Live scrolling spectrogram showing frequency energy over time
- No recording and no audio upload
- Mobile-first interface
- PWA manifest and offline app shell

## Run
Serve this repository over HTTPS (or localhost for development), open it in a modern browser, and grant microphone permission when prompted. On Android, use the browser menu to install/add PHANTOM to the home screen.

## Important limitations
A phone microphone is not a calibrated scientific instrument. Microphone hardware, automatic filtering, sampling rates, and operating-system processing constrain what frequencies can be detected. This analyser cannot establish paranormal activity or identify a sound's source. Treat peaks as observations to investigate, not conclusions.

## Privacy
The current analyser processes microphone input locally in the browser. It does not record or transmit audio.

## Roadmap
EVP recording with explicit local save/export; sensor lab; investigation log; playback and filtering; experimental speech/pattern review.

## License
MIT — see [LICENSE](LICENSE).

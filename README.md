# PHANTOM — Paranormal Investigation Suite

An experimental, local-first investigation toolkit. PHANTOM helps collect and examine measurements while preserving uncertainty and alternative explanations.

## v0.3 instruments
- Live microphone frequency spectrum and approximate input-level readout
- Live scrolling spectrogram showing frequency energy over time
- EVP recorder with local IndexedDB storage, playback, export and deletion
- Sensor lab for browser-exposed motion, rotation and orientation readings
- Investigation log with timestamped local notes and JSON export
- Audio playback lab with temporary playback-speed and filter controls
- Mobile-first PWA shell and offline app caching

## Run
Serve this repository over HTTPS (or localhost for development), open it in a modern browser, and grant permissions only for the instruments you choose. On Android, use the browser menu to install/add PHANTOM to the home screen.

## Privacy and storage
Audio analysis and recording are processed locally in the browser. Recordings and investigation notes are stored in the browser's IndexedDB on the current device. They are not uploaded to a server. Export recordings and logs if you want a separate backup. Clearing browser site data may permanently delete local records.

## Important limitations
A phone microphone is not a calibrated scientific instrument. Microphone hardware, automatic filtering, sampling rates, and operating-system processing constrain what frequencies can be detected. Motion and compass sensors vary by device and browser; these readings are not an EMF measurement. Audio filters and playback-rate changes are listening aids, not evidence of a sound's source. PHANTOM cannot establish paranormal activity. Treat readings as observations to investigate, not conclusions.

## Roadmap
Camera experiments, improved session management, richer signal review and carefully labelled experimental pattern analysis.

## License
MIT — see [LICENSE](LICENSE).

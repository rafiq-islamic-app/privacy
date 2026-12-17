# RAFIQ — sahaba story audio

Narrated audio for the «حكايات الصحابة» section of the RAFIQ Android app (`app.noor.islamic`).

- One MP3 per story, mono 24 kHz / 48 kbps, ~90 s each.
- `manifest.json` holds each story's duration and the start time of every station, so the app can
  highlight the line being read.
- The app downloads a story's file on first play and keeps it on the device; it is not bundled in
  the APK.
- The written text and its sources live in the app itself, not here.

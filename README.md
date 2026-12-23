# Stride Lab 5.0

Complete portable source of the current Stride Lab treadmill web app.

## Contents
- index.html: HTML, all CSS, and JavaScript; workout data and controls.
- charon/: 26 pre-generated Gemini Charon Hinglish MP3 files.

## Run locally
Open a terminal in this extracted folder and run:
- Windows: `py -m http.server 8000`
- macOS/Linux: `python3 -m http.server 8000`

Open http://localhost:8000 in your browser. Serve over localhost or HTTPS rather than opening the file directly, because audio fetching and screen wake lock need a compatible browser context.

## Deploy
Upload the extracted folder's contents to any static HTTPS host. Keep the charon folder alongside index.html. No build, backend, package installation, account, or API key is required by the app. Completion counts and voice preference are stored locally in the browser; no treadmill connection is made.

The original video workouts are advanced intervals, not a recommendation for a runner's current pace. Set treadmill speed manually; the app uses estimated distance based on time and target speed.

# BabyVoice AI — Free prototype

A no-subscription static website prototype. No paid AI API, account, or server is required.

## Run locally
Open `index.html` in a modern browser. Microphone recording generally requires HTTPS or localhost.

## Deploy with Netlify
1. Import this public GitHub repository in Netlify: **Add new site → Import an existing project**.
2. Connect GitHub and choose `babyvoice-ai`.
3. Leave the build command empty.
4. Set the publish directory to `.` (repository root).
5. Deploy. Netlify should serve `index.html` as the homepage over HTTPS.

## Important limitations
This is not a trained machine-learning baby-cry classifier. It measures basic audio characteristics (duration, average volume and waveform zero-crossing rate) and displays cautious example language. These features cannot reliably determine hunger, sleepiness, pain, or other needs. The displayed score is a demo signal estimate, not a probability. Do not use this for medical decisions or as a substitute for checking the baby.

Audio is processed locally in the browser and is not uploaded by this prototype. The last 12 interpretation summaries and feedback choices are stored in browser localStorage on that device only. Audio recordings are not stored in history and are not uploaded.

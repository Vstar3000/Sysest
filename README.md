# FocusQuest

A gamified productivity app: Pomodoro timer and stopwatch, nested tasks, habit tracker,
GATE planner, points, ranks and stats. Works offline and installs like an app.

## Use it on the web (GitHub Pages)
Repo Settings > Pages > Source: **Deploy from a branch** > `main` / `(root)`.
Your app will be live at `https://<your-username>.github.io/<repo-name>/`.
Open that link on your phone and choose **Install app** (Android Chrome) or
**Share > Add to Home Screen** (iPhone Safari).

## Get the Android APK
Go to the **Actions** tab > **Build Android APK** > **Run workflow**.
When it finishes, download **FocusQuest-debug-apk** from the run page and install it on your phone.

## Files
- `index.html` - the whole app
- `manifest.webmanifest`, `sw.js`, `icons/` - installable web app files
- `android-project/` - Capacitor config used to build the APK

# Ganit Pro 2.0

Ganit Pro 2.0 is an offline-first calculator web app packaged for Android with Capacitor. It keeps the original app's standard/scientific calculator and currency conversion concepts, and adds a navigation drawer, broad unit conversion, persistent memory, searchable history, saved items, CSV export, JSON backup/restore and share actions.

## Features
- Standard and scientific calculator (trigonometry, inverse trigonometry, logarithms, roots, powers, factorial, constants, degree/radian mode).
- Unit converter with 17 categories and metric, imperial, scientific and digital units.
- Currency converter with live rate refresh when online and cached/built-in indicative rates offline.
- Calculation history (up to 500 records), saved calculations/conversions, search, sharing and delete.
- Persistent calculator memory, CSV history export and JSON backup/restore.
- Responsive dark/light theme and navigation drawer.

## Run locally
This is a static HTML/CSS/JavaScript app. Open `index.html` in a modern browser, or serve the folder with a local static server.

## Build Android APK
Requires Node.js 22, Java 21 and Android SDK tooling.

```bash
npm install
npm run web:prepare
npx cap add android   # first time only
npx cap sync android
cd android
./gradlew assembleDebug
```

APK output: `android/app/build/outputs/apk/debug/app-debug.apk`.

GitHub Actions builds a debug APK on pushes to `main` and manual workflow dispatch. Download it from the workflow run's Artifacts section.

## Storage and privacy
History, saved items, memory and cached exchange rates are stored locally in the app/browser origin using localStorage. Export a JSON backup before clearing app storage or reinstalling. Currency rates are indicative, may be stale offline, and are not financial quotes.

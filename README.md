# Zombie Survival: APK

The game needs the Node server (multiplayer, saved world). The APK is the client and connects to it.

## 1. Run the server
Local: `cd server && npm install && npm start` (Node 18+). Phone on same Wi-Fi uses `YOUR-PC-IP:3000`.
Online: deploy `server/` to Render/Railway/Fly (start `npm start`, set `SAVE_FILE=/data/world.json`).
Use the host name as the server address (secure `wss://` is used automatically).

## 2. Get the APK (no Android Studio needed)
1. Create a GitHub repo and upload everything in this folder (keep `.github/`).
2. Open the Actions tab, run "Build APK" (it also runs on every push).
3. Download `zombie-survival-apk` from the run, unzip, install `app-debug.apk`
   (allow "install unknown apps").

Local build instead: `npm install && npx cap add android && npx cap sync android`,
then build in Android Studio (or `cd android && ./gradlew assembleDebug`).

## 3. Play
Open the app, type a name and the server address, tap PLAY. The app runs in landscape.

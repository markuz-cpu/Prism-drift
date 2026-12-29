# 🚀 Prism Drift

A fast-paced neon arcade slingshot game for Android, built with **HTML5 Canvas**, **Web Audio API**, and **Capacitor**.

## 🎮 How to Play
* **Hold Left or Right** on the screen to latch onto nearby gravitational anchors and orbit in your chosen direction.
* **Release** to slingshot tangentially toward the next anchor.
* **Gold Boost Anchors** launch you into a *Hyper Boost* state that smashes right through hazards.
* **Near-Misses** past Crimson Anomalies trigger brief slow-motion, increase your score multiplier (up to `10x`), and award bonus Prisms once you are safely past.

## ✨ Features (v1.3)
* **Infinite Mode:** *Easy*, *Medium*, and *Hard*, each with its own speed and record.
* **Levels Mode:** 24 levels on two pages with distance, Prism, and Near-Miss goals. Earn 1–3 ★; one star unlocks the next level.
* **Orb Hangar:** 8 unlockable orbs with distinct visual shaders and trails (*Aether Cyan*, *Solar Flare*, *Emerald Pulse*, *Void Phantom*, *Prismatic Shift*, *Celestial Gold*, *Nebula Core*, and *Supernova*).
* **Daily Missions & Login Streak:** Rotating daily challenges and consecutive day Prism rewards.
* **Sector Upgrades:** Choose 1 of 3 weighted random modifiers at `500m`, after another `700m`, then every `900m` (*Prism Magnet* (max 2), *Prism Cache*, *Long-Range Tether*, *Chrono Field*, *Aegis Pulse Shield*, *Combo Overdrive*, *Golden Reactor*).
* **Golden Smash:** Smashing an anomaly during a boost awards 20–50 Prisms.
* **Changing Backgrounds:** The colour shifts as you travel further.
* **Rewarded Ads (test mode):** Optional Second Chance and 2x Prisms via Google AdMob, with a consent prompt where required and an *Ad privacy* link in the menu. Set `AD_TEST = false` in `www/index.html` only for the public release.
* **Procedural Synthwave Audio & Haptics:** Dynamic Web Audio soundtrack that shifts pitch with your combo multiplier, paired with tactile vibration feedback.

## 🛠️ Building the Android App
This repository includes an automated **GitHub Actions** workflow (`.github/workflows/build-android.yml`):
1. Edit and commit changes to `www/index.html`. Every push to `main` starts a build.
2. Open the **Actions** tab and select **Build Android App** (or trigger it manually via *Run workflow*).
3. Once the build succeeds, download the **`prism-drift-google-play-bundle`** artifact from the summary page.
4. Upload `app-release.aab` to Google Play Console, or install `app-debug.apk` on a test device.

Signing requires the repository secrets `KEYSTORE_BASE64`, `KEYSTORE_PASSWORD`, and `KEY_ALIAS`.

## 📁 Project Structure
* `www/index.html` — Complete game engine, rendering pipeline, procedural audio, and UI.
* `capacitor.config.json` — Capacitor app configuration (`com.prismdrift.arcade.ee`).
* `.github/workflows/build-android.yml` — Automated signed Android App Bundle and debug APK pipeline.
* `assets/icon.png` — App icon source.
* `package.json` — Capacitor and AdMob plugin dependencies.
* `privacy.html` — Privacy policy (served with GitHub Pages).
* `CHANGELOG.md` — Version history.

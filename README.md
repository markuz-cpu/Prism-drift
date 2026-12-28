# 🚀 Prism Drift

A fast-paced neon arcade slingshot game for Android, built with **HTML5 Canvas**, **Web Audio API**, and **Capacitor**.

## 🎮 How to Play
* **Hold Left or Right** on the screen to latch onto nearby gravitational anchors and orbit in your chosen direction.
* **Release** to slingshot tangentially toward the next anchor.
* **Gold Boost Anchors** launch you into a *Hyper Boost* state that smashes right through hazards.
* **Near-Misses** past Crimson Anomalies trigger brief slow-motion, increase your score multiplier (up to `10x`), and award bonus Prisms once you are safely past.

## ✨ Features (v1.2)
* **Infinite Mode:** *Easy*, *Medium*, and *Hard*, each with its own speed and record.
* **Levels Mode:** 12 levels with distance, Prism, and Near-Miss goals. Earn 1–3 ★; one star unlocks the next level.
* **Orb Hangar:** 6 unlockable orbs with distinct visual shaders and trails (*Aether Cyan*, *Solar Flare*, *Emerald Pulse*, *Void Phantom*, *Prismatic Shift*, and *Celestial Gold*).
* **Daily Missions & Login Streak:** Rotating daily challenges and consecutive day Prism rewards.
* **Sector Upgrades:** Choose 1 of 3 run modifiers every `500m` (*Long-Range Tether*, *Prism Magnet*, *Aegis Pulse Shield*, *Combo Overdrive*).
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
* `privacy.html` — Privacy policy.

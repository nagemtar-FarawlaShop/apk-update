# apk-update Copilot instructions

This repository documents and coordinates Android OTA updates; it is not the Expo update server. Read `AGENTS.md`, `README.md`, and `PROJECT_MAP_AR.md` first. The Android source is the private `apk` repository. Current OTA delivery is published to Expo EAS by the workflow in `apk` using `EXPO_TOKEN`. Do not claim an update was delivered unless the EAS workflow and target channel are verified. Native changes require a new signed APK/AAB. Never add secrets or imply that GitHub alone provides OTA.

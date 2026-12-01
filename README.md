# Mini Display Studio — Web Edition

A standalone, mobile-first virtual companion inspired by the ESP32 Mini Display Studio project.

## Features
- Animated pixel-inspired cat with mood interactions
- Dhaka clock (Asia/Dhaka)
- Dhaka weather from Open-Meteo
- Snake, reaction test, Flappy Mochi, Space Shooter and Meteor Blaster
- Calendar, alarm, reminders, music visualizer and settings
- Local preferences saved in the browser
- Installable PWA with offline app-shell caching

## Publish with GitHub Pages
1. Create a GitHub repository named `mini-display-studio`.
2. Upload all files in this folder to the repository root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select **main** and **/(root)**, then Save.
6. Wait for the Pages URL to appear. Open it on your phone.
7. On iPhone Safari, tap **Share → Add to Home Screen**. On Android Chrome, use **Install app** or **Add to Home screen**.

## Notes
- This is the browser-only edition; it does not control an ESP32.
- Weather requires an internet connection.
- The alarm and reminders work while the page is open; browser background execution is not guaranteed.
- User settings are stored locally in the browser.

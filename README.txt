REDMI WEATHER STATION
====================

WHAT'S INCLUDED
- index.html: complete clock + weather application
- manifest.webmanifest: Android install/PWA settings
- sw.js: caches the app shell for quicker repeat loading
- icon.svg: app icon

FEATURES
- Large live clock with seconds and date
- Current temperature, condition, humidity and wind
- Six-hour forecast
- Weather refresh every 15 minutes
- City setting and 12/24-hour clock option
- Fullscreen button and Screen Wake Lock request where supported
- Weather data from Open-Meteo; no API key required

RECOMMENDED INSTALLATION (HTTPS HOSTING)
1. Upload the four files to a static HTTPS host, preserving their names and same folder.
   Examples: GitHub Pages, Cloudflare Pages, Netlify.
2. Open the published HTTPS URL in Chrome on the Redmi Note 7 Pro.
3. Tap the three-dot menu > Add to Home screen (or Install app, if offered).
4. Launch the installed app from the home screen.
5. Tap the gear icon and set your city if Thanjavur is not correct.
6. Tap FULLSCREEN if the browser is showing its controls.
7. Keep the phone on a stable stand and connect a reliable charger.

QUICK TEST ON A COMPUTER
- Open a terminal in this folder.
- Run: python -m http.server 8000
- Open http://localhost:8000 in a browser.
  For phone testing on the same Wi-Fi, use the computer's LAN IP instead of localhost.
  PWA installation and Screen Wake Lock generally require HTTPS (localhost is treated as secure).

IMPORTANT DISPLAY NOTES
- Redmi Note 7 Pro uses an LCD, not an AMOLED panel. This is not true pixel-only AOD.
- The page requests the browser Screen Wake Lock API, but Android/Chrome may release it or not support it in some conditions.
- Set Android screen timeout to the longest available setting. If the screen turns off, check battery optimization and browser settings.
- Use low but readable brightness. Continuous LCD use consumes power and creates heat; do not cover the phone or leave it in direct sunlight.
- If the battery is swollen, unusually hot, or damaged, do not leave it plugged in unattended.
- Weather requires internet. The clock and date run locally.

WEATHER SOURCE
Open-Meteo forecast and geocoding APIs. Weather values are approximate forecasts, not instrument readings.

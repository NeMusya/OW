# OW!

A lightweight Progressive Web App (PWA) starring [**MeQuot**](icon.png) that uses your iPhone's accelerometer to detect free fall and play the **Wilhelm Scream** whenever you drop your phone.

Built to bypass the $99/year Apple Developer fee while still installing onto the iOS Home Screen and working offline.

## Please, for the love of god
Do not complain if something doesn't work on your Android. Please, only open an issue if you are 100% sure you have an iPhone ([iPhone 4](https://en.wikipedia.org/wiki/IPhone_4) or higher / iPhone running [iOS 16.4](https://en.wikipedia.org/wiki/IOS_16) or higher)

## Features
- **Real-Time Free-Fall Detection:** Uses the `DeviceMotionEvent` API to measure total G-force (`0 G` = free fall).
- **Adjustable Sensitivity:** Tune the trigger threshold from `0.10 G` (strict drop) to `0.50 G` (hair-trigger).
- **iOS Home Screen Ready:** Launches full-screen without Safari's address bar via `manifest.json`.
- **Offline Support:** Caches all assets locally using a Service Worker (`sw.js`) so it works in Airplane Mode.
- **Screen Wake Lock:** Keeps the display awake while armed so iOS doesn't pause motion sensors.

## How to Install on iPhone
1. Open the live [GitHub Pages](https://nemusya.github.io/OW/) link in **Safari**.
2. Tap the **Share** button (square with an upward arrow).
3. Scroll down and tap **Add to Home Screen**.
4. Open **OUCH!!!** from your Home Screen, tap **ARM OUCH!!!**, grant motion permissions, and drop your phone onto a soft pillow or bed!

## Project Files
- `index.html` — UI, G-force math, sensitivity slider, and audio trigger
- `manifest.json` — PWA metadata and standalone display config
- `sw.js` — Offline caching service worker
- `icon.png` — MeQuot app icon
- `wilhelm.mp3` — Public-domain Wilhelm scream audio

## Disclaimer
WARNING: THE AUTHOR AND [MEQUOT](icon.png) STRONGLY RECOMMEND AGAINST DROPPING YOUR DEVICE AND/OR TESTING FREE-FALL DETECTION IN UNCONTROLLED ENVIRONMENTS. DOING SO CAN HAVE UNINTENDED, UNFORESEEN, AND DANGEROUS CONSEQUENCES, INCLUDING RENDERING THE DEVICE PERMANENTLY UNUSABLE, VOIDING YOUR MANUFACTURER WARRANTY, VIOLATING APPLICABLE LOCAL LAWS OR SAFETY REGULATIONS, OR CAUSING SEVERE PROPERTY DAMAGE, ELECTRICAL SHOCK, ELECTROCUTION, AND/OR SERIOUS BODILY INJURY, INCLUDING DEATH. BY USING THIS SOFTWARE, YOU ASSUME ALL RISKS AND LIABILITY FOR ANY RESULTING DAMAGE OR HARM.

## Credits
To the Die of Death dev team, Saucefy10 for [MeQuot](icon.png)

## License
MIT

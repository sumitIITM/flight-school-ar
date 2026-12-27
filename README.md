# Flight School AR: the drone on the cover

Point a phone at the printed guidebook cover and the exploded drone lifts off the page.

## Run it on this Mac
Double-click `Open on this Mac.command`, in the folder above this one. It opens in your browser, and the camera button uses the Mac's webcam.

## Put it online with GitHub Pages
1. The files in this folder go in a public GitHub repository, with `index.html` at the top level.
2. In the repository, open Settings > Pages, choose the `main` branch and `/ (root)`, then Save.
3. Open the https link on your phone, tap **Open the camera**, allow it, and fit the whole cover in the frame.

## What each file does
- `index.html`: the whole experience. All English and Hindi text sits near the top, under WORDS.
- `targets.mind`: tracking data compiled from the finished cover. If the cover artwork changes, this must be compiled again.
- `cover.jpg`, `drone.svg`: the scan guide and the start screen art.
- `vendor/`: three.js 0.160 and MindAR 1.2.5, kept locally so nothing loads from other sites.

## Good tracking
- Print the cover at 100%, matte if you can. Gloss glare is the usual reason tracking drops.
- Keep at least the title and the drawing in view while it locks. After that it stays on screen even if you look away.

## Controls
Tap a part to fit it or remove it. Tap the flight controller to connect, then slide the orange button up to start the motors. Use the throttle to lift off, and the motions button for hover, pitch, roll, yaw, circle, spin and flip. The ? button explains each step. Drag to turn the drone, pinch to resize it.

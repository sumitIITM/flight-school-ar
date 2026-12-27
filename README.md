# Flight School AR: the drone on the cover

Point a phone at the printed guidebook cover and the exploded drone lifts off the page.

## Run it on this Mac
Double-click `Open on this Mac.command`, in the folder above this one. It opens in your browser, and the camera button uses the Mac's webcam.

## Online
Live at https://sumitiitm.github.io/flight-school-ar/ and hosted with GitHub Pages from https://github.com/sumitIITM/flight-school-ar

Open the link on a phone, tap **Open the camera**, allow it, and fit the whole cover in the frame. To update the site, upload the changed files to that repository. The link stays the same.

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

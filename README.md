# Practice pad

A metronome + soft synth pad setlist app for worship practice. It's a static
site (no server code), so any static host works. After the first visit it
works offline and can be installed to the home screen.

## Put it online for free with GitHub Pages

1. Create a free account at github.com if you don't have one.
2. Make a new public repository, e.g. `practice-pad`.
3. On the repository page choose **Add file → Upload files** and drag in all
   the files from this folder (index.html, manifest.webmanifest, sw.js,
   icon-192.png, icon-512.png). Commit.
4. Go to **Settings → Pages**. Under "Build and deployment", set Source to
   **Deploy from a branch**, branch **main**, folder **/ (root)**. Save.
5. After a minute your app is at `https://YOUR-NAME.github.io/practice-pad/`.

## Install on Android

Open the address in Chrome. Tap **Install** in the app's header (or Chrome's
menu → **Add to Home screen / Install app**).

## Sharing setlists

The address always contains the current setlist after `#s=`, updated as you
edit. Tap the share icon to send it. When a friend opens the link, the
setlist loads, and their own previous songs can be brought back from the
banner at the top.

## Updating

Upload the new index.html over the old one and change `VERSION` in sw.js
(e.g. `practice-pad-v2`) so installed copies pick up the change.

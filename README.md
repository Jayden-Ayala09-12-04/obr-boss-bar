# Boss Bar for Owlbear Rodeo

A soulslike boss health bar pinned to the top of everyone's screen. Segment notches for phases, a trailing damage chip that drains a beat behind the real bar, and an optional second bar underneath for posture, Burden, Rejection, or anything else you track.

Four files. No build step, no npm, no framework.

```
manifest.json      the extension descriptor
background.html    the renderer, runs for every player
panel.html         the GM control panel
icon.svg           the action icon
```

## Hosting it

Owlbear Rodeo loads extensions from a URL, so these files need to live somewhere public over HTTPS. GitHub Pages is free and takes about five minutes.

1. Make a new public repository on GitHub. Call it `obr-boss-bar`.
2. Upload all four files to the root of the repository. Not in a subfolder.
3. Go to **Settings**, then **Pages** in the left sidebar.
4. Under **Source** pick `Deploy from a branch`. Set the branch to `main` and the folder to `/ (root)`. Save.
5. Wait a minute or two. Pages will show you a URL like `https://yourname.github.io/obr-boss-bar/`.
6. Your manifest URL is that address plus `manifest.json`:

```
https://yourname.github.io/obr-boss-bar/manifest.json
```

Netlify Drop (`app.netlify.com/drop`) works too if you would rather drag a folder onto a page than use git.

## Installing it

1. Open your Owlbear Rodeo room.
2. Click the **Extensions** icon, then **Add Extension**.
3. Paste the manifest URL and confirm.

The players in the room do not need to install anything. The background page loads for everyone automatically, so they will see the bar the moment you turn it on.

## Using it

Click the **Boss Bar** action in the top left. Players who open it just see a note saying the GM controls it.

- **Show bar** turns it on for the whole room. Nothing reaches the players before you press it, so you can set a boss up in advance.
- **Segments** draws the phase notches. Set it to 3 for a three-seal fight and the bar splits into thirds.
- **Break a seal** snaps the health down to the next notch and zeroes the second bar. That is the Deathblow button.
- **Posture bar** turns on the second, thinner bar underneath. Label it Burden for Kangsong or Rejection for Solomon.
- The two preset buttons fill in both executioners with their real numbers, segments, and colours.

## Notes on how it works

Owlbear has no screen-anchored UI layer for extensions, so the bar is drawn as **local items**: shapes and text that exist only on each person's own client and are never synced to the room. The renderer polls the viewport about sixteen times a second and moves those items so they sit at a fixed spot on screen no matter where anyone has panned or zoomed. Because they are local, everyone's bar stays put independently, and the actual numbers travel through scene metadata so all of you see the same values.

The shapes sit on the `CONTROL` layer, are locked, and have hit detection disabled, so nobody can accidentally select or drag the bar.

On first load the renderer draws one invisible test rectangle and measures it to work out whether Owlbear anchors rectangles from their corner or their centre, then throws it away. That means the bar lines up correctly without you having to nudge any offsets by hand.

## If something looks wrong

- **Bar does not appear at all.** Make sure a scene is open. Local items need an active scene, and the renderer waits for one.
- **Bar appears but does not follow the screen.** Your browser may be throttling the background iframe. Keep the Owlbear tab focused.
- **Bar is in the wrong place vertically.** Change `L.top` near the top of `background.html`. It is in screen pixels from the top edge.
- **Bar is too wide or too narrow.** `L.barWidth` is a fraction of the viewport width, clamped by `L.minWidth` and `L.maxWidth`.
- **You want the chip to drain faster or slower.** `L.chipSpeed` is the fraction of the bar it drains per second.
- **Nothing works after you edit a file.** GitHub Pages caches hard. Bump the `version` in `manifest.json`, then remove and re-add the extension in your room.

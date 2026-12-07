# Lab Step 09 — App icon + launch screen

**Goal:** a real app icon and a branded launch screen — and two real
iOS gotchas learned the hard way.

**You'll need:** a 1024×1024 icon PNG (generate one with an image tool,
draw it programmatically, or ask the AI to render it with PIL — the
solution's `make_icon.py` approach) and a smaller transparent glyph
for the splash.

## Prompt

```text
Add an app icon + launch screen to LocalAI:

1. AppIcon.appiconset: single 1024×1024 AppIcon.png
   (ASSETCATALOG_COMPILER_APPICON_NAME = AppIcon in the spec).

2. LaunchScreen.storyboard (NOT the UILaunchScreen plist dict — the
   dict's UIImageName path failed repeatedly: a 3x-only catalog image
   rendered as a black screen): a view controller with the navy
   background color, a centered UIImageView using image "SplashArt",
   and two labels — small-caps cyan "MOBILE APP DEV" over bold white
   "Movies with Local AI" — stacked under the glyph.
   Info.plist: UILaunchStoryboardName = LaunchScreen.

3. SplashArt images: put SplashArt.png / @2x / @3x in the bundle as
   LOOSE resource files (top level of the app target's sources) —
   the launch-screen renderer cannot reliably resolve asset-catalog
   images; loose files always work. Keep the imageset too if you like.

4. iOS caches launch screens hard across reinstalls — if an old splash
   persists: delete the app, restart the device, reinstall. Renaming
   the asset also busts the cache.
```

## What you should get

- Home screen shows the film-frame icon
- Cold launch: navy → glyph → title, ~300ms

## Verify

Delete the app + restart the device + reinstall if the old splash
lingers — that cache is the whole lesson.

## If it breaks

- Black/blank splash → you're using `UILaunchScreen` UIImageName with a
  catalog image — switch to the storyboard + loose PNGs above.
- Glyph is huge/clipped → the image renders at points==pixels without a
  declared scale — that's why the storyboard + multi-scale PNGs matter.

## Commit point

`git commit -am "Step 09: icon + launch screen"`

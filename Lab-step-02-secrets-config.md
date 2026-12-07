# Lab Step 02 — Build config + secrets (TMDB token)

**Goal:** the TMDB token lives in a gitignored xcconfig, is injected
into Info.plist at build time, and is readable from Swift — never
hard-coded in source.

**You'll need:**
- Your **TMDB API Read Access Token** (the long `eyJ…` v4 token, not
  the shorter v3 key)
- Your **Apple development Team ID** — find it in Xcode → Settings →
  Accounts → your team → "Team ID". Needed later for device builds;
  put it in now while you're here.

## Prompt

```text
Set up build configuration for LocalAI:

1. Create Config/Secrets.xcconfig containing:
     TMDB_READ_ACCESS_TOKEN = <my token, I'll paste it myself>
     DEVELOPMENT_TEAM       = <my team id>
   Add it to .gitignore — this file must never be committed.

2. Create Config/Config.xcconfig which does `#include? "Secrets.xcconfig"`
   so shared settings live in a committed file and secrets stay local.

3. Point the target's Debug and Release configurations at
   Config/Config.xcconfig (in project.yml: configFiles for the target).

4. In LocalAI/Info.plist add:
     <key>TMDBReadAccessToken</key><string>$(TMDB_READ_ACCESS_TOKEN)</string>
   so the token is injected at build time.

5. Create Config/AppConfig.swift (or LocalAI/AppConfig.swift) exposing
   `Bundle.main.object(forInfoDictionaryKey: "TMDBReadAccessToken")`
   as a typed String property, throwing a clear error if missing.

Regenerate the project and verify: after a build, the value
$(TMDB_READ_ACCESS_TOKEN) must resolve inside the built app's Info.plist.
```

## What you should get

- `Config/Config.xcconfig` (committed) + `Config/Secrets.xcconfig` (ignored)
- `DEVELOPMENT_TEAM` resolves in build settings without ever opening
  Signing & Capabilities
- A `tmdbToken` accessor in Swift

## Verify

Paste your real token into `Config/Secrets.xcconfig`, rebuild, then ask
the AI to print the *length* of the token inside the built Info.plist
(never the value itself).

## If it breaks

- Empty token at runtime → the `#include?` path is relative to the
  *including* file — keep both xcconfigs in `Config/` together.
- Team resets after `xcodegen` → that's exactly why it's in
  Secrets.xcconfig — GUI-set teams get wiped on regeneration.

## Commit point

`git add -A && git commit -m "Step 02: config + secrets plumbing"`
(confirm `Secrets.xcconfig` is NOT staged — `git status` first!)

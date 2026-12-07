# Lab Step 01 — Project scaffold + demo gallery

**Goal:** a building SwiftUI app named `LocalAI` whose home screen is a
gallery listing four demos. Each row can be a placeholder screen for now.

**You'll need:** nothing external. `xcodegen` if you want the spec-driven
setup the solution uses (`brew install xcodegen`) — otherwise a plain
Xcode "iOS App" project works too; adjust the prompt accordingly.

## Prompt

```text
Create a new SwiftUI iOS app called LocalAI (bundle id edu.fau.localai,
iOS 26 deployment target, targeted device family iPhone+iPad) generated
with XcodeGen from a project.yml spec in the repo root.

The app's root view is a NavigationStack gallery titled "Local AI Demos".
Define a Demo enum (CaseIterable, Identifiable) with four cases:
  concierge     "Movie Concierge"       subtitle "TMDB reviews summarized on-device — the flagship"   icon "popcorn.fill"
  foundation    "Built-in Chat"         subtitle "Apple's ~3B model ships with iOS — zero download"    icon "sparkles"
  chat          "Chat Playground"       subtitle "Download a model from Hugging Face and talk to it"   icon "bubble.left.and.bubble.right.fill"
  extraction    "Structured Extraction" subtitle "Free text in, structured JSON out"                   icon "curlybraces"

Each row is a NavigationLink to a placeholder view for that demo
(a Text + navigationTitle is fine for now — real UI comes later).
Generate the project with xcodegen and build it for the iOS Simulator
to prove it compiles.
```

## What you should get

- `project.yml`, `LocalAI.xcodeproj`, and `LocalAI/` sources:
  `LocalAIApp.swift` + `Demos/DemoGalleryView.swift` + placeholder views
- **BUILD SUCCEEDED** in the build log, four rows in the gallery

## Verify

Run it in the simulator — four rows, each opens a placeholder page with
the right title.

## If it breaks

- `xcodegen: command not found` → `brew install xcodegen`, or skip the
  spec and ask the AI for a normal `.xcodeproj` layout instead.
- Version/skirmishes: iOS 26 deployment target needs Xcode 26+.

## Commit point

`git init && git add -A && git commit -m "Step 01: gallery scaffold"`

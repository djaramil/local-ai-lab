# Lab Answers — Instructor Notes

What each step should produce, what to check when grading, and where
students reliably get stuck. Reference implementation: `../local-ai/`.

**Global grading stance:** the prompts produce *working code*, not
perfect code. Grade on: does it run, does the student understand what
landed in their repo, are secrets/config handled correctly. The "read
the diff" rule in the README is the academic-integrity line — a student
who can't explain their `TMDBService` didn't do the lab.

---

## Step 01 — Scaffold

**Expected:** XcodeGen-generated project, `Demo` enum driving the
gallery, placeholder destinations. Clean build on sim.

**Check:** gallery shows all four rows; `project.yml` regenerates the
project (`xcodegen` is idempotent — ask them to run it twice).

**Common trip:** students who skip `brew install xcodegen` and create a
plain project — fine, accept it; the point is the gallery pattern, not
the generator.

## Step 02 — Secrets

**Expected:** `Config/Secrets.xcconfig` gitignored, `Config.xcconfig`
includes it via `#include?`, token reaches Info.plist,
`DEVELOPMENT_TEAM` in build settings, typed accessor in Swift.

**Check:** `git status` — Secrets.xcconfig must NOT be tracked. This is
a graded checkpoint; committing the token is the canonical mistake.

**Common trip:** token in `Secrets.xcconfig` but project still uses a
GUI-set team — regen wipes it (that's *why* it's in the xcconfig).
Empty token → wrong include path (relative to including file).

## Step 03 — Movie service

**Expected:** `Movie`/`Review` models, `MovieService` protocol,
`TMDBService` with real endpoints, DTO→model mapping, poster URL
helper, proof-of-life output (real titles printed).

**Check:** `detailsAndReviews` populates `movie.reviews` with real
text — review score lives in `author_details.rating` (ask this as a
quiz question).

**Common trip:** v3 key instead of v4 token → 401. Asking the AI to
"make it work" without the harness printing real titles = students
shipping decode errors they never saw.

## Step 04 — Concierge UI

**Expected:** trending list w/ posters, debounced search, detail sheet,
stub summarize. VM talks to `MovieService` only.

**Check:** search for "interstellar" → 2014 movie found. Empty state
exists. No URL/JSON code in the ViewModel (grep it).

## Step 05 — FoundationModels

**Expected:** `Summarizer` protocol, `FoundationSummarizer` with real
review text in the prompt (capped), "Summarized by Apple Intelligence"
caption, Built-in Chat streaming, graceful unavailable screens.

**Check:** the summary *references the actual reviews* — a generic
movie summary means review text never reached the prompt (the #1
failure mode; it's silent). Built-in Chat must REPLACE last message on
stream (cumulative snapshots) — appending produces word salad.

**Common trip:** on an ineligible device, summarize() silently no-ops
instead of showing the unavailable message — check their error path.

## Step 06 — MLX Playground

**Expected:** packages resolved, `ModelManager` with phases +
HF progress, `sending` session handoff, streaming + stats line,
simulator gating.

**Check:** a real chat with the stats footer (`N tokens · X tok/s`).
Ask which device they ran on — "simulator" means they didn't run it.
The session-rewire on `phase == .ready` (the dead-send bug) is worth
asking about directly: *why does send() need the session wired even
when the model is loaded?*

**Common trip:** macro trust dialog dismissed → `MLXHuggingFaceMacros`
errors; CLI builds need `-skipMacroValidation`. SIGABRT on sim launch
→ `Memory.cacheLimit` isn't gated.

## Step 07 — Dual backend

**Expected:** `MLXSummarizer`, `available()` filtered by `isReady`,
segmented picker when >1 backend, cancellable summarize tasks,
honest captions.

**Check:** same movie, switch backends → *different* summary text with
matching captions. Ask them to explain why the reviews are cached
(same input = fair comparison).

**Common trip:** picker shows "Apple Intelligence" on an ineligible
device → `isReady` isn't real. Stale summary after switching → task
not cancelled.

## Step 08 — Extraction

**Expected:** `@Generable ReviewAnalysis` with `@Guide` annotations,
typed result card, unavailable gate.

**Check:** the card values are *plausible* for their pasted review —
copied output fields (e.g., sentiment always "positive") means the
response isn't bound to the input. `ratingGuess` respects `.range(1...10)`.

## Step 09 — Icon + splash

**Expected:** `AppIcon.appiconset`, `LaunchScreen.storyboard`,
`UILaunchStoryboardName`, **loose** SplashArt PNGs in the bundle.

**Check:** cold launch shows navy+glyph+title. If they used the
`UILaunchScreen` dict and it "works on my machine" — ask about the
3x-rendition failure; the storyboard is the reliable answer.

**Common trip:** stale splash after rebuild → delete + restart +
reinstall (it's the OS cache, not their code).

## Step 10 — Wrap

**Expected:** one stretch attempt (doesn't need to finish — process
matters), discussion answers.

---

## Quick oral checks (pick 2-3 per student)

1. Where does your TMDB token live, and why is `DEVELOPMENT_TEAM` in
   the same file?
2. Walk the concierge path from tap to summary — what objects does the
   text flow through?
3. Why does `loadSession` return `sending`? What breaks if you share
   the session?
4. Your phone can't run Apple Intelligence — why does the concierge
   still summarize?
5. What's `@Guide` actually constraining — the prompt, or the decoder?

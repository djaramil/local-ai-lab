# Lab: Movies with Local AI

Build an iOS app that runs **two different on-device LLMs** — Apple's
built-in model *and* an open model downloaded from Hugging Face — and
uses them to summarize real movie reviews. No server AI: everything
generates on the phone.

Each step gives you a **prompt to paste into your AI coding agent**
(Devin, Cursor, Claude Code — anything that can edit files and run
`xcodebuild`), the materials you must supply, and a way to verify the
step worked before moving on.

## What you're building

| Screen | What it does |
|---|---|
| Movie Concierge | TMDB trending feed → tap a movie → reviews summarized **on-device** by a backend you pick (Apple Intelligence *or* MLX Llama) |
| Built-in Chat | Chat with Apple's ~3B model — zero download |
| Chat Playground | Download an LLM from Hugging Face, stream tokens, see tok/s |
| Structured Extraction | Paste a review → typed JSON out (`@Generable`) |

## Prerequisites

- A Mac with **Xcode 27+** installed and the license accepted
- A free **TMDB API Read Access Token** (v4) — get it at
  themoviedb.org → Settings → API → Developer. Verify your email first.
- An Apple ID signed into Xcode (free Personal Team is fine) — needed
  to run on a real iPhone or "My Mac (Designed for iPad)"
- An AI coding agent that can edit files and run builds

## Hardware reality check

- **iPhone 15 Pro or newer / any M-series Mac** → both backends work
- **iPhone 15 / 14 / older** → MLX works, Apple Intelligence doesn't
  (that's part of the lesson)
- **iOS Simulator** → Apple Intelligence works (delegated to your Mac),
  MLX cannot run there — its GPU lacks the Metal features MLX needs

## Rules of the lab

1. **Paste the prompt, read the diff.** The AI writes code *you* own.
   If you can't explain a file, ask it to explain before continuing.
2. **Verify each step** with the check listed — don't batch steps.
3. Commit after each green step: `git add -A && git commit`.

## Steps

| Step | Title | You'll need |
|---|---|---|
| [01](Lab-step-01-scaffold.md) | Project scaffold + demo gallery | — |
| [02](Lab-step-02-secrets-config.md) | xcconfig, secrets, Info.plist | TMDB token |
| [03](Lab-step-03-movie-service.md) | Movie model + TMDB service | TMDB token |
| [04](Lab-step-04-concierge-ui.md) | Concierge list + detail sheet | — |
| [05](Lab-step-05-foundation-models.md) | Apple Intelligence backend + Built-in Chat | — |
| [06](Lab-step-06-mlx-playground.md) | MLX download + chat | signing team |
| [07](Lab-step-07-dual-backend.md) | Backend picker in concierge | MLX model loaded |
| [08](Lab-step-08-extraction.md) | @Generable structured output | Apple Intelligence device |
| [09](Lab-step-09-icon-splash.md) | App icon + launch screen | — |
| [10](Lab-step-10-stretch.md) | Wrap-up + stretch ideas | — |

Companion video: *"Every Size Local AI in 24 Minutes"* — Tina Huang
(youtube.com/watch?v=rPGJhrunbxo). Finished reference app lives in the
`local-ai` directory next to this one.

# Lab Step 06 — MLX: download a model + Chat Playground

**Goal:** add the MLX Swift packages, a `ModelManager` that downloads a
Hugging Face model with real progress, and a Chat Playground that
streams tokens with a tok/s meter. **This is the flagship step.**

**You'll need:**
- A **signing Team** set (Step 02 put it in Secrets.xcconfig — verify
  it resolves)
- A real GPU: **physical iPhone/iPad or "My Mac (Designed for iPad)"** —
  the iOS Simulator *cannot* run MLX (sim GPU lacks the Metal features;
  app must gate MLX behind `#if !targetEnvironment(simulator)`)
- ~1 GB free for the default 1B model

## Prompt

```text
Add MLX model loading + a chat demo to LocalAI:

1. SPM packages (in project.yml dependencies):
   github.com/ml-explore/mlx-swift-lm (latest release) — products
   MLXLLM, MLXLMCommon, MLXVLM; it pulls mlx-swift transitively.
   NOTE: command-line builds need -skipMacroValidation; in Xcode click
   "Trust & Enable" once when prompted (it's MLXHuggingFaceMacros).
   Xcode 26+: `xcodebuild -downloadComponent MetalToolchain` first.

2. Services/ModelManager.swift (@Observable @MainActor, app-wide via
   @Environment):
   - ModelOption enum: Llama-3.2-1B-Instruct-4bit (default),
     Llama-3.2-3B-Instruct-4bit, a ~4B stretch option — use
     LLMRegistry / MLXModelRepository ids from mlx-community
   - Phase enum: idle → downloading(progress) → loadingWeights →
     ready / failed(error)
   - load(): loadModelContainer(from: repo, using: tokenizerLoader,
     configuration:, progress:) — free function in MLXLMCommon; report
     fractionCompleted via the progress handlers, then create a
     ChatSession from the container
   - loadSession() -> sending ChatSession — IMPORTANT: ChatSession is
     single-task/non-Sendable; hand it to the caller via a `sending`
     return (the package documents this pattern — check its
     skills/mlx-swift-lm/SKILL.md + references/ in the checkout)
   - gate every MLX touch behind #if !targetEnvironment(simulator):
     Memory.cacheLimit in init SIGABRTs on the sim GPU — learned the
     hard way; loadSession should throw a friendly "simulator can't
     run MLX" error instead

3. Chat Playground (Demos/ChatPlayground/): model picker in the toolbar,
   ModelStatusView showing phase + a download progress bar, chat
   bubbles + input bar, streaming via session.streamDetails /
   stream tokens, and a stats line on completion:
   "N tokens · X tok/s · prompt Ys" from GenerateCompletionInfo.
   IMPORTANT wiring: a session must be handed to the view whenever
   phase == .ready — including when the model was loaded by another
   screen (re-wire on appear/onChange of phase, loadSession() returns
   instantly if cached). Send while generation runs should be a stop
   button instead.
```

## What you should get

- Download progress bar fills (~0.7 GB for 1B), then `ready`
- Chat streams tokens; the stats line prints e.g.
  `227 tokens · 46.9 tok/s · prompt 0.35s`

## Verify

On the Mac (Designed for iPad) or a physical device: load → chat →
watch tok/s. Then switch models and confirm weights reload.

## If it breaks

- SIGABRT at launch on simulator → `Memory.cacheLimit` touched Metal —
  gate it (this exact crash is the reason for the `#if` guards).
- `sending`/non-Sendable errors → read the package's concurrency doc;
  don't fight it — transfer the session, don't share it.
- Send button does nothing when model shows ready → the session wasn't
  wired (see the IMPORTANT note in the prompt).

## Commit point

`git commit -am "Step 06: MLX playground — real on-device inference"`

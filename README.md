# redefained

Everything from **Xcode development redefAIned** — a live-coded talk given at WeAreDevelopers World Congress 2026, Berlin.

The talk is about two shifts happening at once: **AI that builds the app**, and **AI that lives inside the app**. Nothing here was pre-recorded. Nothing here is cleaned up afterwards.

---

## What's in here

| | |
|---|---|
| `redefained.html` | The slides. One file, no CDN, no network. Open it in any browser, press `F` for fullscreen. |
| `PROMPT.md` | The prompt given to the coding agent, verbatim. |
| `talk-text.md` | The text pasted into the finished app, on stage, to generate flashcards about the talk itself. |
| `FMCheck/` | A tiny project that answers two questions: is the model there, and does it do what you asked? |
| `Flashcards/` | What the agent built from `PROMPT.md`. Unedited. |

---

## Requirements

- **macOS 26** (Tahoe) on Apple silicon
- **Xcode 26.3** or later — agentic coding arrived in 26.3
- **Apple Intelligence enabled** in System Settings, and the model finished downloading

Simulators do not carry their own model. They borrow the one macOS downloaded, so Apple Intelligence must be on for the **Mac**, not just for the simulated device. The simulator must run iOS 26 or later.

---

## Start with FMCheck

Before anything else, find out whether the model exists on your machine and how long it takes to answer.

Open `FMCheck`, look at `ContentView.swift`, and run the `#Playground` block in the canvas (`Editor → Canvas`).

Two things are worth watching.

**Availability is a flag, not an answer.** It returns instantly, because nothing loads and nothing generates. The first `respond` is the real test: the model gets pulled into memory and produces tokens. Expect a couple of seconds cold, faster once warm.

**The model is fluent long before it is obedient.** Ask it to say hello in three words and it will happily return one. That isn't a bug and it doesn't throw. It's the reason guided generation exists.

The second playground shows the fix: a `@Generable` type with `@Guide(.count(3))`. The model is no longer asked for three strings — tokens that would break the shape are simply not available to sample. Wrong output isn't rejected. It's unreachable.

---

## Flashcards

The app was built from a single prompt (see `PROMPT.md`) by an agent running inside Xcode. Clean build, first attempt, four minutes and forty-one seconds.

That number is real, and it is also a greenfield, three-file, single-framework app with no legacy code, no dependencies, no team conventions, and no CI. Every one of those absences is where the time actually goes.

Roughly fifteen lines talk to the model:

```swift
@Generable
struct Flashcard {
    @Guide(description: "A question about the text")
    var question: String
    @Guide(description: "The answer, in one sentence")
    var answer: String
}

let session = LanguageModelSession()
let stream = session.streamResponse(to: notes, generating: [Flashcard].self)

for try await snapshot in stream {
    cards = snapshot   // [Flashcard.PartiallyGenerated]
}
```

Each `snapshot` is not a text delta. It is the whole array as it currently stands, with fields filling in as the model commits to them. Assigning it to state is the entire rendering strategy — the cards appear one at a time because you are watching decoding, not an animation of it.

The rest of the file is a card that flips.

---

## The slides

`redefained.html` is a single self-contained file. reveal.js is inlined; there are no external requests. It works from `file://`, on a plane, in a conference basement with no Wi-Fi.

Coral **i** circles open modals with the parts that didn't fit on a slide — what changed between Xcode 26 and 26.3, what the Model Context Protocol actually is, where Foundation Models stops being useful.

---

## What this does not solve

The talk ends with ten questions it cannot answer well, and neither can this repository. A few of them:

- The agent removes the typing, not the thinking. A vague prompt returns a confident, wrong app — quickly.
- Compiling is not correctness. The agent closed its loop. You still have to close yours.
- The bottleneck moved from writing code to reading it. Almost nobody has re-staffed for that.
- The loop that taught most of us to program — write, fail, read the error, understand — is precisely the loop the agent now closes on itself.
- The agent reads your entire codebase and sends it to a third party. Apple says so in its own settings panel. The model inside the app sends nothing anywhere. Same editor, opposite privacy properties.

Autonomy shifted to the model. Responsibility did not move an inch.

---

## Contact

Milan Todorović — milan.todorovic@crossover.rs

Apple Certified Trainer. Speaking at WeAreDevelopers since 2018.

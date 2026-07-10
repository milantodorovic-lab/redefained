# The prompt

This is what was typed into the coding agent, once, on stage. Nothing else was typed after it.

```
Build a new iOS app called Flashcards.

One screen: a text editor where I paste study notes,
and a Generate button.

Use the Foundation Models framework to turn that text
into flashcards, on-device.

- @Generable struct Flashcard { question, answer }
- Stream the response so cards appear one by one
- Tap a card to flip it

SwiftUI. No persistence, no settings, no extra screens.

Build it, run it, and fix your own errors until it compiles.
```

---

## Why it is written this way

**The goal, once.** One sentence names the artifact. Not the files, not the architecture, not the folder layout. Naming those would turn the agent back into a typist.

**The shape, not the code.** `@Generable` and streaming are the only implementation details specified — because they *are* the point of the talk. Everything else is the agent's problem: which types, how many files, where state lives.

**The negative space.** *No persistence, no settings, no extra screens.* Agents expand scope when scope is undefined. A boundary is worth more than a feature list; it is the difference between three files and thirteen. Those three prohibitions did more work than the three bullet points above them.

**The stopping condition.** *Fix your own errors until it compiles.* This is the line that turns a suggestion into a loop. Without it the agent hands you code. With it, the agent owns the build.

A good agent prompt states the goal, fixes the constraints, and defines *done*. Everything in between is delegation.

---

## What happened

Clean build on the first attempt. Four minutes, forty-one seconds. Zero build-fix cycles — which is not a promise, only evidence that a small greenfield app is a small greenfield app.

The agent produced one file with three types: the `@Generable` model, the view that streams into state, and a card that flips. It respected every prohibition. It added nothing that was not asked for.

If you want to see the build-fix loop earn its name, set the deployment target to something below iOS 26 before you start. `FoundationModels` will not import, and you get to watch the agent open the project settings and repair them — the one moment where it touches something that isn't Swift.

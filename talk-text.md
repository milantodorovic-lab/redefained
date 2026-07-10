Xcode development redefAIned — source text for the live demo
WeAreDevelopers World Congress 2026 · Milan Todorović

---

Two shifts are happening at the same time. AI now builds the app, and AI now lives inside the app. The first shift changes how code is written. The second changes what the code can do. This talk is about both, and both are demonstrated live.

For years, artificial intelligence was a feature you added to an application. You called a framework, you passed it an image or a sentence, and you got a label back. Vision recognized text and faces. Core ML ran a model somebody else had trained. Create ML let you train that model yourself. Those were the tools, and they were good tools, but the intelligence always sat behind an API you invoked.

That has changed twice over. Apple now ships a language model inside the operating system, and the same class of model now writes the code that calls it.

Xcode 26, released in the autumn of 2025, introduced a coding assistant. It could write and edit Swift, generate documentation, and produce tests. But the model was a text suggester. It could not build the project, it could not run the tests, and it could not check whether the interface it described actually rendered. When a build failed, the developer read the error and pasted it back into the chat. The developer was the loop.

Xcode 26.3, released on 26 February 2026, introduced agentic coding. An agent now works toward a goal with autonomy. It breaks a task down, decides based on the architecture of the project, and uses built-in tools. It searches Apple's documentation. It explores the file structure rather than the open tab. It updates project settings, including targets and capabilities. It builds, reads its own compiler errors, and repairs them. It captures Xcode Previews to verify visually that what it built renders. The loop closed inside the agent. The developer became the reviewer.

The important observation is that the model did not become smarter between those two releases. The same Claude sat in both. What changed was the toolset and the permission to use it. Roughly twenty of Xcode's own capabilities were exposed to the agent. And they were not reserved for Apple's partners: Xcode publishes those capabilities over the Model Context Protocol, an open standard, so any compatible agent or tool can drive the IDE. The setting is off by default. Apple built the door and left the key with the developer.

A good agent prompt has four parts. It states the goal once, naming the artifact rather than the files. It fixes the shape of the solution only where the shape is the point. It defines negative space, because agents expand scope when scope is undefined; forbidding persistence and settings is worth more than listing features. And it defines a stopping condition. The sentence that turns a suggestion into a loop is: build it, run it, and fix your own errors until it compiles. Without that sentence the agent hands you code. With it, the agent owns the build.

Now the second layer. The Foundation Models framework gives an application direct access to the on-device language model at the core of Apple Intelligence. The model has roughly three billion parameters. It ships with the operating system. There is no API key, no network call, and no cost per token. Inference happens on the device, so no user text leaves it.

Availability is not the same as inference. Asking the framework whether a model is available returns a flag instantly, because nothing is loaded and nothing is generated. The first request is the real test: the model is pulled into memory and produces tokens, which takes a couple of seconds cold and less than that once warm. The availability check has four outcomes: available, Apple Intelligence not enabled, model not ready because it is still downloading, and device not eligible. Simulators do not carry their own model. They borrow the one that macOS downloaded, which means Apple Intelligence must be enabled on the Mac.

Small models are fluent long before they are obedient. Asked to say hello in three words, this model returns one word, or two. It does not refuse and it does not throw an error. Asked a question in a language it does not support, it may not raise an unsupported-language error either. It answers, fluently and confidently, about something else entirely. Grammar intact, meaning invented.

This is the reason guided generation exists. A Swift type annotated with @Generable is compiled into a schema, and the framework constrains decoding to that schema. The model is not asked for three strings. At each step, tokens that would break the shape are simply not available to sample. Wrong output is not rejected after the fact. It is unreachable. @Guide narrows each field further, with a description for meaning and a constraint for shape: an exact count, a numeric range, a set of allowed cases, a regular expression. The prompt stops carrying formatting instructions and returns to carrying intent.

Guided generation also produces a partially generated mirror of the type, in which every property is optional. Streaming a response returns an asynchronous sequence of those snapshots. These are not text deltas. They are half-filled Swift values, which is exactly what a declarative user interface wants to render. That is why flashcards appear on screen one at a time rather than all at once.

There are limits, and they matter. The model is specialized for summarization, extraction, refinement, short dialogue, and structured generation. It is not a source of general world knowledge. The context window is small. Requests can throw: a guardrail violation, an unsupported language, an exceeded context. Older hardware needs a graceful path, and Xcode's scheme settings can simulate unavailability so that path is tested before a user finds it.

There is one more asymmetry worth naming. The agent that writes this application reads the entire codebase and sends it to a third party. Apple says so plainly in its own settings panel. The model inside the application sends nothing anywhere. Two layers of artificial intelligence, in the same editor, on the same afternoon, with opposite privacy properties. Knowing which is which is now part of the job.

Everything on the cards you are about to see was extracted from this text. None of it is knowledge the model holds. Ask it anything outside this page and it will invent an answer with total confidence.

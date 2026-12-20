<!-- Built from github-profile/README.template.md in the portfolio repo. The Centurion artwork is shared with projects/centurion.md. -->

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg"><img alt="Full-stack engineer and founder. I build the product. And everything behind it. I turn complex problems into software people use and pay for, from native iOS apps to AI-powered creator tools and the agent tools that help me build them. Under the caption &quot;Real products. Every layer.&quot;: a DeckDrop generation demo for the topic &quot;AI tools for your next idea&quot; with a row of example carousel slides, the Dosely iPhone app's dashboard with demo data, and a card reading &quot;Built with my own tools: Explore the agent infrastructure&quot;." src="assets/hero-light.svg" width="100%"></picture>

<p>
<a href="https://calendly.com/aboulnasrsherif/30min"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/btn-call-dark.svg"><img alt="Schedule a call" src="assets/btn-call-light.svg" height="44"></picture></a>&nbsp;
<a href="mailto:aboulnasrsherif@gmail.com"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/btn-email-dark.svg"><img alt="Email" src="assets/btn-email-light.svg" height="44"></picture></a>&nbsp;
<a href="https://linkedin.com/in/sherif-aboulnasr"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/btn-linkedin-dark.svg"><img alt="LinkedIn" src="assets/btn-linkedin-light.svg" height="44"></picture></a>
</p>

<br>

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/proof-dark.svg"><img alt="Built. Shipped. Operated. December 2026 snapshot: $160K app revenue, ~150K App Store downloads, 4 iOS apps shipped." src="assets/proof-light.svg" width="100%"></picture>

<p align="center">
  <a href="https://sherif-aboulnasr.github.io/centurion/"><strong>Tour Centurion</strong></a> &nbsp; · &nbsp;
  <a href="https://github.com/Sherif-Aboulnasr/crossflow"><strong>Try Crossflow</strong></a> &nbsp; · &nbsp;
  <a href="#agent-tools-and-guides"><strong>Agent tools and guides</strong></a>
</p>

<br>

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/head-work-dark.svg"><img alt="Selected work. The idea is only the beginning. Different products. Different kinds of challenge. A closer look at the product, the decisions, and the systems underneath." src="assets/head-work-light.svg" width="100%"></picture>

<br>

<a href="https://apps.apple.com/us/app/dosely-peptide-tracker/id6759814549"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/dosely-dark.svg"><img alt="Dosely, native iOS. Complex routines. A calmer daily ritual. Voice scheduling and camera-assisted vial entry. Built with SwiftUI, Supabase and RevenueCat. An iPhone shows the app with demo data, cycling through three screens named by a control below it: Today, the daily dashboard with doses due and an active protocol (A clear starting point for the day); Inventory, the My Fridge view of vials and amounts left (Inventory that stays connected to the routine); and Protocols, the stack view with a concentration chart and compounds (The detail behind an active protocol)." src="assets/dosely-light.svg" width="100%"></picture></a>

Schedules, vial inventory, calculations, and reminders in one native app. I built the SwiftUI experience and the systems behind it, with a cache-first architecture that keeps the daily workflow close at hand.

<p>
<a href="https://apps.apple.com/us/app/dosely-peptide-tracker/id6759814549"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/btn-appstore-dark.svg"><img alt="View on App Store" src="assets/btn-appstore-light.svg" height="44"></picture></a>&nbsp;
<a href="https://dosely.cc"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/btn-product-dark.svg"><img alt="Product site" src="assets/btn-product-light.svg" height="44"></picture></a>
</p>

<details>
<summary><b>Inside the build</b>&nbsp;&nbsp;Designing the architecture around the daily experience.</summary>
<br>

**My role.** Sole engineer at EFN Group. Native app, data layer, subscription integration, release, and production maintenance.

**The challenge.** Logging a dose affects a schedule, an inventory, and an ongoing protocol. These connected tasks should feel like one coherent routine, even when the network is unreliable.

**The decision.** After production experience with shared state, I moved toward singleton-free, cache-first repositories. Screens read local data first while the backend handles persistence and sync.

**The tradeoff.** Local responsiveness makes synchronization and state ownership more important. Explicit repositories give each screen a clear data boundary and make those responsibilities easier to follow.

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/dosely-arch-dark.svg"><img alt="Diagram: A native interface with a local-first data path. Four steps left to right: SwiftUI screens (Daily tasks and inventory), then Repositories (Explicit state ownership), then Local cache (Read without a network wait), then Backend sync (Persistence and account data)." src="assets/dosely-arch-light.svg" width="100%"></picture>

**In production.** A subscription app with camera-assisted vial entry, cycle planning, and a compound library. Dosely accounts for nearly all of the $160K earned across my four iOS apps. Its AI assistant lets people review schedule changes requested by voice before saving them.

</details>

<br>
<br>

<a href="https://sherif-aboulnasr.github.io/centurion/"><img src="assets/centurion/one-commander.svg" width="100%" alt="Centurion for Mac. One commander. Every operation. Command shows decisions across projects, flanked by Studio and a six-agent terminal grid. Open the interactive tour."></a>

[**Centurion**](projects/centurion.md) is the Mac app I built to run my projects. I can see what needs a decision in [Command](https://sherif-aboulnasr.github.io/centurion/?view=command), set a [release check](https://sherif-aboulnasr.github.io/centurion/?view=schedules) to run every Monday and review work from different agents together in [Studio](https://sherif-aboulnasr.github.io/centurion/?view=studio).

[**Take the interactive tour**](https://sherif-aboulnasr.github.io/centurion/) &nbsp;·&nbsp; [Try 33 picture themes](https://sherif-aboulnasr.github.io/centurion/#themes) &nbsp;·&nbsp; [See the build story](projects/centurion.md)

<details>
<summary><b>Inside the build</b>&nbsp;&nbsp;How I update Centurion while the agents building it keep working.</summary>
<br>

Each terminal runs in its own process. When I reopen Centurion after an update, it connects to those same processes. In one restart test, all 16 active terminals reconnected.

The [Canvas](https://sherif-aboulnasr.github.io/centurion/?view=canvas) brings those terminals together. The [UI Library](https://sherif-aboulnasr.github.io/centurion/?view=library) lets me try a component before I ask an agent to use it. In Studio, I can pin a comment to the exact version I reviewed and compare the revision with the original.

Built with Swift, SwiftUI, AppKit and SwiftTerm. [See native Mac screens](https://sherif-aboulnasr.github.io/centurion/#inside).

</details>

<br>
<br>

<a href="https://www.deckdrop.co/"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/deckdrop-dark.svg"><img alt="DeckDrop, Creator tools &amp; AI: a topic becomes a finished carousel. A generation demo shows the topic 'AI tools for your next idea' for TikTok, 5 slides, with the status 'Your carousel is ready' and 5 / 5. Five slides: 'AI tools. Real ideas.' (the hook), 'Write it with Cursor.' (build the idea), 'Give it a voice.' with ElevenLabs (tell the story), 'Follow your curiosity.' with Perplexity (find the context), and 'Now make something.' (make it yours). Caption: One topic. Five editable slides. Below: 5 supported platforms, layers and undo / redo, brand kits and team libraries; built with Next.js, OpenAI, Satori and Sharp." src="assets/deckdrop-light.svg" width="100%"></picture></a>

Turn a topic, article, or PDF into social slides you can make your own. I built DeckDrop with AI-assisted drafting, a visual editor, reusable brand kits, and exports sized for five platforms.

<p>
<a href="https://www.deckdrop.co/"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/btn-deckdrop-dark.svg"><img alt="Visit DeckDrop" src="assets/btn-deckdrop-light.svg" height="44"></picture></a>
</p>

<details>
<summary><b>Inside the build</b>&nbsp;&nbsp;Keeping AI output editable, exportable, and dependable.</summary>
<br>

**My role.** Product engineering across generation, the visual editor, server rendering, saved drafts, and subscription credits.

**The challenge.** A generated image locks in the design too early. Creators need to rewrite a hook, move a text layer, change a background, and adapt the same idea to another platform.

**The decision.** The pipeline returns structured slide content and editable state. The editor adds layers, undo/redo, and autosave. Each slide renders on the server with Satori, Resvg, and Sharp; the browser packages the results into a ZIP.

**The production details.** Generation involves model calls, image sourcing, and rendering. Server-side credit checks gate each paid operation, failed work triggers a refund, and compressed image payloads keep responses within serverless limits.

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/deckdrop-flow-dark.svg"><img alt="From source material to a post-ready deck, in four steps: Topic, URL, or PDF (source material and brand voice); Generate a draft (slide copy and background images); Edit the details (text, layers, layout, and style); Render &amp; export (platform-sized slides in a ZIP)." src="assets/deckdrop-flow-light.svg" width="100%"></picture>

**A complete creator workflow.** Drafting, editing, saved brand styles, shared libraries, and downloadable slides for TikTok, Instagram, Reddit, LinkedIn, and X.

</details>

<br>
<br>

<a href="https://github.com/Sherif-Aboulnasr/crossflow"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/crossflow-dark.svg"><img alt="The toolkit. The tools behind the work. Better products start with better tools. This is the infrastructure I built to make agent-assisted engineering more dependable. Crossflow runs three reviews in parallel. Claude Code checks permissions, Codex traces edge cases and Gemini reviews test coverage. When Gemini stops, Crossflow reuses the first two results, reruns Gemini and collects all three reviews." src="assets/crossflow-light.svg" width="100%"></picture></a>

[**Crossflow**](https://github.com/Sherif-Aboulnasr/crossflow) runs Claude Code, Codex and Gemini reviews side by side from the command line. A job can coordinate up to 30 agents. If one review fails, I can retry it without repeating the ones that finished. [Preview a two-agent review](https://github.com/Sherif-Aboulnasr/crossflow#try-a-review-without-starting-any-models).

<details>
<summary><b>Inside the build</b>&nbsp;&nbsp;The hard part is what happens after something fails.</summary>
<br>

**One diff, three reviews.** Claude Code checks permissions, Codex traces edge cases and Gemini looks for missing tests. If Gemini stops, I can resume its review and collect all three results in one report.

**How recovery works.** Crossflow records each step in an append-only journal. On resume, it checks whether a completed call still matches its inputs before reusing the result. A failed call runs again.

**Try it locally.** Run this from a Crossflow checkout with Node 22 or newer to preview the review without starting a model.

```sh
node run.mjs fleet examples/review.json --dry-run --target .
```

</details>

<br>

### Agent tools and guides

I built nine tools for working with agents. The [**Agent Engineering Playbook**](https://github.com/Sherif-Aboulnasr/agent-engineering-playbook) shows how I split up a change, review it and hand it off. The [duplicate bookmark example](https://github.com/Sherif-Aboulnasr/agent-engineering-playbook/blob/main/examples/bookmarks.md) explains why I’d hold a release even after the new test passes.

<details>
<summary><b>What’s still missing?</b>&nbsp;&nbsp;Follow the change from the brief to the handoff.</summary>
<br>

<a href="https://github.com/Sherif-Aboulnasr/agent-engineering-playbook/blob/main/examples/bookmarks.md"><img src="https://raw.githubusercontent.com/Sherif-Aboulnasr/agent-engineering-playbook/main/docs/overview.svg" width="100%" alt="Planning defines what may change. Independent review checks the diff. The handoff records the evidence and the next action."></a>

Saving the same URL twice should keep the first title. The fix passes that test. But importing bookmarks must still behave exactly as before, and the run stopped before checking it. The next reviewer gets the patch, the original import result and one specific check to finish.

</details>

| Repository | What it helps me do |
| --- | --- |
| [Goal Ledger](https://github.com/Sherif-Aboulnasr/goal-ledger) | Claim a task across Git worktrees so two agents don’t start the same job. |
| [Gate First](https://github.com/Sherif-Aboulnasr/gate-first) | Give an independent reviewer a check that fails before a fix and passes afterward. |
| [Crossflow](https://github.com/Sherif-Aboulnasr/crossflow) | Run reviewers in parallel and retry just the one that stopped. |
| [Agents Sync](https://github.com/Sherif-Aboulnasr/agents-sync) | Keep `AGENTS.md` and `CLAUDE.md` linked and flag conflicting instructions. |
| [Beam Picker](https://github.com/Sherif-Aboulnasr/beam-picker) | Point at an element on localhost and copy a precise change request. |
| [Codex Statusline](https://github.com/Sherif-Aboulnasr/codex-statusline) | See Git changes, usage limits and Crossflow progress in the current chat. |
| [Image Handoffs](https://github.com/Sherif-Aboulnasr/image-handoffs) | Turn a brief into an image request and export web sizes while keeping the original. |
| [Heavy Run](https://github.com/Sherif-Aboulnasr/heavy-run) | Find out why a build, test or render has to wait for CPU, memory or GPU capacity. |
| [Agent Cleanup](https://github.com/Sherif-Aboulnasr/agent-cleanup) | Find idle build folders and merged worktrees with a read-only audit. |

<p>
<a href="https://github.com/Sherif-Aboulnasr/beam-picker"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/tool-beam-dark.svg"><img alt="Beam: Point at an element. Give an agent context." src="assets/tool-beam-light.svg" width="50%"></picture></a><a href="https://github.com/Sherif-Aboulnasr/agent-memory-vault"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/tool-memory-dark.svg"><img alt="Agent memory: Useful context, across sessions. Links to its GitHub repository." src="assets/tool-memory-light.svg" width="50%"></picture></a><br>
<a href="https://github.com/Sherif-Aboulnasr/Agent-Screen-Capture-MCP"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/tool-capture-dark.svg"><img alt="Screen-capture MCP: A visual feedback loop for agents. Links to its GitHub repository." src="assets/tool-capture-light.svg" width="50%"></picture></a><a href="https://github.com/Sherif-Aboulnasr/voicetotext"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/tool-voice-dark.svg"><img alt="VoiceToText: Offline dictation, one hotkey away. Links to its GitHub repository." src="assets/tool-voice-light.svg" width="50%"></picture></a><br>
<a href="https://github.com/Sherif-Aboulnasr/image-handoffs"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/tool-handoffs-dark.svg"><img alt="Image handoffs: From a written brief to ready-to-use assets." src="assets/tool-handoffs-light.svg" width="50%"></picture></a><a href="https://github.com/Sherif-Aboulnasr?tab=repositories"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/tool-repos-dark.svg"><img alt="Public repositories: github.com/Sherif-Aboulnasr. Links to the repositories tab." src="assets/tool-repos-light.svg" width="50%"></picture></a>
</p>

<details>
<summary><b>What each tool does</b></summary>
<br>

**[Beam Picker](https://github.com/Sherif-Aboulnasr/beam-picker).** Select an element on a local page and copy a CSS locator and change request into a coding session.

**Agent memory.** Persistent memory built around linked knowledge graphs, automated regrouping, and two-layer recall, so project context can outlast an individual agent session. [Repository](https://github.com/Sherif-Aboulnasr/agent-memory-vault)

**Screen-capture MCP.** A draggable, click-through overlay defines a screen region that an MCP server captures on demand. Agents can inspect the interface before and after a change. [Repository](https://github.com/Sherif-Aboulnasr/Agent-Screen-Capture-MCP)

**VoiceToText.** Push-to-talk dictation for macOS using local Whisper.cpp transcription. Hold a hotkey, speak, release, and the text is pasted into the focused application. [Repository](https://github.com/Sherif-Aboulnasr/voicetotext)

**[Image Handoffs](https://github.com/Sherif-Aboulnasr/image-handoffs).** Turn a Markdown brief into a request for an image provider. Preserve the original PNG and export separate sizes for the web.

</details>

<br>
<br>

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/head-workshop-dark.svg"><img alt="More from the workshop. Different problems. The same attention to detail. More shipped apps, each with its own engineering challenge." src="assets/head-workshop-light.svg" width="100%"></picture>

<br>

<a href="https://apps.apple.com/us/app/pingr-tcg-restock-alerts/id6778630259"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/app-pingr-dark.svg"><img alt="Pingr, real-time alerts. TCG restock alerts with a Realtime-to-push handoff and server-enforced subscription access. Three App Store screenshots: the App Store preview with the restock feed, the restock feed with store links and phone alerts, and the news feed with trading card market updates." src="assets/app-pingr-light.svg" width="100%"></picture></a>

[App Store](https://apps.apple.com/us/app/pingr-tcg-restock-alerts/id6778630259) &nbsp;·&nbsp; [pingr.live](https://pingr.live)

<br>

<a href="https://apps.apple.com/us/app/umaps-urbex/id6789791291"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/app-umaps-dark.svg"><img alt="uMaps, maps &amp; community. Urban exploration built on PostGIS, with approximate public locations and server-gated precise coordinates. Three App Store screenshots: the App Store preview with the urban exploration map, the map with location categories and points of interest, and the profile showing reputation and progress toward unlocking exact locations." src="assets/app-umaps-light.svg" width="100%"></picture></a>

[App Store](https://apps.apple.com/us/app/umaps-urbex/id6789791291) &nbsp;·&nbsp; [umaps.xyz](https://umaps.xyz)

<br>

<a href="https://apps.apple.com/us/app/stepsy-walk-to-unlock/id6760950247"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/app-stepsy-dark.svg"><img alt="Stepsy, health &amp; screen time. Screen time earned by walking. HealthKit, Family Controls, and four app extensions connect the experience. Three App Store screenshots: the App Store preview showing steps earned toward screen time, the dashboard with earned screen time, streaks and app blocking, and weekly statistics with steps, goal progress and streak." src="assets/app-stepsy-light.svg" width="100%"></picture></a>

[App Store](https://apps.apple.com/us/app/stepsy-walk-to-unlock/id6760950247) &nbsp;·&nbsp; [stepsy.fit](https://stepsy.fit)

<br>

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/app-dashfit-dark.svg"><img alt="On the workbench: Dashfit, in development. An on-device motion game: your steps, jumps, and squats control a three-lane runner. Built with SwiftUI, SpriteKit, and Vision body-pose tracking." src="assets/app-dashfit-light.svg" width="100%"></picture>

<br>
<br>

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/head-about-dark.svg"><img alt="A little about me. Curious about the details. Responsible for the whole. I’m an engineer who likes staying close to the problem, and to the people using what I build." src="assets/head-about-light.svg" width="100%"></picture>

I co-founded EFN Group. My work spans the interface, the data model, the payment flow, and the production issue that only shows up after launch.

That range shapes how I work: understand the domain, make the important decisions explicit, and keep improving the product after it ships. I bring that same ownership to the teams and people I work with.

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/about-facts-dark.svg"><img alt="Background facts. Building: EFN Group, consumer apps, creator tools, and agent infrastructure. Foundation: Computer Engineering, Florida State University, BS 2025. Research: Data Analytics &amp; AI, graduate study and NLP research at FGCU. Working in: TypeScript, Swift, Python, PostgreSQL, React, SwiftUI, and Node.js." src="assets/about-facts-light.svg" width="100%"></picture>

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/analytical-dark.svg"><img alt="The analytical side: research, data systems, and a foundation in embedded engineering. Cross-product analytics, Microsoft Fabric / Power BI. NLP &amp; research design, Python / FGCU. Embedded motor control, C / MSP432." src="assets/analytical-light.svg" width="100%"></picture>

<details>
<summary><b>More on the analytical side</b></summary>
<br>

**Cross-product analytics.** A three-layer warehouse consolidating product data from PostgreSQL backends, with automated quality checks and a dashboard of users, revenue, and engagement.

**NLP & research design.** A pipeline classifying 600+ research abstracts across eight emotion categories. Separate gamification-in-finance research included a 53-item survey distributed to 200+ respondents.

**Embedded motor control.** Led a four-person FSU capstone team building PID motor control and a data-acquisition pipeline for RPM, torque, and current.

</details>

<br>
<br>

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/contact-dark.svg"><img alt="Have a good problem? Let’s build something that matters. Open to engineering roles and thoughtful collaborations." src="assets/contact-light.svg" width="100%"></picture>

<p>
<a href="https://calendly.com/aboulnasrsherif/30min"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/btn-call-dark.svg"><img alt="Schedule a call" src="assets/btn-call-light.svg" height="44"></picture></a>&nbsp;
<a href="mailto:aboulnasrsherif@gmail.com"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/btn-email-dark.svg"><img alt="Email" src="assets/btn-email-light.svg" height="44"></picture></a>&nbsp;
<a href="https://linkedin.com/in/sherif-aboulnasr"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/btn-linkedin-dark.svg"><img alt="LinkedIn" src="assets/btn-linkedin-light.svg" height="44"></picture></a>
</p>

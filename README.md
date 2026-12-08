### Hi, I'm Kristof 👋

I'm a software and AI engineer in Bruges, Belgium 🇧🇪. I build AI workflows for the business systems companies already run, mostly **Salesforce** and **Dynamics 365**, along with the evals and checks that show they work.

I've been in IT since 2007: software testing at DYMO, a decade of web development, document automation at Xpertdoc, and 5.5 years delivering Salesforce and Dynamics 365 through Inetum-Realdolmen. Today I freelance through [Fetchmint](https://fetchmint.com) and build small, local-first tools in the open.

With agents writing most of the code, verification is the real job again: define what "correct" means, then prove it holds up. Below is what I'm building and the multi-machine agent setup behind it.

#### 🛠️ Building

- **[Parliq](https://github.com/kristofsbe/Parliq)**: local voice dictation for macOS, written in Rust. Hold a key, speak, and your exact words paste into the focused app. On-device models only: no cloud, no LLM rewriting. Measures speed from key-up to text.
- **[MCRH](https://github.com/kristofsbe/MCRH)**: Dynamics 365 and Power Platform solution for manufacturing complaints. Dataverse plug-ins in C#, a closure Custom API, PCF controls and a React code app, with an outbox integration to a simulated Finance & Operations. Runs locally in Docker with synthetic data.
- **[atelier](https://github.com/kristofsbe/atelier)**: local infinite canvas where AI agents design in plain HTML and CSS while you watch, select, and comment. Connects to agents over MCP.
- **[awake](https://github.com/kristofsbe/awake)**: fail-safe keep-awake utility for Apple Silicon Macs, written in Rust. Includes a CLI, a menu bar panel, and a guarded lid-closed mode. Always releases on its own.

#### ⚙️ How I work

I rarely write code alone. Coding agents run in parallel on two always-on machines. I write the brief, review the work, and decide what ships.

- **Machines:** my MacBook Pro is the orchestrator. I launch, follow, and review agents from it, and handle lighter work locally. Heavy work runs on a custom-built [Omarchy](https://omarchy.org) desktop and a Mac mini, both always on. One [Tailscale](https://tailscale.com) network links them, so any machine can reach the others from anywhere.
- **Orchestration:** [t3code](https://github.com/pingdotgg/t3code) drives Claude Code, Codex, and Gemini across the machines. Each task gets its own thread, with subagents and delegates handling side work. Parallel attempts run in separate git worktrees so agents never collide on the same checkout.
- **Model roles:**

  | Role | Models |
  |---|---|
  | Planning, oracle | Fable 5.2 |
  | Implementation | Opus 5.5, Gemini Neon |
  | Review, testing | Sol 6.2, Astra 6.2 (OpenAI) |

- **Proof, not promises:** unit tests aren't enough. Every change has to work end to end in the real app, backed by a screen recording. AI workflows also ship with evals on realistic examples and guardrails that catch bad output before it reaches a user.

#### 🧰 Day to day

TypeScript · Effect · TanStack · Rust · Apex · LWC · C# · Power Platform · Dataverse · t3code · Claude Code · Codex

Salesforce Certified [JavaScript Developer I and Administrator](https://www.salesforce.com/trailblazer/kristofsbe)

#### 📫 Get in touch

Open to freelance work in AI engineering, Salesforce, and Dynamics 365. Remote, or hybrid in Flanders, Antwerp, and Brussels.

[Fetchmint](https://fetchmint.com) · [LinkedIn](https://www.linkedin.com/in/kristofsbe) · [Trailhead](https://www.salesforce.com/trailblazer/kristofsbe) · kristof@fetchmint.com

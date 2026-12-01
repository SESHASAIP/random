# Web Reverse Engineering Pipeline Discussion

End-to-end discussion of the 7-tool curriculum from the original X post, the scenarios explored, and two practical modes for understanding client-side behavior, validations, Ajax flows, and related paths.

This document is a discussion record for later custom implementation of the core logic. It is not an implementation plan.

---

## Original Post Idea

The original X post presented a progressive 7-repo curriculum for reverse engineering modern web applications:

1. Capture live traffic
2. Turn the capture into an API contract
3. Unpack and deobfuscate the JavaScript bundle
4. Recover strings and simplify obfuscation
5. Decompile modern frontend (restore classes, async/await, JSX, modules)
6. LLM-assisted renaming of minified identifiers
7. Agent-driven investigation across many target types

The core idea is a layered approach that moves from runtime observation → static cleanup → readable source → agent-assisted understanding. The specialized tools handle specific stages well. The agent layer provides a unified interface and evidence-backed findings.

---

## Repository Links

| Tool | Purpose | Repository |
|------|---------|------------|
| mitmproxy | Intercept and record HTTP(S) traffic | https://github.com/mitmproxy/mitmproxy |
| mitmproxy2swagger | Convert mitmproxy (or HAR) captures to OpenAPI | https://github.com/alufers/mitmproxy2swagger |
| webcrack | Unpack webpack/browserify, deobfuscate obfuscator.io-style code, unminify | https://github.com/j4k0xb/webcrack |
| restringer | Reconstruct strings and simplify complex obfuscation logic (AST-based) | https://github.com/HumanSecurity/restringer |
| wakaru | Modern frontend decompiler: unpack bundles and restore readable modern syntax | https://github.com/pionxzh/wakaru |
| humanify | LLM-based renaming of minified identifiers (AST-safe) | https://github.com/jehna/humanify |
| REA | MCP server + CLI that lets external agents inspect binaries, JS/Electron apps, websites, Android, etc., with evidence | https://github.com/morluto/rea |

Additional notes:
- REA is installed via `npx rea-agents setup` (or the `rea-agents` npm package). Official site: https://rea.tools
- webcrack playground: https://webcrack.netlify.app
- wakaru site: https://wakarujs.com

---

## Core Ideas Discussed

### Static vs Dynamic
- **Static path** (webcrack → restringer → wakaru → humanify): recovers readable client-side source from a bundle. This is where custom UI validations, form handlers, feature-flag checks, and conditional Ajax call sites live.
- **Dynamic path** (mitmproxy / mitmproxy2swagger / REA browser observation): records what actually happened during a session (requests, responses, sequence).
- The two are complementary. Static analysis reveals conditions that were not triggered. Dynamic capture shows real payloads and responses for the paths that were activated.

### Order of Tools
Logical order for the JavaScript cleanup chain:
1. webcrack (unpack + initial deobfuscation)
2. restringer (string recovery and further simplification)
3. wakaru (modern syntax and module recovery)
4. humanify (optional LLM renaming for readability)

Restringer is most useful after the bundle has been unpacked and the initial obfuscation patterns have been addressed.

### What the Tools Do Not Do Automatically
- None of the tools walk every tab, route, or conditional path by themselves.
- Unactivated feature flags, role checks, or lazy-loaded modules remain invisible in a single capture unless you force those conditions or read the client logic that controls them.
- REA does not contain its own autonomous agent. An external agent (Claude Code, Cursor, Codex, etc.) calls REA tools. REA returns findings with evidence and limitations.

### API Contract
- A “contract” here means a local OpenAPI document (or GraphQL SDL) that lists declared operations.
- REA’s `inspect_api_contract` tool can inventory a local OpenAPI file. It does not call endpoints or prove runtime behavior.
- A contract is a checklist you give the agent. It focuses the investigation; it does not cause REA to explore every subtab automatically.

---

## Scenarios Discussed

### Scenario A: Browser Validations and Dynamic Loading
- Client-side validations (required fields, regex, custom rules) live in the cleaned JavaScript.
- Ajax behavior is visible both in the cleaned JS (the `fetch`/`axios` call sites and the conditions that trigger them) and in the mitmproxy capture (actual requests and responses).
- Dynamic loading of tabs or modules is controlled by client logic (route guards, feature flags, role checks). Reading that logic after the JS cleanup chain reveals the conditions even if those paths were never clicked.

### Scenario B: Testing Related Tabs Without Walking Them
- Capture the primary user walkthrough with mitmproxy.
- Read the cleaned JS to identify the conditions that load other tabs or call other endpoints.
- Force or mock those conditions in a test environment (change role/feature flags, replay or modify responses, or instrument the frontend).
- This avoids full reverse engineering of the entire application while still covering related branches for a specific scenario.

### Scenario C: Agent-Driven Inspection
- Point an external agent at a browser or app via REA and ask it to reverse engineer.
- The agent observes page structure, loaded scripts, and network activity that occurs during its session.
- Coverage is limited to what the agent is directed to inspect or what gets activated. It does not automatically crawl every path.

### Scenario D: Using a Specific Contract
- Supply an OpenAPI (or written feature contract) to the agent.
- The agent can focus on verifying or mapping the declared operations.
- Depth beyond the contract is controlled by the prompt you give the agent, not by REA expanding scope on its own.

---

## Two Modes

### Mode 1: SME Walkthrough (Scenario-Based with Complementary Tools)

**Who controls coverage**: The person performing the walkthrough.

**Flow**:
1. Perform the exact user scenario while recording traffic with mitmproxy.
2. Optionally convert the capture to OpenAPI with mitmproxy2swagger.
3. Download or extract the relevant JavaScript bundle.
4. Run the cleanup chain: webcrack → restringer → wakaru → (optional) humanify.
5. Read the cleaned modules that handle forms, validations, route guards, and Ajax call sites for the scenario.
6. Identify conditions that control related tabs or endpoints that were not activated.
7. In a test environment, force or mock those conditions to exercise the related paths.

**Strengths**:
- Full control over the primary flow and the ability to reason about unwalked branches from the code.
- Real request/response pairs from the walkthrough.
- Readable client-side logic for validations and conditional loading.

**Limitations**:
- Manual. You must still trigger or mock the related paths to observe their runtime behavior.
- Does not automatically discover every possible path.

**Useful for later custom implementation**:
- Traffic capture and OpenAPI generation logic (mitmproxy + mitmproxy2swagger patterns).
- Bundle unpacking and obfuscation recovery (AST transformations similar to webcrack/restringer).
- Modern syntax and module recovery (wakaru-style rewrites).
- Identifier renaming (humanify-style AST-safe LLM suggestions).

### Mode 2: REA Exploring with a Contract

**Who controls coverage**: The external agent, guided by the contract and the prompt.

**Flow**:
1. Prepare a local OpenAPI document (or a written feature contract) that lists the operations of interest.
2. Connect an agent to REA (MCP).
3. Instruct the agent to inspect the website or app, focusing on the operations in the contract.
4. The agent can call REA tools to:
   - Inventory the contract (`inspect_api_contract`).
   - Observe a browser session (page structure, scripts, network observations, screenshots).
   - Analyze JavaScript/Electron artifacts if available.
5. The agent returns findings with evidence and limitations.
6. Follow-up prompts can ask the agent to look at related client conditions or additional paths, but the agent decides the depth.

**Strengths**:
- Faster, higher-level inspection.
- Evidence-backed findings.
- Works across more target types than the pure JS tools (native binaries, Android, Electron, etc.).
- A contract keeps the agent focused.

**Limitations**:
- Does not automatically explore every subtab or conditional path.
- Coverage depends on what the agent is told to observe and what gets activated in the session.
- For heavily obfuscated modern frontend code, the specialized JS tools often produce cleaner results than REA’s built-in JS analysis alone.

**Useful for later custom implementation**:
- MCP tool surface that returns structured findings with evidence and limitations.
- Browser observation and script export patterns.
- Contract inventory without contacting live endpoints.
- Agent orchestration of static and dynamic observations.

---

## Key Distinctions Between the Modes

| Aspect | Mode 1 (SME Walkthrough) | Mode 2 (REA + Contract) |
|--------|--------------------------|-------------------------|
| Coverage driver | Human walkthrough + code reading | Agent + contract checklist |
| Traffic | Full mitmproxy capture of the scenario | Observations during the agent’s session |
| Validations & Ajax conditions | Read directly from cleaned JS | Agent inspects what it is pointed at |
| Unwalked tabs | Infer from JS logic, then force/mock | Only if the agent is instructed to explore them |
| Completeness | Controllable and focused | Convenient but incomplete by default |
| Best for | Precise scenario + related branches | Quick evidence-backed inspection across target types |

The modes are complementary. Mode 1 gives deliberate control and readable client logic for a specific scenario. Mode 2 provides an agent-facing investigation layer that can be guided by a contract.

---

## Core Logic Notes for Later Custom Implementation

These are the ideas, not code:

- **Bundle unpacking**: Detect webpack/browserify/esbuild-style module systems and extract individual modules. Preserve module identity and entry points.
- **Obfuscation recovery**: AST transforms that recover string literals, simplify control flow, and remove known obfuscator patterns while respecting scope.
- **Modern frontend recovery**: Rewrite transpiled output back toward classes, async/await, JSX, and clean module boundaries.
- **Safe renaming**: LLM suggests names; an AST walker applies them only to binding identifiers, handling scope collisions.
- **Traffic to contract**: Group captured requests by path/method, infer schemas from observed payloads, emit OpenAPI.
- **Evidence model**: Every finding carries its source (file, line, byte range, network transaction) and explicit limitations or unknowns.
- **Agent interface**: Expose the above as tools an external agent can call. The agent decides the investigation strategy; the tools return observations.

---

## Summary

The original curriculum is a layered path from traffic capture and API contract generation, through specialized JavaScript cleanup, to agent-driven investigation.

- Mode 1 (SME walkthrough with the complementary tools) gives you control over a specific scenario and the ability to infer and test related paths from the cleaned client code.
- Mode 2 (REA exploring with a contract) gives an agent a focused checklist and an evidence-backed observation surface, but does not automatically explore every subtab or condition.

Neither mode captures “everything” by default. Coverage of unwalked paths requires either explicit activation or reading the client-side logic that controls those paths.

This document records the discussion for later use when implementing the core logic of these stages without cloning the repositories.

# Your Agent Writes Code. Where Should That Code Run?

*Sakthivel · December 2026 · Agentic systems, architecture notes*

> Originally posted on X: [read the post and the discussion](https://x.com/AIwithSakthivel/status/2131646552628478173)

![Sandbox execution for AI agents: separation of concerns and two integration paths](sandbox-architecture.png)

I'm currently designing sandbox execution for an agentic platform, and it's one of the most underrated architecture decisions in agent systems.

Agents no longer just answer questions. They write Python, run commands, transform files and produce charts and reports. Take a simple ask: *"Analyze this sales CSV and show me the trend."* The agent generates code, runs it, inspects the output, fixes errors and returns a chart.

The question is where that generated code executes.

---

## The problem: running agent code inside the application

Run it inside the application process and you inherit four problems:

| Concern | Without a sandbox | With an isolated sandbox |
|---|---|---|
| **Security** | Generated code can reach the app's credentials and environment | Controlled access to resources |
| **Dependencies** | Every agent's libraries clash with the app's | Independent runtime dependencies |
| **Resources** | One runaway script competes for the same compute | Independently configurable CPU, memory and time |
| **Failures** | A crash in agent code becomes a crash in your service | Failures stay contained |

## Separation of concerns

A sandbox gives every layer one job:

| Layer | Responsibility |
|---|---|
| **LLM** | Reasoning and code generation |
| **Agent framework** | Planning, tool selection, orchestration |
| **Sandbox** | Code execution and filesystem operations |
| **Application** | Business logic, authorization, user interaction |

The model decides **what** to run. The sandbox decides **where and how safely**. The application keeps ownership of **who is allowed to do what**.

---

## The real design question: how does the sandbox plug into the agent?

I see two integration paths. They look similar from the outside, but they put the sandbox in very different places in the architecture.

### Path 1: Sandbox as a common tool

The sandbox is wrapped as a regular tool, something like `execute_code` or `run_command`, and registered with the agent the same way you'd register a search or database tool. The agent calls it, the code runs remotely and stdout, errors and generated files come back as the tool result.

**What makes it attractive**
- **Framework-agnostic:** one tool definition can serve both OpenAI Agents SDK and LangGraph agents, behind a thin adapter for each framework's tool interface.
- **Orchestration stays unchanged:** the agent loop, planning and tool routing don't need to know a sandbox exists.
- **Easy to govern centrally:** one place to enforce timeouts, resource limits, allowed packages and audit logging.
- **Incremental adoption:** existing agents gain code execution by adding one tool.

**Where it gets hard**
- **State:** a tool call is naturally stateless, but real analysis isn't. If step 3 needs the dataframe from step 1, you have to decide whether the session persists across calls, who owns its lifecycle and when it's cleaned up.
- **Files and artifacts:** uploading inputs and returning charts or reports through a tool-call interface needs a clear contract for file transfer and size limits.
- **Context cost:** large outputs flowing back into the model's context get expensive fast, so results need summarizing or truncating.

**Best fit:** short, bounded tasks such as running a calculation, validating a snippet or generating a single chart, across many agents and frameworks.

### Path 2: Sandbox-native agents

Here the sandbox isn't a tool the agent occasionally calls. It's the environment the agent lives in. The agent gets a persistent workspace with a filesystem, a shell and installed packages, and works there over many steps. This is the pattern behind OpenAI's sandbox agents and LangChain's Deep Agents: plan, write files, run, inspect, revise, all inside the same workspace.

**What makes it attractive**
- **Long-horizon work:** multi-step analysis, building a small project, iterating on a report. Intermediate files simply stay on disk between steps.
- **More natural agent behaviour:** the agent can write a script, test it, read the error and fix it, the way a developer would.
- **Richer outputs:** whole folders of artifacts instead of one tool response.

**Where it gets hard**
- **The sandbox becomes part of the agent's lifecycle:** creating, pausing, resuming and tearing down workspaces is now an orchestration concern, not a tool concern.
- **Platform changes:** supporting these agents may require extending the orchestration layer, not just adding a tool.
- **Cost and capacity:** persistent workspaces hold resources for longer, so idle timeouts and quotas matter.
- **A wider security surface:** a long-lived environment needs tighter controls on network egress, secrets and data retention.

**Best fit:** open-ended, multi-step tasks where the agent needs a workspace, not just an executor.

#### Why lifecycle becomes an orchestration concern

In Path 1 the sandbox lives and dies inside one tool call, so the orchestrator only sees an input and an output. In Path 2 the workspace must survive across many steps, and often across pauses:

- The agent asks the user a clarifying question and waits an hour. Do you keep the workspace running, or snapshot it and restore it later?
- The service restarts mid-run. The conversation state may be checkpointed, but the workspace files are not, unless someone designs for it.
- The user returns tomorrow: *"Now add a chart to that report."* The agent must reattach to the same workspace.
- The task ends or is abandoned. Someone has to tear the workspace down.

Only the component that manages the run knows when the workspace should exist. That means new platform responsibilities: run-to-workspace mapping, lifecycle hooks (create, suspend, resume, destroy), persistence beyond conversation checkpoints, per-session access scoping, quotas and cost tracking, and file transfer in and out.

---

## How I'm thinking about the choice

| | Path 1: Common tool | Path 2: Sandbox-native agents |
|---|---|---|
| **Optimizes for** | Reuse | Capability |
| **Best for** | Short, bounded tasks | Long, multi-step tasks |
| **Hard part** | State and files across calls | Workspace lifecycle and cost |
| **Platform impact** | Add a tool | Extend orchestration |

A mature platform likely needs both, with a shared execution backend underneath. The design goal is a clean boundary, so that a simple agent doesn't pay the complexity cost of a workspace and a deep agent isn't squeezed into a single tool call.

---

## One caveat people skip

"Sandboxed" is not a security guarantee by itself. Real isolation depends on the implementation and configuration: network egress, filesystem scope, resource limits, session lifetime and credential handling. Evaluate those, not the label.

## From the discussion: what the code can reach

The [conversation on X](https://x.com/AIwithSakthivel/status/2131646552628478173) sharpened the security side into a practical baseline. The key insight: **what the code can reach matters more than which isolation technology you pick.**

- **Default-deny egress:** exfiltration goes out, not in, so blocking outbound traffic matters more than blocking inbound. Allow only what a task genuinely needs, such as a package mirror.
- **Keep secrets out of the sandbox:** the sandbox never holds a long-lived key. An egress proxy mints short-lived, destination-scoped tokens at request time.
- **Short TTLs are what make it work:** a token that outlives the call is just a long-lived key with extra steps.
- **Scope by path:**
  - Tool calls: per-task allowlist and tokens, gone when the call ends.
  - Sandbox-native agents: per-session allowlist, with tokens still minted per call. The session sets *what* is reachable; the token decides *for how long*.
- **Make leaks traceable:** log the token ID with the task/session ID and destination at mint time, joined with the agent trace, so a leaked token resolves to the exact step and the code behind it.
- **Treat LLM-generated code as untrusted from day one:** with prompt injection through input data, "trusted code" is hard to guarantee.
- **Design blast radius explicitly:** one task's workdir and scoped data. Nothing else.

---

*Still in the exploration phase. Next: how the two paths compare in practice, including integration points, what changes in the orchestration layer, and where each one breaks.*

*Follow along on X: [@AIwithSakthivel](https://x.com/AIwithSakthivel)*

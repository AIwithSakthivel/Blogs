# How an AI Agent Remembers the Last Turn: Short-Term Memory with Sessions and Redis

*Sakthivel · December 2026 · Agentic systems, architecture notes*

> Originally posted on X: [read the post and the discussion](https://x.com/AIwithSakthivel/status/2132760840810234348)

![How an agent remembers the last turn: session + thread ID + Redis](short-term-memory-architecture.jpg)

How does an AI agent remember what you said one message ago? That's short-term memory.

Agent memory comes in two kinds:

| Memory type | Scope | What it remembers |
|---|---|---|
| **Short-term memory (STM)** | Within one conversation | What the user just said, what a tool returned two turns ago |
| **Long-term memory (LTM)** | Across conversations | User preferences, facts and past decisions that carry over to a brand-new chat |

This post is about **short-term memory**: how an agent carries context from one turn to the next.

Here's the simplest test I use while working with short-term memory:

- **Turn 1:** *"Remember mango."*
- **Turn 2:** *"What fruit did I mention?"*

If the agent answers *"Mango,"* short-term memory works. If it says *"I don't know,"* every call is starting from zero.

LLMs are stateless. The model doesn't remember turn 1 when it gets turn 2. Short-term memory is something the agent platform builds around the model—so here's how that works with the OpenAI Agents SDK and Redis.

---

## Follow one conversation

1. **The app sends `"Remember mango"` with `thread_id = "A"`.** This is one call: one run of the agent pipeline. The thread identifies which conversation it belongs to.
2. **The platform creates a session for thread `A`, backed by Redis, and passes it to the agent runner.** The session is the SDK object the runner uses to read and write conversation history.
3. **The model replies `"Okay, I'll remember."`** The runner saves both messages—the user's request and the assistant's reply—through the session. Together they form one turn.
4. **The app sends `"What fruit did I mention?"` with the same `thread_id = "A"`.** This is a new call and a new turn. The platform can even create a fresh session object, because the history lives in Redis, not in memory.
5. **The runner loads `A`'s history and sends it to the model along with the new question.** That history becomes part of the model's context, and the model answers `"Mango."` This is short-term memory doing its job.
6. **The same question on `thread_id = "B"` gets nothing.** Thread `B` has its own, empty history. Short-term memory is scoped to one thread by design.

> This is exactly where long-term memory comes in. If *"user likes mango"* should be known in thread `B`, or in any future conversation, it has to be extracted and saved as a long-term fact. Short-term memory alone won't carry it across threads.

---

## Three layers, three jobs

| Layer | Role | What it does |
|---|---|---|
| **Short-term memory** | The capability | Enables the agent to continue a conversation across calls |
| **Session** | The interface | How the runner reads and saves conversation history |
| **Redis** | The backing store | Where history lives between calls, with a TTL so old conversations expire on their own |

Keeping these separate is what lets you swap the store (Redis, a database, managed memory) without touching agent logic.

---

## Two distinctions that trip teams up

### 1. The "cache" confusion

When people hear "Redis," they think response cache: save an answer and reuse it when the same request repeats. That's not what's happening here.

In turn 2, the model still gets a request and generates a fresh answer. **What's reused is the conversation, not the response.**

### 2. A pipeline call isn't the same as a model call

The app makes one pipeline call per turn, but inside it the runner may call the model several times: once to pick a weather tool, again to write an answer from the tool's result.

History is saved per turn, but **tool calls and their results can end up in short-term memory too**, which matters for what the next turn sees.

---

## Design questions worth deciding early

- **Who owns the thread ID?** Usually the calling app. Make it tenant-scoped, like `tenant:user:thread`, so histories can never collide or leak across users.
- **What TTL?** Too short and users lose context mid-task. Too long and you're storing stale, possibly sensitive conversations. Decide per use case, not globally.
- **How do you control context growth?** History grows every turn. Long threads need trimming or summarization before they blow up cost and latency.
- **What should never be stored?** Secrets, credentials and anything your retention policy forbids. Short-term memory is still data at rest.
- **STM vs. checkpoints:** A session stores conversation history. A workflow checkpoint (like LangGraph's checkpointer) stores the graph's execution state so a paused run can resume. Related, but not the same.

---

## The takeaway

Short-term memory is the session, a key and a store—plus a few decisions about ownership, expiry and growth that determine whether it's reliable in production.

*Follow along on X: [@AIwithSakthivel](https://x.com/AIwithSakthivel)*

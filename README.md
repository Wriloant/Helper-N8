# Social Post AI Agent (n8n)

**Assessment 1 — AI Agent Workflow.** An n8n workflow that takes a campaign brief,
uses an LLM to write a social caption, **enforces a 90–150 word limit with a
self-correcting regenerate loop**, composites a **branded image** (logo top-right,
headline lower-middle), pauses for **human approval**, and on approval **mock-publishes
to Facebook + Instagram**.

```
n8n-social-agent/
├── workflow/
│   └── social-post-agent.workflow.json   ← import this into n8n
├── assets/
│   ├── logo.png            brand logo (also embedded inside the workflow)
│   └── sample_post.png     example of the composited output
├── SETUP.md                5-minute run guide (Windows-friendly, free LLM)
├── WALKTHROUGH.md          node-by-node explanation + demo script + Q&A
└── ALT_EDIT_IMAGE.md       optional: native Edit Image (PNG) variant
```

![sample output](assets/sample_post.png)

---

## What it does (pipeline)

```
Brief → Build Prompt → LLM → Word-count check ─(90–150?)─┐
          ▲                                              │ no (retry w/ feedback, max 3)
          └──────────────────────────────────────────────┘
                                                         │ yes
                              Compose branded image (logo + headline)
                                                         │
                              Human approval form  →  Approved? ─ no → stop
                                                         │ yes
                              Mock publish: Facebook → Instagram → summary
```

13 functional nodes + 5 sticky notes. Verified: JSON imports as valid n8n, all
connections resolve, the retry loop is wired, and every Code node passes a JS syntax
check. The image compositor was rendered and visually confirmed (see `assets/sample_post.png`).

---

## Requirements → where they're met

| Requirement | Node(s) |
|---|---|
| LLM generates the post | **Generate Caption (LLM)** (HTTP → any OpenAI-compatible API; free Groq by default) |
| **90–150 words, enforced by regeneration** (not truncation) | **Check Word Count** → **Needs Retry?** loops back to **Build Prompt** with feedback, max 3 tries |
| Brand image: logo + title overlay | **Compose Post Image (SVG)** — logo top-right, headline lower-middle |
| Human-in-the-loop approval | **Human Approval** (Wait node → approval form) → **Approved?** |
| Mock publish to FB + IG | **Publish to Facebook (mock)** → **Publish to Instagram (mock)** → **Publish Summary** |

---

## Quick start

Full steps (with screenshots-worth of detail) are in **[SETUP.md](SETUP.md)**. The short version:

```bash
npx n8n            # starts n8n at http://localhost:5678  (needs Node.js 18+)
```
Then: **Import** `workflow/social-post-agent.workflow.json` → create a free **Groq**
Header-Auth credential on the LLM node → **Execute workflow** → approve the form.

No paid API keys required (Groq free tier). No real social accounts touched (publish is mocked).

---

## The 3 "Must Explain" answers

1. **90–150 word enforcement.** The model is asked for JSON `{caption, headline}`.
   `Check Word Count` counts the caption's words; if it's out of range, `Needs Retry?`
   routes back to `Build Prompt`, which injects a specific revision note ("was 42 words,
   expand to 90–150"). This **regenerates** rather than cutting text, so the post stays
   coherent. A counter caps it at 3 attempts to avoid infinite loops. Details + the exact
   code in **[WALKTHROUGH.md](WALKTHROUGH.md)**.
2. **Image compositing.** Done in a Code node that builds an SVG (branded gradient,
   logo top-right, wrapped headline lower-middle) — chosen over n8n's native Edit Image
   node because it needs **no system dependencies** (Edit Image needs ImageMagick + fonts,
   reliable only under Docker, and has a known text-rendering bug). The native variant is
   documented in **[ALT_EDIT_IMAGE.md](ALT_EDIT_IMAGE.md)** for completeness.
3. **Human-in-the-loop.** The `Wait` node (resume **On Form Submitted**) pauses the
   execution and serves an Approve/Reject form; nothing publishes until a human submits.
   `Approved?` then branches to the mock publishers or to a stop node.

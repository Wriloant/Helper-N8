# WALKTHROUGH — understand it well enough to demo and defend it

Read this once and you'll be able to run the workflow, narrate a demo video, and answer
questions about how it works. n8n basics first, then every node, then a demo script, then
likely interview questions with answers.

---

## n8n in 60 seconds
- A **workflow** is a chain of **nodes**. Each node does one thing and passes its output
  to the next.
- Data flows as a list of **items**. Each item has a `json` part (key/value data) and
  optionally a `binary` part (files/images).
- In an expression, `{{ $json.x }}` means "field `x` from the item coming into this node".
  `{{ $('Node Name').item.json.x }}` means "field `x` from another named node".
- A **Code** node lets you write JavaScript; an **IF** node splits the flow in two
  (true output / false output); a **Wait** node can pause the whole run until a human acts.

---

## The data contract (the key idea)
The LLM is told to answer with strict JSON:
```json
{ "caption": "the 90–150 word post text", "headline": "max 8 words for the image" }
```
Everything downstream relies on that: the word check reads `caption`, the image reads
`headline`. Forcing structured output is what turns a chatbot into a dependable pipeline.

---

## Node by node

**1. When clicking 'Execute workflow'** (Manual Trigger)
Starts the run when you click the button. (Swap for a Form Trigger or Schedule later.)

**2. Campaign Brief** (Set)
Your inputs in one place: `topic`, `brandName`, `platform`, word limits (`minWords` 90 /
`maxWords` 150), the loop's starting `attempt` (0) and `feedback` (""), the LLM `llmModel`
and `llmBaseUrl`, and the `mockPublishUrl`. Edit this node to change the campaign.

**3. Build Prompt** (Code)
Constructs the two chat messages. The **system** message demands the strict JSON shape and
the word range. The **user** message gives the brief. On a retry it appends a
**REVISION NOTE** with the exact problem ("was 42 words, expand…"). This is what makes the
loop *correct itself* instead of guessing.

**4. Generate Caption (LLM)** (HTTP Request)
POSTs to an OpenAI-compatible `/chat/completions` endpoint (Groq free tier by default).
Auth is a Header-Auth credential so the key never lives in the workflow file. Returns the
model's JSON.
> Note: an HTTP node *replaces* the item's `json` with the API response — that's why the
> next node re-reads the brief from the Campaign Brief node by name.

**5. Check Word Count** (Code)
Strips any ```` ```json ```` fences, `JSON.parse`s the reply into `caption` + `headline`,
counts the caption's words, and decides:
- `isValid` = 90 ≤ words ≤ 150
- `attempt` = previous attempt + 1
- `needsRetry` = not valid **and** attempt < 3
- `feedback` = a specific "expand/shorten to X–Y" note for the next attempt.
It re-emits the brief fields so the loop has everything it needs.

**6. Needs Retry?** (IF)
If `needsRetry` is true → back to **Build Prompt** (regenerate). If false → forward to the
image step. The `attempt < 3` guard guarantees the loop ends; after 3 tries it proceeds
with the best caption so far (graceful give-up).

**7. Compose Post Image (SVG)** (Code)
Builds an SVG: branded gradient background, the **logo top-right** (embedded as base64, so
no external file), the **headline wrapped and centered lower-middle**, and a footer CTA.
Outputs it as binary `data` (an image n8n can preview and pass on).

**8. Human Approval** (Wait → On Form Submitted)
**Pauses the entire execution** and serves a web form showing the caption with an
Approve/Reject dropdown. n8n saves the run to disk and resumes only when the form is
submitted. This is the human-in-the-loop gate.

**9. Approved?** (IF)
Reads the submitted `Decision`. `Approve` → publish path; `Reject` → stop.

**10–11. Publish to Facebook / Instagram (mock)** (HTTP Request)
POST the caption + headline to `mockPublishUrl` (httpbin by default), once per platform.
This stands in for the real Graph API — same shape, no real account, clearly labelled MOCK.

**12. Publish Summary** (Set)
Produces a tidy result object with mock `facebook_post_id` / `instagram_post_id` and the
published caption — the "done" record.

**13. Rejected — Stop** (NoOp)
The dead-end for a rejected post. Nothing is published.

---

## Demo video script (~3 minutes)
1. "This is an n8n AI agent that turns a brief into an approved, branded social post." Show the canvas + the sticky notes.
2. Open **Campaign Brief**, point out the topic and the 90–150 word limit.
3. Click **Execute workflow**. Narrate: "It prompts the LLM, then **counts the words** —
   if it's outside 90–150 it loops back and asks the model to fix it." If a retry happens,
   point at **Build Prompt** running twice.
4. Open **Compose Post Image (SVG)** → Binary preview: "logo top-right, headline
   lower-middle — branded automatically."
5. The run pauses: open the **approval form**, read the caption, choose **Approve**.
   "Nothing publishes without a human — this is the approval gate."
6. Show **Publish Summary** with the mock post IDs. "Publishing is mocked to httpbin so no
   real accounts are touched."
7. Run once more, choose **Reject** → show it stops. Done.

---

## Likely interview questions (and honest answers)
- **"How do you guarantee 90–150 words?"** I don't trust the model to obey on the first
  try. I parse the output, count words, and if it's out of range I regenerate with targeted
  feedback, capped at 3 attempts. Regeneration (not truncation) keeps the copy coherent.
- **"Why force JSON from the LLM?"** So downstream nodes have a reliable contract —
  `caption` for the post, `headline` for the image — instead of parsing free text.
- **"Why an SVG Code node instead of the Edit Image node?"** Edit Image needs ImageMagick
  and fonts (reliable only under Docker) and has a known text-overlay bug. The SVG approach
  runs anywhere with zero dependencies and gives me exact control of positioning. I kept the
  native variant documented as an option (ALT_EDIT_IMAGE.md).
- **"How does the human approval actually pause things?"** The Wait node serialises the
  execution to the database and exposes a resume trigger (here, a form). The run literally
  stops until someone submits Approve/Reject.
- **"Why is the API key not in the file?"** It's a Header-Auth credential; n8n stores
  credentials separately and strips them from exports, so the repo is safe to publish.
- **"What would you add for production?"** Real Meta Graph API nodes with OAuth, a retry/
  backoff on the publish calls, storing the image in object storage, and logging each run.

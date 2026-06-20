# SETUP — run it in 5 minutes (no prior n8n experience needed)

This guide assumes you've never used n8n. Follow it top to bottom.

---

## Step 0 — What you need
- **Node.js 18+** installed (check: open PowerShell, run `node --version`).
- A free **Groq** API key (no credit card). We'll get it in Step 3.

---

## Step 1 — Start n8n

Open **PowerShell** and run:

```powershell
npx n8n
```

The first time, it downloads n8n (a minute or two), then prints something like
`Editor is now accessible via: http://localhost:5678`.
Open **http://localhost:5678** in your browser. Create the local owner account it asks
for (this is just local, any email/password works).

> Alternative (if `npx` gives trouble): Docker → `docker run -it --rm -p 5678:5678 -v n8n_data:/home/node/.n8n docker.n8n.io/n8nio/n8n`
> Docker is also the option to use if you later want the native Edit Image (PNG) node — see ALT_EDIT_IMAGE.md.

---

## Step 2 — Import the workflow
1. In n8n, top-right, click the **three dots (⋯)** → **Import from File**.
2. Choose `workflow/social-post-agent.workflow.json`.
3. You'll see the full graph with sticky-note instructions. 

---

## Step 3 — Get a free Groq key & add the credential
1. Go to **https://console.groq.com** → sign up (free) → **API Keys** → **Create API Key** → copy it (starts with `gsk_...`).
2. In n8n, click the **Generate Caption (LLM)** node.
3. Under **Credential to connect with**, click **Create New Credential** → choose **Header Auth**.
4. Fill in **exactly**:
   - **Name** (the header name): `Authorization`
   - **Value**: `Bearer gsk_your_key_here`  ← keep the word `Bearer` and a space
5. Name the credential `LLM API (Groq)` and **Save**.

> Why a credential and not a field in the workflow? So your key is **never saved inside
> the exported JSON** — n8n stores credentials separately. That's why the GitHub file is
> safe to share.

---

## Step 4 — (optional) edit the brief
Click **Campaign Brief** and change `topic` / `brandName` to whatever you want to post about.
Leave `llmModel` as `llama-3.3-70b-versatile` (free). If Groq ever says that model is
retired, swap to `llama-3.1-8b-instant`.

---

## Step 5 — Run it
1. Click **Execute workflow** (bottom center).
2. Watch the nodes turn green. If the first caption isn't 90–150 words, you'll see
   **Build Prompt** run again (the retry loop) — that's expected.
3. The run **pauses** at **Human Approval**. n8n shows a **"Waiting"** state with a
   **form URL** — open it (or click the node → the form link). You'll see the caption and
   an **Approve / Reject** dropdown.
4. Pick **Approve** → **Submit**. The workflow resumes and runs the two mock publish
   nodes. Open **Publish Summary** to see the fake `facebook_post_id` / `instagram_post_id`.
5. To see the image: click **Compose Post Image (SVG)** → the output panel → **Binary** tab → it previews the composited post.

That's a full successful run. To demo the rejection path, run again and choose **Reject** —
it routes to **Rejected — Stop** and nothing "publishes".

---

## Troubleshooting

| Symptom | Fix |
|---|---|
| LLM node 401 / unauthorized | The credential **Value** must be `Bearer gsk_...` (with `Bearer ` prefix). |
| LLM node 400 "model decommissioned" | In **Campaign Brief**, change `llmModel` to `llama-3.1-8b-instant`. |
| Approval form result not read by `Approved?` | Click **Human Approval** output after submitting; confirm the field is named `Decision`. If your n8n nests it, set the `Approved?` left value to `{{ $json.Decision }}` (already set) or `{{ $json.data.Decision }}`. |
| Want the published request to be visible | In **Campaign Brief**, set `mockPublishUrl` to a fresh URL from https://webhook.site — then watch the POST land there live during the demo. |

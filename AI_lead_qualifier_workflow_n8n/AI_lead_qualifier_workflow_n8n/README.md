# AI Inbound Lead Qualifier & Auto-Responder (n8n + Groq)

A self-hosted **n8n** workflow that turns a website contact form into an automated SDR:
it **qualifies every inbound lead with an LLM**, **auto-replies** with a personalized email in
seconds, and emails a **hot-lead alert** to the sales inbox only for high-fit leads — so no good
lead goes cold and no time is wasted on spam.

---

## The problem it solves

Inbound leads decay fast — the first reply usually wins the deal, but manual triage is slow and
inconsistent, and reps waste hours on low-fit or spam enquiries. This workflow responds **24/7 in
seconds**, scores fit so the team focuses only on real opportunities, and keeps every reply
on-brand.

## What it does

1. A visitor submits the **contact form** (name, email, company, budget, message).
2. **Groq (Llama 3.3 70B)** reads the message and returns **structured JSON**: `icp_fit_score (1–10)`,
   `intent`, `urgency`, `reasoning`, and a ready-to-send `email_subject` + `email_body`.
3. The lead gets an **instant, personalized auto-reply** by email.
4. If `icp_fit_score ≥ 7`, the sales inbox gets a **🔥 hot-lead alert email**; low-fit leads get a
   polite nurture reply and are left out of the alert stream.

## Architecture

```mermaid
flowchart LR
    A[Contact Form<br/>Form Trigger] --> B[AI Qualify Lead<br/>Groq Llama 3.3 70B + Structured Output]
    B --> C[Normalize fields]
    C --> D[Send Auto-Reply<br/>email to lead]
    D --> E{Hot lead?<br/>score >= 7}
    E -- yes --> F[Hot-lead alert<br/>email to sales]
    E -- no --> G[(nurture only)]
```

| Node | Role |
|------|------|
| Lead Intake Form | Public form that triggers the run |
| AI Qualify Lead | Basic LLM Chain; one Groq call does scoring **and** reply drafting |
| Structured Output Parser | Forces clean, typed JSON so downstream logic never breaks on free text |
| Normalize | Flattens the AI output + form data into simple fields, sets `status` |
| Send Auto-Reply | Emails the personalized reply to the lead |
| Hot lead? | Routes on `icp_fit_score` (reads it from Normalize) |
| Send alert | Emails a hot-lead alert to the sales inbox (high-fit only) |

## Tech

- **n8n** (self-hosted, local) — orchestration
- **Groq** (`llama-3.3-70b-versatile`, free tier) — LLM qualification + drafting
- **SMTP** (Gmail App Password) — powers both the auto-reply and the sales alert
- **Structured Output Parser** — enforces typed JSON

---

## Setup

### Prerequisites
- Node.js 20.19–24.x and a local n8n install, running at `http://localhost:5678`.

### 1. Credentials (create in n8n → *Credentials*)
- **Groq API** — free key from `console.groq.com` → *API Keys* → Create. No credit card.
- **SMTP** — Host `smtp.gmail.com`, Port `465`, SSL on, User = your Gmail, Password = a 16-char
  **App Password** (Google Account → Security → 2-Step Verification → App passwords).

### 2. Import
n8n → *Workflows* → *Import from File* → `lead-qualifier.workflow.json`.

### 3. Wire it up
- **Groq Chat Model** node → select the Groq credential, model `llama-3.3-70b-versatile`.
- Both email nodes (**Send Auto-Reply** and the hot-lead alert) → select the SMTP credential and
  set **From** to your Gmail.

### 4. Run
Open the **Lead Intake Form** node → copy the Test URL → submit a lead → watch the execution light
up node-by-node, then check the inbox.

---

## How it's built (node by node)

Each node was built and wired directly in the n8n editor. Build order and configuration:

1. **Lead Intake Form** — added a *Form Trigger* and defined five fields: Name, Email (email type),
   Company, Budget, Message (textarea); Name, Email and Message are required. This generates the
   public form that starts every run.
2. **Groq Chat Model** — added as the language model and connected to the AI step's *Model* input.
   Created a Groq credential (API key), set the model to `llama-3.3-70b-versatile`, and capped
   **Maximum Output Tokens** at 2048. (A smaller 7B model was tried first; it echoed the schema
   instead of answering, so a 70B model was used for reliable JSON.)
3. **Structured Output Parser** — connected to the AI step's *Output Parser* input, with a manual
   JSON schema (`intent`, `icp_fit_score`, `category`, `urgency`, `reasoning`, `email_subject`,
   `email_body`). This forces the model to return typed JSON.
4. **AI Qualify Lead** (*Basic LLM Chain*) — the core node. The prompt defines the SDR task, the
   lead fields and the scoring rules, and asks for a ready-to-send reply; *Require Specific Output
   Format* is on so the parser is applied.
5. **Normalize** (*Edit Fields*) — flattens the parsed AI output and the original form data into
   flat fields: `lead_name`, `lead_email`, `lead_company`, `score`, `intent`, `urgency`,
   `reasoning`, `email_subject`, `email_body`, and a computed `status` (`Hot` if score ≥ 7, else
   `Nurture`).
6. **Send Auto-Reply** (*Send Email / SMTP*) — Gmail SMTP credential (App Password); sends the
   AI-drafted reply to the lead's address.
7. **Hot lead?** (*IF*) — routes on `score ≥ 7`. The score is read from the Normalize node
   (`$('Normalize').item.json.score`), because the email node before it replaces the item with its
   send result.
8. **Hot-lead alert** (*Send Email*) — on the true branch; emails the sales inbox with the lead's
   name, company, score, intent, urgency and the AI's reasoning (all pulled from Normalize).

**Setup needed to run it:** a local n8n instance, a free Groq API key, and a Gmail App Password for
SMTP — that's it. Credentials live in n8n, not in the exported workflow, so the JSON in this repo is
safe to share.

---

## Sample input → output

**Input (form):**
> Name: Sarah Lin · Email: sarah@acmelogistics.com · Company: Acme Logistics · Budget: $3k/mo ·
> Message: "We run 40 trucks and get buried in manual shipment-status emails. We need to automate
> customer notifications and a daily ops report, and we're ready to start this month."

**AI output (abridged):**
```json
{
  "icp_fit_score": 9,
  "intent": "demo_request",
  "urgency": "high",
  "reasoning": "Real logistics company with a clear need, disclosed budget, and immediate intent to start.",
  "email_subject": "Sarah – Automating Your Truck Shipment Updates",
  "email_body": "Hi Sarah, ... proposing two call slots ... — The Opperate Team"
}
```
→ Auto-reply emailed to Sarah; 🔥 hot-lead alert emailed to the sales inbox.

---

## Design decisions

- **One LLM call, not three** — scoring and the reply draft come from a single structured
  response. Fewer tokens, lower latency, lower cost.
- **Structured Output Parser** — the model must return typed JSON, so the routing and emails never
  break on malformed text. This is the reliability difference between a demo and production.
- **Channel-agnostic alerting** — Telegram is restricted on some networks (e.g. Pakistan), so
  alerts route via email; switching to Slack/Discord/Telegram is a one-node change. Pick the
  channel that's reliable where the system runs.
- **Secrets live in n8n credentials, never in the workflow** — this exported JSON is safe to
  commit; no keys are in it.
- **Routing, not just replying** — qualification decides who gets human attention, which is where
  the ROI is.
- **Scales cleanly** — move n8n to queue mode for volume, and add a CRM/Sheets node for logging +
  de-duplication by email.

## Possible extensions
- Log every lead to Google Sheets / a CRM (HubSpot, Pipedrive) with status.
- De-dupe repeat senders; rate-limit per domain.
- Enrich with a company-lookup API before scoring.
- Add an error-workflow to catch and retry failed sends.

---

* Develper : [MUAZZAZM Hussain] ·

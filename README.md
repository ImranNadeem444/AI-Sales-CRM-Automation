# AI Sales CRM Automation

An end-to-end, **AI-driven sales pipeline** built on **n8n**. It automates both sides of B2B revenue operations:

- **Inbound:** Qualifies every incoming inquiry with Google Gemini, scores and tiers it, deduplicates records in a CRM data store, and replies to the prospect by Gmail and WhatsApp within seconds.

- **Outbound:** Discovers local businesses on Google Maps via Serper, audits their websites for conversion and SEO gaps, writes a tailored sales pitch with AI, and contacts them automatically.

Every step alerts the sales manager with structured intelligence so no lead slips through.

---

## Highlights

- **Deterministic AI Lead Qualification:** Google Gemini analyzes each inquiry and returns strict structured JSON (tier, score 0–100, summary, email_subject, email_body).

- **HOT / WARM / COLD Routing:** Leads are automatically tiered based on budget thresholds and AI intent scoring.

- **CRM Memory with Deduplication:** Queries existing records in n8n Data Tables by email before writing—returning leads are updated in place while net-new leads are inserted.

- **Multi-Channel Engagement:** Dispatches personalized replies via Gmail (OAuth2) and WhatsApp (GREEN-API).

- **Automated Outbound Prospecting:** Queries Google Maps via Serper, scrapes live websites, extracts contact emails and chat/SEO signals via JavaScript, and handles businesses with or without websites.

- **2-Layer Fault Tolerance:** Combines node-level auto-retries (Retry On Fail + On Error: Continue) with a decoupled Error Trigger monitoring workflow for real-time crash alerts.

---

## Architecture & Workflow Screenshots

### 1. Inbound Pipeline: From Inquiry to Qualified Lead

**Lead Qualification & CRM Automation**

This workflow processes incoming sales inquiries, qualifies leads using Google Gemini, checks budget thresholds, prevents duplicate CRM records, and sends personalized customer responses.

![Inbound n8n Workflow](1.png)

**Workflow Process:**

```text
Sales Inquiry Form
       |
       v
Clean & Normalize Inputs
       |
       v
AI Lead Qualification
(Gemini + Structured Output Parser)
       |
       v
Check Budget Threshold
       |
       +----> Tag HOT Lead
       |
       +----> Tag COLD Lead
       |
       v
Lookup Existing Lead (CRM Data Table)
       |
       +----> Exists: Update Existing Lead
       |
       +----> New: Insert New Lead
       |
       v
Send Customer Email (Gmail)
       |
       v
Send Customer WhatsApp (GREEN-API)
       |
       v
Alert Sales Manager (Gmail)
```

### 2. Outbound Pipeline: From Google Maps to Personalized Pitch

**Automated Business Prospecting & Sales Outreach**

This workflow discovers local businesses using Google Maps via Serper, audits their websites, extracts relevant business information, generates personalized sales pitches using Google Gemini, and automates outreach.

![Outbound n8n Workflow](2.png)

**Workflow Process:**

```text
Prospecting Form
(Niche + Location + Batch Limit)
       |
       v
Search Google Maps (Serper API)
       |
       v
Split Out -> Limit
       |
       v
Has Website?
       |
       +----> Yes: Audit Prospect Website (HTTP Request)
       |
       +----> No: Continue to Merge
       |
       v
Merge (Append)
       |
       v
Extract Audit Signals
(JavaScript: email regex, chat widget & SEO check)
       |
       v
Outbound AI Sales Strategist
(Gemini + Structured Output Parser)
       |
       v
Save Outbound Lead (CRM Data Table)
       |
       v
Send Outbound WhatsApp (GREEN-API)
       |
       v
Has Public Email?
       |
       +----> Yes: Send Prospect Pitch Email (Gmail)
       |
       +----> Alert Sales Manager Outbound (Gmail)
```

### 3. Global Error Monitoring

**Automated Error Detection & Email Alerts**

This workflow monitors failures across the automation workflows using an Error Trigger and sends diagnostic crash alerts through Gmail.

![Global Error Monitoring Workflow](3.png)

**Workflow Process:**

```text
Error Trigger (Linked via Workflow Settings)
       |
       v
Send Diagnostic Crash Alert (Gmail)
       |
       v
Workflow Name
Failed Node
Error Message
Execution URL
```

---

## Tech Stack

| Layer | Technology |
|---|---|
| **Orchestration** | n8n |
| **AI / LLM** | Google Gemini 2.5 Flash (LangChain nodes in n8n) |
| **Structured Output** | n8n Structured Output Parser |
| **CRM Storage** | n8n Data Tables (leads) |
| **Email Delivery** | Gmail API (OAuth2) |
| **WhatsApp Automation** | GREEN-API |
| **Lead Discovery** | Serper.dev (Google Maps Places API) |
| **Custom Parsing** | JavaScript (Code node) |

---

## AI Output Schema (Inbound)

Google Gemini analyzes incoming sales inquiries and returns structured JSON containing the lead tier, score, summary, and personalized email response.

```json
{
  "tier": "HOT",
  "score": 90,
  "summary": "Short qualification summary of the lead",
  "email_subject": "Personalized subject line",
  "email_body": "Personalized reply to the prospect"
}
```

---

## Author

**Imran Nadeem**

AI Automation Engineer | n8n & LLM Workflow Specialist

**Email:** imranf22nadeem@gmail.com

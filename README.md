# AI Automation & Agent Engineering — Portfolio Demos

Three end-to-end, reliability-focused AI automation demo projects built for small and mid-sized businesses (**agencies, clinics, e-commerce, and finance teams**). Every project is engineered around **controllability over hype**: strict schema validation, deterministic guardrails, human-in-the-loop approval gates, and graceful degradation when upstream APIs fail.

All datasets and business entities are synthetic; zero API keys or private data are committed.

---

## Featured Projects

| Project | Business Problem Solved | Stack & Delivery | Key Safety Guardrails | Repository |
|---|---|---|---|---|
| **A. Inquiry Triage & Approval Agent** | Stops inbound leads and urgent support emails from sitting unread while ensuring AI never sends an unapproved reply to a customer. | **n8n** workflow JSON (Web Form + optional IMAP + Google Sheets + Slack + SMTP) + standalone Interactive Console | Prompt-injection defence, JSON schema validation, confidence gate, mandatory Slack *Approve / Decline* pause (48h timeout), full audit log | **[`wruistar/inquiry-triage-n8n`](https://github.com/wruistar/inquiry-triage-n8n)** |
| **B. Support & Booking Agent** | Gives clinics and local service businesses a 24/7 website & Telegram receptionist that never hallucinates prices or medical advice. | **Python 3.10+ stdlib only**, SQLite, Web Chat + Live Guardrail Inspector, Basic-Auth Staff Ops Dashboard, optional Telegram, Docker/Render | Strict FAQ source-ID verification, confidence threshold, mid-booking cancel, per-session locking, automatic human handoff & LLM-outage fallback | **[`wruistar/support-booking-agent`](https://github.com/wruistar/support-booking-agent)** |
| **C. Invoice & Receipt Extraction Pipeline** | Eliminates manual bookkeeping data entry from PDF/image invoices while catching unreadable scans before ERP import. | **Python**, OpenAI-compatible Vision LLM, `openpyxl`, `poppler`, styled Excel/CSV + self-contained HTML Audit Dashboard | Deterministic financial checks (`subtotal + tax − discount = total`, line-item sum, ISO dates & currency), auto-flagging low-confidence fields yellow/red | **[`wruistar/invoice-extraction`](https://github.com/wruistar/invoice-extraction)** |

---

## Architecture Overview

<table>
  <tr>
    <td width="33%" valign="top">
      <strong><a href="https://github.com/wruistar/inquiry-triage-n8n">A. Inquiry Triage (n8n)</a></strong><br>
      <a href="https://github.com/wruistar/inquiry-triage-n8n"><img src="assets/flow.png" alt="Inquiry Triage Architecture" /></a>
    </td>
    <td width="33%" valign="top">
      <strong><a href="https://github.com/wruistar/support-booking-agent">B. Support &amp; Booking Agent</a></strong><br>
      <a href="https://github.com/wruistar/support-booking-agent"><img src="assets/architecture.png" alt="Support Agent Architecture" /></a>
    </td>
    <td width="33%" valign="top">
      <strong><a href="https://github.com/wruistar/invoice-extraction">C. Invoice Extraction</a></strong><br>
      <a href="https://github.com/wruistar/invoice-extraction"><img src="assets/pipeline.png" alt="Invoice Extraction Pipeline" /></a>
    </td>
  </tr>
</table>

---

## Engineering Principles Across All Three Projects

- **Human-in-the-loop by default**: High-impact actions (customer emails, appointment confirmations, accounting imports) pause for human verification or highlight exceptions automatically.
- **Model-agnostic OpenAI-compatible APIs**: Switch freely between OpenAI (`gpt-4o`, `gpt-4o-mini`), Gemini OpenAI-compatible endpoints, OpenRouter, or other gateways via `.env` / n8n settings.
- **Zero-cost offline testing**: Every repository ships with an offline mock mode and automated `unittest` suite (**23 tests across the three repos**) so reviewers can verify behavior without an API key.
- **Client-owned deployment**: Workflows and code are delivered cleanly for the client's own n8n Cloud, VPS, or cloud environment—no vendor lock-in.

## Deployment & Non-Technical Client Handover

Small business clients do not need to manage terminals, API keys, or servers on their own. Every engagement is structured for smooth, client-owned handover:

- **No n8n instance yet?** Deploy on **n8n Cloud** (managed hosting, zero server maintenance) or on a **client-owned VPS / Railway / Render** instance with HTTPS webhooks configured.
- **No LLM API key yet?** Includes a short onboarding session to create the client's own OpenAI / Gemini / OpenRouter API key with a hard monthly spending limit on usage-based API billing.
- **Zero-CLI operations**: Web widgets embed cleanly into WordPress/Shopify/Webflow (`Dockerfile` + `render.yaml` included for Project B with Basic Auth enabled by default), and batch document extractors can be wired to watched Google Drive folders, email attachments, or spreadsheets.
- **Full ownership**: All workflows, code, accounts, and data remain 100% under the client's own accounts, delivered with clear setup documentation.

## Security & Licensing

- **Secrets**: Only `.env.example` templates are included. Real API keys live in local `.env` (git-ignored) or encrypted n8n Credentials.
- **Code License**: MIT License (see [`LICENSE`](LICENSE)).
- **n8n Compliance**: n8n is licensed under the *Sustainable Use License*. Client engagements deliver workflow JSON + setup documentation so each client runs n8n on their own n8n Cloud account or internal server.

# ai-faq-chatbot

FAQ chatbot for an online shop, built on n8n. Answers the repetitive support questions instantly, in the customer's language, **only from the shop's own approved FAQ**, and hands over to a human when it is not sure.

Built as an MVP for a demo client (fictional tea shop, "Nordic Tea Co.").

## Problem
Two people handle support by email; ~70% of tickets are the same ten questions (shipping times, returns, tracking, brewing, allergens). The shop wants instant answers on the website, but a bot that invents policies is worse than no bot.

## How it works
```
Widget ──POST /webhook/faq-chat──▶ ValidateInput ─▶ LoadFaqs (PostgreSQL)
                                        │                │
                                  400 if invalid     BuildPrompt (whole FAQ catalogue)
                                                         │
                                                  gpt-4o-mini (JSON: language, faq_ids, confidence, reply)
                                                    │        │ error
                                                    │     RetryPlan ─▶ CanRetry ─▶ Backoff (1 s, 2 s) ─▶ back to gpt-4o-mini
                                                    │                     │ no more retries / permanent error
                                                  ParseAnswer  ◀──────────┘   ◀── rules decide
                                                         │
                                         LogConversation ─▶ JSON reply to the widget
                                    (sub-workflow Sub_LogConversation)
```
If the answer is not reliable, the bot replies with a fixed hand-off message (en/it/de/fr/es) asking for an email. A second call (`action: leave_contact`) stores the email with the unanswered question in `handoff_requests` and **emails the support team** (`NotifyTeam` node: question, customer email, Reply-To set to the customer so support just hits "reply"). The email is sent only for new requests (a repeated identical request does not notify twice) and a mail failure never blocks the customer's response: the request is already safe in the database.

### Design choices
- **The LLM proposes, the rules decide.** The reply is shown only if it cites at least one real FAQ id from the database, is non-empty and has confidence ≥ 0.6. Anything else (invalid JSON, API error, unknown ids, out-of-scope question) becomes a hand-off. The hand-off text is a fixed template, never LLM-generated.
- **No vector DB.** The whole catalogue (25 FAQs ≈ 2.5k tokens) goes in the prompt: simpler, no embeddings to keep in sync, < $0.001 per message with gpt-4o-mini. Beyond ~200 FAQs, pre-filter with pgvector.
- **FAQs live in PostgreSQL**, not in the workflow: the client edits rows (or re-runs `seed_faqs.sql` with their own text) without touching n8n.
- **Prompt-injection hardening**: customer text is passed as untrusted data in delimiters, and the fixed rules in `ParseAnswer` limit what can be shown.
- **Retry with exponential backoff, then fallback.** The LLM call has 3 attempts with waits of ~1 s and ~2 s (+ jitter), kept short because the customer is waiting. Errors that cannot heal (quota, credentials, unknown model, bad request) skip the retries. When retries run out the request goes down the fallback branch to `ParseAnswer`, which answers with the hand-off message: the customer always gets a reply. Read-only/idempotent DB nodes (`LoadFaqs`, `SaveHandoff`) retry 3× at 1 s; the conversation log does not, to avoid duplicate rows. Unhandled failures reach `Global_ErrorHandler` (Telegram alert).
- **Logging is a sub-workflow** (`Sub_LogConversation`): typed inputs (`session_id, user_message, reply, matched_faq_ids, confidence, handoff`), normalisation, insert, returns `conversation_id`. Any future channel (WhatsApp, email bot) logs the same way, and a schema change is made in one place.
- **Everything is logged** (`conversations`) with the FAQ ids used and the confidence, so any answer can be traced to its source.
- **Language**: detected from the text of the message (not from countries it mentions); the model answers in that language.

### Useful queries
```sql
SELECT * FROM unanswered_questions;   -- what to add to the FAQ next
SELECT * FROM daily_resolution;       -- % of messages answered without a human
SELECT * FROM handoff_requests WHERE status = 'open';
```

## Run it
1. `cp .env.example .env` and fill in the values.
2. `docker compose up -d` (creates the schema and loads the sample FAQs on first start).
3. In n8n: create the credentials **Postgres** (host `postgres`, DB/user/password from `.env`) and **OpenAI**, and **SMTP** (the client's mail provider; for local tests use [Mailpit](https://github.com/axllent/mailpit): `docker run -p 1025:1025 -p 8025:8025 axllent/mailpit`). Import `workflow/sub-log-conversation.json` first, assign the Postgres credential and publish/activate it. Then import `workflow/ai-faq-chatbot.json`, select `Sub_LogConversation` in the `LogConversation` node, assign the credentials to the Postgres, OpenAI and NotifyTeam nodes, set the real sender/recipient addresses in `NotifyTeam`, and activate it.
4. Put your public n8n URL in `widget/index.html` (`WEBHOOK`) and paste the widget block into the site theme.
5. Test: `powershell -File examples/test-chat.ps1 -BaseUrl http://localhost:5678`

### Before going live
The webhook is open on purpose for the local demo: no authentication, `allowedOrigins: *`, no rate limit. Anyone who finds the URL could send messages and spend OpenAI credits. Before a public launch:

1. **HTTPS and a reverse proxy** (Nginx + Let's Encrypt, or Cloudflare) in front of n8n; expose only `/webhook/faq-chat`, not the editor.
2. **Restrict origins**: replace `allowedOrigins: *` on the Webhook node with the shop's domain.
3. **Rate limit at the proxy**, per IP (e.g. Nginx `limit_req` around 10 requests/minute) and a cap on message length (already validated in `ValidateInput`).
4. **Spending cap** on the OpenAI project (monthly budget limit), so abuse can never cost more than a known amount.
5. **Bot protection** if abuse appears: a Cloudflare Turnstile token checked before the LLM call.

Why not a secret API key in the widget? The widget runs in the customer's browser, so any key in it is public. A header key (n8n *Header Auth*) is the right choice only when the caller is a server, e.g. a backend that forwards messages from WhatsApp or email.

### API
`POST /webhook/faq-chat`
```json
{ "session_id": "abc12345", "message": "How long does delivery take?" }
→ { "status": "ok", "reply": "…", "handoff": false, "needs_contact": false, "sources": [1] }
```
```json
{ "session_id": "abc12345", "action": "leave_contact", "email": "customer@example.com" }
```

## Known limits (MVP)
- No order lookup (Shopify API is the natural phase 2; needs identity checks before showing order data).
- Each message is answered on its own: no conversation memory ("and to the UK?" will not work).
- No authentication or rate limiting on the webhook yet: see [Before going live](#before-going-live).
- The model could in theory add detail that is not in the FAQ; the prompt forbids it and the test suite checks the main cases, but there is no automatic fact check on the reply text.
- The notification address is hard-coded in the `NotifyTeam` node (and the support address in `ParseAnswer`); move both to environment variables if several shops share one instance.
- An LLM outage is handled silently (customers get the hand-off message, no alert is sent): watch `daily_resolution`, or add an alert on the fallback branch.
- In the Postgres credential use the service name (`postgres` in compose) or `host.docker.internal`, never a container IP: Docker reassigns IPs on restart.
- The customer is not told if the notification email failed (the request is saved and visible in `handoff_requests WHERE status = 'open'`).

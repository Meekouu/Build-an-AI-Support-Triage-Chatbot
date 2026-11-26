# AI Support Triage Chatbot (n8n)

A deterministic support triage and human-in-the-loop escalation workflow built in **n8n** using **Google Gemini** (`gemini-3.5-flash-lite`), **Structured Output Parser**, **Code** validation nodes, session-scoped **Simple Memory**, and **Discord REST API** reaction polling.

## Key Features

- **Strict Field Extraction (No Guessing):** Uses Gemini + a Structured Output Parser to extract `customer_name`, `issue_summary`, `category`, `severity`, and `follow_up_question` while leaving unknown or unstated fields empty.
- **Deterministic Validation & Spam Guard:** A `Validate` Code node checks name validity (blocking empty, single-character, and placeholder/spam strings), summary length, valid categories, and integer severity (`1–5`), flagging missing names as `rejected_spam`.
- **Conversational Follow-Up with Memory:** Incomplete or spam-flagged turns append the user message and follow-up prompt into `Simple Memory` (keyed by `sessionId`) so subsequent replies retain context.
- **Severity 5 Discord Escalation & Polling:** Critical tickets (`severity === 5`) post a message to a Discord channel via HTTP Request, add ✅ and ❌ reactions, wait in a 15-second polling loop (`Wait15` → `Get Message` → `Descision` → `Switch`), and update the Discord message via `PATCH` (`Resolved`).
- **Clean Chat Responses & Session Reset:** Uses `responseMode: "responseNodes"` with dedicated `Chat` send-message nodes and `Delete Memory` (`deleteMode: "all"`) so users get clean text replies instead of raw JSON and resolved sessions don't re-fire old alerts.

## Workflow Pipeline

1. **Intake & Context (`When chat message received` → `Chat Memory Manager` → `Build Context`):** Reads the incoming `chatInput` and formats recent `Simple Memory` turns into a `Customer:` / `Assistant:` transcript.
2. **Extraction & Validation (`Basic LLM Chain` + `Google Gemini Chat Model` + `Structured Output Parser` → `Validate` → `If`):** Evaluates `is_complete` and builds a `TICK-XXXXXX` payload.
3. **Follow-Up Branch (`If` false → `Add` → `Follow-up` → `Chat1`):** Stores the turn in memory and sends the follow-up or spam warning to the chat.
4. **Routing & Escalation (`Clear` → `Critical`):**
   - **Severity 5 (`true`):** Posts to Discord (`Send Alert`), adds ✅ (`Add1`) and ❌ (`Add2`), polls message reactions (`Wait15` → `Get Message` → `Descision` → `Switch`), edits the Discord message (`Resolved`), clears session memory (`Delete Memory`), and replies in chat (`Chat`).
   - **Non-Critical / Approved (`false` / `Switch` output 0):** Sends `payload` via `POST` to a local webhook (`http://localhost:5678/webhook/...`) and formats a queue/priority response in `Confirmation`.

## Setup & Configuration

1. **Import Workflow:** In n8n, import `workflow/ai-support-triage-chatbot.json`.
2. **Configure Credentials:**
   - Attach your **Google Gemini(PaLM) Api** credential to `Google Gemini Chat Model`.
   - Attach your **Discord Bot Auth** (`Bot <TOKEN>` header) credential to `Send Alert`, `Add1`, `Add2`, `Get Message`, and `Resolved`.
3. **Update Channel ID & Webhook URL:**
   - Replace the Discord channel ID (`1575511852664758304`) in the Discord HTTP Request nodes with your target channel ID.
   - Point the `HTTP Request` node (`http://localhost:5678/webhook/63787399-1fbe-4ca5-afb4-83f56c8c7ec0`) to your downstream ticket webhook endpoint (and ensure a response node is attached on the standard/approved path if running with `responseMode: "responseNodes"`).
4. **Sanitize Before Committing:** Remove hard-coded channel IDs, local webhook UUIDs, and instance/credential IDs if publishing publicly.

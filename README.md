<img width="1830" height="799" alt="image" src="https://github.com/user-attachments/assets/f18f7b1f-d8ad-428b-b531-6bfadd4cdde8" />
<img width="1536" height="823" alt="image" src="https://github.com/user-attachments/assets/bee512b5-25f0-4b46-a07e-4d1a4364f7ec" />
<img width="1369" height="607" alt="image" src="https://github.com/user-attachments/assets/d7587c25-b2ef-4b0c-a9c9-87c4cc1bce6c" />







# 📞 AI Voice Receptionist
### Never Miss a Business Call Again — AI Handles It 24/


## 🎯 The Problem This Solves

Small business owners miss **40-60% of inbound calls** during busy hours. Every missed call = a lost client.

This system deploys an AI voice receptionist that:
- Picks up **every call instantly**, 24/7
- Holds **natural conversations** — answers questions, quotes pricing, books appointments
- Sends the **owner a full call summary** via email immediately after
- **Logs every call** to Google Sheets for review
- Requires **zero human involvement** for routine inquiries

---

## 🏗️ System Architecture

```
📞 Incoming Call
       ↓
[VAPI Voice AI Agent]
       ↓ Natural conversation via GPT-4o
  ┌────────────────────────────┐
  │  - Services & pricing info  │
  │  - Business hours           │
  │  - Appointment booking      │
  │  - Takes messages           │
  └────────────────────────────┘
       ↓ Call ends
[n8n Webhook Triggered]
       ↓
[Validate Call Data] ──→ [400 Error if invalid]
       ↓
[Format Call Summary — Code Node]
       ↓
  ┌────────────┬─────────────────┐
  │            │                 │
[Gmail]  [Google Sheets]   [Respond 200]
  │            │
Email to    Call log
 owner      appended
```

---

## ⚙️ Tech Stack

| Tool | Role |
|------|------|
| **VAPI** | Voice AI agent — handles phone calls with natural speech |
| **GPT-4o** | Brain of the voice agent — understands & responds intelligently |
| **n8n** | Automation backbone — orchestrates everything post-call |
| **Gmail** | Sends formatted call summary to business owner |
| **Google Sheets** | Logs every call for reporting & review |
| **Webhook** | Real-time trigger from VAPI → n8n on call end |

---

## 🤖 VAPI Assistant Capabilities

The AI receptionist can handle:

| Caller Request | AI Response |
|---------------|-------------|
| "What services do you offer?" | Explains full service list |
| "How much does it cost?" | Quotes pricing range |
| "Are you open on Saturday?" | States business hours |
| "I want to book an appointment" | Collects name, date, time |
| Complex/out-of-scope question | "Let me have someone call you back" |

**Voice Settings:**
- Model: `GPT-4o` for highest quality responses
- Speech: Natural, conversational tone
- Response length: Under 2 sentences (keeps calls efficient)
- Language: English

---

## 📋 n8n Workflow — Node Breakdown

### Node 1 — Webhook Trigger
Receives `POST /vapi-call-ended` from VAPI server URL when any call ends. Response mode set to `Respond to Webhook Node`.

### Node 2 — Validate Call Data (IF Node)
Checks `call` object exists in payload. Routes to `400 Error` if missing, proceeds if valid.

### Node 3 — Format Call Summary (Code Node)
Parses VAPI's raw payload and structures clean data:
- Caller number, duration, status
- Full transcript & AI-generated summary
- Appointment details (if booked)
- Resolution status
- Timestamp

### Node 4 — Gmail Notification
Sends formatted email to business owner immediately after call ends:
```
📞 NEW CALL SUMMARY
━━━━━━━━━━━━━━━━━━━━━━━
👤 Caller: +923001234567
⏱️ Duration: 120 seconds
✅ Resolved: Yes

📅 APPOINTMENT
━━━━━━━━━━━━━━━━━━━━━━━
✅ Booked for: 2026-07-01 15:00

📝 CALL SUMMARY
━━━━━━━━━━━━━━━━━━━━━━━
Caller interested in automation services.

🤖 STATUS
━━━━━━━━━━━━━━━━━━━━━━━
✅ Call fully handled by AI
```

### Node 5 — Google Sheets Log
Appends row to master call log sheet:

| Call ID | Caller | Duration | Resolved | Appointment | Time | Summary | Date |
|---------|--------|----------|----------|-------------|------|---------|------|
| call_001 | +923xx | 120s | Yes | Yes | 3PM Mon | ... | 2026-07-01 |

### Node 6 — Respond 200
Returns success response to VAPI confirming webhook received.

---

## 🧪 Testing

### Option 1 — VAPI Browser Test (Recommended)
1. VAPI Dashboard → AI Receptionist → **"Talk"** button
2. Have a real conversation with the AI
3. End the call
4. Check Gmail for summary email
5. Check Google Sheets for logged row

### Option 2 — Postman / curl
```bash
curl -X POST https://your-n8n.com/webhook-test/vapi-call-ended \
  -H "Content-Type: application/json" \
  -d '{
    "call": {
      "id": "call_test_001",
      "customer": { "number": "+923001234567" },
      "duration": 120,
      "status": "completed"
    },
    "transcript": "Caller asked about pricing. AI explained $500-$2000 range. Caller booked appointment for Monday 3PM.",
    "summary": "Caller interested in automation services. Appointment booked for Monday 3PM.",
    "appointment": {
      "name": "Ahmed Khan",
      "time": "2026-07-01 15:00"
    },
    "resolved": true
  }'
```

**Expected Result:**
```json
{ "status": "success", "message": "Call summary processed" }
```

---

## 🔐 Credentials Required

| Service | How to Get |
|---------|-----------|
| VAPI API Key | [vapi.ai](https://vapi.ai) — Free account, 10 credits included |
| Gmail OAuth2 | Google Cloud Console → OAuth credentials |
| Google Sheets OAuth2 | Same Google Cloud project |

---

## 🚀 Setup Instructions

1. **Clone repo** → import `workflow.json` into n8n
2. Create VAPI account → build Assistant with provided system prompt
3. Set **Server URL** in VAPI → paste n8n webhook URL
4. Connect **Gmail OAuth2** in n8n credential manager
5. Create **Google Sheet** with headers → connect in Node 5
6. **Activate** workflow in n8n
7. Test via VAPI **"Talk"** button

---

## 📊 What This Demonstrates

- ✅ Voice AI integration (VAPI + GPT-4o) in production workflow
- ✅ Real-time webhook orchestration with n8n
- ✅ Multi-service pipeline (Voice → Email → Sheets)
- ✅ Input validation & error handling
- ✅ Structured data parsing from AI responses
- ✅ Real business problem solved end-to-end

---

## 📁 Repository Structure

```
├── workflow.json                  # n8n workflow — import this
├── vapi-system-prompt.txt         # VAPI assistant system prompt
├── README.md                      # You are here
└── assets/
    ├── workflow-screenshot.png    # n8n workflow visual
    └── email-sample.png           # Sample owner notification
```

---

## 👨‍💻 Built By

**Abdullah** — AI Automation Specialist
BS Artificial Intelligence — FAST NUCES Islamabad
Stack: n8n · VAPI · GPT-4o · LangGraph · RAG · Python

🔗 [Upwork Profile](#) · [LinkedIn](#) · [Portfolio](#)

---

> 💡 **Portfolio Note:** Part of a 10-15 project AI automation portfolio. Each project solves a real business problem using modern AI + automation tools.

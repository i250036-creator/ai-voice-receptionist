# Voice receptionist • Post-call SMS and call log

When a business misses a follow-up, the owner needs to know who called and what to do next. This n8n workflow formats a completed call event, sends the owner a Twilio SMS and records the call in Google Sheets.

[Workflow JSON](./project5_voice_receptionist.json) · [Vapi prompt](./vapi-system-prompt.txt) · [Python voice backend example](https://github.com/i250036-creator/enterprise-voice-agent)

## How the handoff works

1. A POST arrives at the `vapi-call-ended` webhook. The validation node checks for a non-empty `call` object and routes invalid input to an HTTP 400 response.
2. The formatter reads the caller, duration, summary, resolution and any supplied appointment details.
3. Twilio sends an **SMS to the owner**. Unresolved calls include a follow-up reminder.
4. Google Sheets appends a row to the `Calls` tab and the webhook returns HTTP 200 on success.

The included prompt gives a voice assistant example dialogue and business information. The workflow handles events **after** the conversation. Appointment details come from the payload. Calendar scheduling and email delivery are separate integrations.

<details>
<summary>Project screenshots</summary>

<img width="1830" height="799" alt="Voice receptionist project screenshot 1" src="https://github.com/user-attachments/assets/f18f7b1f-d8ad-428b-b531-6bfadd4cdde8" />

<img width="1536" height="823" alt="Voice receptionist project screenshot 2" src="https://github.com/user-attachments/assets/bee512b5-25f0-4b46-a07e-4d1a4364f7ec" />

<img width="1369" height="607" alt="Voice receptionist project screenshot 3" src="https://github.com/user-attachments/assets/d7587c25-b2ef-4b0c-a9c9-87c4cc1bce6c" />

</details>

## Set up a test

- Import [project5_voice_receptionist.json](./project5_voice_receptionist.json) into n8n. Keep it inactive until you have checked the destinations.
- Connect Twilio and Google Sheets in the credential manager. Replace `YOUR_TWILIO_NUMBER`, `YOUR_OWNER_NUMBER` and `YOUR_GOOGLE_SHEET_ID`. Use a test recipient you control.
- Create a sheet named `Calls` with the header row below.

```text
Call ID,Caller Number,Duration (s),Resolved,Appointment Booked,Appointment Time,Appointment Name,Summary,Date
```

- Review the [assistant prompt](./vapi-system-prompt.txt) and replace sample business details. Compare your provider's event structure to the example. Map nested reports into the expected top-level fields before validation.
- Listen on the webhook's test URL and send the following JSON. A connected Twilio account can send a real SMS and incur charges.

```json
{
  "call": {
    "id": "call_demo_001",
    "customer": { "number": "+12025550123" },
    "duration": 74,
    "status": "completed"
  },
  "summary": "Caller requested a callback about a quote.",
  "resolved": false
}
```

## Acceptance checks

| Test | Expected behaviour |
| --- | --- |
| Unresolved example above | The SMS requests follow-up. The sheet records the same call ID and duration. |
| Add `"appointment": {"name":"Alex","time":"2027-01-04 15:00"}` | The supplied time appears in the alert and the row. This does not reserve a calendar slot. |
| Send an empty object | The error branch responds with `MISSING_CALL_DATA` before the SMS step. |

The export sends the SMS first. If the sheet write fails, replaying the event can send a second alert. Add duplicate handling keyed by call ID before using automatic retries. Keep real transcripts and credentials out of public examples.

---

**[Abdullah Feroz](https://github.com/i250036-creator)** · [Portfolio](https://abdullah-feroz.netlify.app/) · [LinkedIn](https://www.linkedin.com/in/abdullah-feroz-465126379/) · [Upwork](https://www.upwork.com/freelancers/~010e9b5a2a2f1e47c8)

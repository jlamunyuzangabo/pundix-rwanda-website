# Pundix customer-response agent — staged plan

## Goal

Help Pundix respond to website inquiries faster without allowing an AI system to invent prices, stock, equipment specifications, delivery promises, clients, or company credentials.

## Stage 1 — no AI, reliable intake

- Website form submits to a secure Cloudflare Worker.
- Worker validates fields and rejects oversized or malformed submissions.
- Worker sends a notification to `admin@pundixrwanda.com`.
- Worker stores only the minimum necessary inquiry data.
- Auto-reply confirms receipt and says a human will follow up.

## Stage 2 — AI classification and draft

The model receives only the submitted inquiry and a fixed company facts file. It returns structured JSON:

```json
{
  "service": "materials | machinery | events | other",
  "urgency": "normal | needs-human-review",
  "missing_information": [],
  "draft_acknowledgement": "",
  "human_review_required": true
}
```

The draft is sent to the Pundix team for review. The model must not send a quote or booking confirmation.

## Stage 3 — optional customer chat

Only after the email workflow is stable, add a website chat widget. It should answer from an approved knowledge base and hand off to a human whenever the customer asks about price, availability, specifications, delivery, contracts, complaints, or anything not in the knowledge base.

## Human approval rules

Always require human approval for:

- Prices and quotations
- Stock or equipment availability
- Delivery dates or guarantees
- Equipment ownership or specifications
- Bookings and contracts
- Refunds, disputes, or complaints
- Any statement about clients, projects, certifications, awards, or company size

## Credentials and privacy

- Store API keys only as Cloudflare Worker secrets.
- Never expose an AI API key in browser JavaScript.
- Do not store email passwords in GitHub.
- Add a privacy notice before collecting customer data publicly.
- Limit access to inquiry records to authorized Pundix staff.

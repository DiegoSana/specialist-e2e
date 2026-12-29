---
paths:
  - "tests/helpers/whatsapp.ts"
  - "tests/helpers/fast-forward-request.ts"
  - "tests/whatsapp-followup.spec.ts"
  - "tests/review-moderation.spec.ts"
---

# Simulating WhatsApp replies — real webhook, not the dev-only endpoint

- To simulate a client/provider WhatsApp reply, call `simulateWhatsAppReply()` in
  `tests/helpers/whatsapp.ts`, which `POST`s straight to the real inbound webhook
  (`POST /api/webhooks/twilio`, `{ MessageSid, From: 'whatsapp:<phone>', Body, AccountSid: 'ACtest' }`).
  **Never** use the dev-only `/admin/whatsapp/conversations/:id/simulate-reply` endpoint from a
  spec — that one only works when `WHATSAPP_PROVIDER=local`, and this suite needs to keep working
  regardless of that setting. `specialist-be`'s inbound-processing code
  (`RequestInteractionService.processInboundMessage`) has zero branch on `WHATSAPP_PROVIDER` — it's
  the exact same function `simulate-reply` wraps — so posting to the real webhook works identically
  under any provider.
- This only works if the **outbound** send that produced the interaction actually succeeded: only a
  successful `sendMessage` stores `twilioMessageSid`/`metadata.recipientPhone` on the interaction,
  and `simulateWhatsAppReply` needs a real `messageSid`/`from` to match against. Look those up via
  `getThread(requestId)` (also in `tests/helpers/whatsapp.ts`, `GET
  /admin/whatsapp/conversations/:id`) — the admin UI's thread page never renders
  `twilioMessageSid`/`metadata` in the DOM, so this direct API read is the only way to get them.
- To trigger a follow-up message in the first place (without waiting on the cron/ladder-step
  guards), use `forceFollowUpViaApi(requestId, ruleName)` — the API equivalent of the admin UI's
  "Forzar seguimiento ahora" button (`POST /admin/whatsapp/conversations/:id/trigger-followup`).
- `review-moderation.spec.ts` and `whatsapp-followup.spec.ts` need the target `specialist-be`
  running with `WHATSAPP_PROVIDER=local` — not for the reply-simulation step above (that's always
  the real webhook, provider-agnostic), but because the **outbound** send `trigger-followup`
  triggers fails synchronously under a real provider with no Twilio credentials configured
  ("Twilio client is not initialized"), and a failed send never stores the fields the reply
  simulation needs to match against.
- `tests/helpers/fast-forward-request.ts` drives a Request from `SENT` to `FINISHED` purely via the
  API for `review-moderation.spec.ts`'s setup step, built on top of the same two helpers above
  (force each follow-up rule via the API, reply via the real webhook) — reuse it rather than
  re-implementing a status-fast-forward in a new spec.

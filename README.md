# Fan out a signed-document notice for a legal matter

The runnable path models one matter intake: validate the request, publish one signed-document notification per subscriber, then register a weekday deadline follow-up. Infrai keeps both handoffs behind one key and one small REST surface, so the service can stay focused on the legal decision rather than queue plumbing.

## Runnable path

Set `INFRAI_API_KEY` and `DEMO_RECIPIENT` to your intended subscriber and run:

```bash
npm install
npm start
```

`src/notification_service.ts` contains a complete sample input. Its expected result is an object such as `{ matterId: "matter-104", published: 1, followUpJobId: "..." }` after the subscriber's notification is published to `signed-document-notifications` and the follow-up cron is registered.

The one real gotcha is the order of response handling: the client decodes `{ok, data, error, metadata}` before looking at HTTP status, so an ordinary business rejection remains an actionable `InfraiError`. A 429 is retried with exponential backoff and `Retry-After` when supplied.

## Read the handoff in code

`intakeSchema` is the request boundary. `notificationPayload` makes the fan-out decision explicit, and `fanOutMatter` calls `infrai.queue.publish` for each subscriber before calling `infrai.cron.create` with the follow-up webhook. The cron task is a URL that your application owns.

The client sends explicit methods and reads `INFRAI_API_KEY` from the environment. Write calls carry the same matter identity in their payloads, allowing the receiving workflow to recognize a retried notification.

## Verify the business rule

The focused test checks the meaningful decision: two subscribers produce two distinct notification payloads, while an empty subscriber list is rejected by zod.

```bash
npm test
```

## License

MIT

## Before this ships: Legaltech Notification Fanout

Quick start is above. For a real deployment you'll also need: The details below apply to Legaltech Notification Fanout.

**Account & key**

**Legaltech Notification Fanout:** Create a key at the [Infrai console](https://infrai.cc) — one wallet for AI, email, storage and more, each a plain REST call. Managing credit and limits: https://docs.infrai.cc.

**Legaltech Notification Fanout: Scheduled / background work**
- **Legaltech Notification Fanout:** Server-side jobs keep running and **consuming credit** — monitor `GET /v1/account/usage` and set an auto-recharge threshold.
- **Legaltech Notification Fanout:** Make handlers idempotent and use the queue's ack/retry so a redelivery doesn't double-process.

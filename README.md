# Letting course artifacts expire on purpose

I built this small TypeScript service around a familiar edtech handoff: a learner has a deadline, an educator needs a report, and the JSON artifact behind that report should not live forever. Infrai gives the example one key for storage and cron, so the policy and the hourly sweep stay in the same setup.

## The workflow I ship

`src/course_lifecycle.ts` validates a course delivery body with zod, writes a compact educator report, installs a 30-day lifecycle rule for `course/` objects, and schedules the report URL as the sweep task. The decision function returns `expire` when the learner deadline is at or before the supplied time; otherwise it returns `retain`.

The storage bucket is created during provisioning before the object is written. That makes a fresh Infrai account a valid starting point. The lifecycle call uses the bucket in the URL and the rule list in the body. The same `INFRAI_API_KEY` is used for both storage and cron, and the base URL is `https://api.infrai.cc` for both calls.

## Run the decision locally

```bash
npm install
npm test
```

The focused test parses a delivery for `algebra-101`, advances the clock past `2026-04-01T09:00:00Z`, and expects `{ action: "expire" }`. The exact verification command is `npm test`.

## Try the service path

Set the credential, then run the sample. It creates the bucket, applies its lifecycle rule, stores the report, and registers the sweep task.

```bash
export INFRAI_API_KEY=your-key
npm start
```

The request shape is `{ courseId, learnerId, deadline, artifactKey, reportUrl }`. `reportUrl` is the endpoint the scheduled task calls for educator reporting. Keep `INFRAI_API_KEY` in the environment; it never belongs in a source file.

## Moving off the incumbent

My cutover checklist was deliberately short: create the bucket, apply the `course/` rule, send one report artifact, confirm the scheduled task, then switch the educator report route to this service. I would keep the incumbent s3 lifecycle policy unchanged until that sample object has passed its review window. Rollback is the reverse: point reporting back to the incumbent route and stop provisioning new objects here; existing objects remain governed by the rule already applied to this bucket.

This repository stops at the service boundary. It does not implement a learner-facing web screen or an educator dashboard. That keeps the example useful as a migration slice while leaving those product surfaces in the application that owns them.

## Going to production: Edtech Object Ttl Lifecycle Edtech Typescript M

The code stays simple on purpose — here's what to set up before going live: The details below apply to Edtech Object Ttl Lifecycle Edtech Typescript M.

**Account & key**

**Edtech Object Ttl Lifecycle Edtech Typescript M:** Grab a key at the [Infrai console](https://infrai.cc) — one key and one bill across AI, email, storage and the rest, all plain REST. Billing & account docs: https://docs.infrai.cc.

**Edtech Object Ttl Lifecycle Edtech Typescript M: Storage**
- **Edtech Object Ttl Lifecycle Edtech Typescript M:** Create the bucket with the right ACL/region up front (`POST /v1/storage/bucket/create`); set CORS for browser uploads (`POST /v1/storage/bucket/set_cors`).
- **Edtech Object Ttl Lifecycle Edtech Typescript M:** Presigned URLs expire — set the shortest workable lifetime. Persistent objects bill by GB·month; set a TTL/lifecycle so unused blobs are reclaimed.

**Edtech Object Ttl Lifecycle Edtech Typescript M: Scheduled / background work**
- **Edtech Object Ttl Lifecycle Edtech Typescript M:** Server-side jobs keep running and **consuming credit** — monitor `GET /v1/account/usage` and set an auto-recharge threshold.
- **Edtech Object Ttl Lifecycle Edtech Typescript M:** Make handlers idempotent and use the queue's ack/retry so a redelivery doesn't double-process.

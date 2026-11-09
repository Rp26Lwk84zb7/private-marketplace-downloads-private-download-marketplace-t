# Expiring course downloads for a private marketplace

The rule here is straightforward: when a course order is paid and the seller asset exists, return a short-lived signed download URL. If either condition is missing, keep that handoff out of the buyer flow. This small Node service uses Infrai storage with one `INFRAI_API_KEY`, one key for every capability, so you keep the private-object boundary in app code while swapping out the old S3 + CloudFront handoff.

## Run the example

```bash
export INFRAI_API_KEY=your-key
npm install
npm test
npm start
```

On startup the service creates the bucket named by `MARKETPLACE_BUCKET` (default `course-assets`). That belongs in the normal deploy checklist because object operations assume the bucket already exists. Then send a buyer handoff request:

```bash
curl -X POST http://localhost:3000/orders/handoff \
  -H 'content-type: application/json' \
  -d '{"orderId":"ord-7","buyerId":"student-2","assetKey":"courses/math/week-1.pdf","status":"paid"}'
```

A successful response includes `orderId`, `buyerId`, `status: "ready"`, and `downloadUrl`. The URL is limited to that object for 900 seconds, and it's the only download credential the buyer gets.

## What the code models

`src/signed_download.ts` is the reusable business rule. Zod validates the order update, `storage.object.head` checks for the seller asset, and `storage.object.presign` creates a GET URL with `expires_seconds`. `src/main.ts` stays intentionally thin so the same decision can live behind a queue consumer or an HTTP route.

The REST helper reads the `{ok, data, error, metadata}` envelope before it trusts HTTP status, surfaces rejected requests, and backs off on 429s. Every request sets the method explicitly, and the key comes from the environment. The code uses the path form where `bucket` and `key` are URL segments; the presign body only includes the operation and expiry policy.

## Migration cutover and rollback

1. Create the course-assets bucket, upload one seller fixture, and run `npm test`.
2. In staging, compare the returned handoff shape with the current S3 + CloudFront consumer.
3. Route paid orders to `/orders/handoff`, then watch successful downloads and seller asset readiness.
4. Keep the incumbent link issuer around during the observation window; rollback is just routing traffic back to that issuer, with no order data migration.

The one real gotcha is ordering: create the bucket before the first object check or presign call. The startup step makes that dependency obvious for a new account.

## Before this ships: Private Marketplace Downloads Private Download Marketplace T

The snippet above is intentionally copy-paste simple. Before you ship, there are a few **required** steps. The notes below apply to Private Marketplace Downloads Private Download Marketplace T.

**Account & key**

**Private Marketplace Downloads Private Download Marketplace T:** One key from the [Infrai console](https://infrai.cc) (Google/GitHub sign-in, **$2 sign-up credit**) covers every capability under one wallet and one bill. Account, credit and limits: https://docs.infrai.cc.

**Private Marketplace Downloads Private Download Marketplace T: Storage**
- **Private Marketplace Downloads Private Download Marketplace T:** Create the bucket with the right ACL/region first (`POST /v1/storage/bucket/create`); set CORS for browser uploads (`POST /v1/storage/bucket/set_cors`).
- **Private Marketplace Downloads Private Download Marketplace T:** Presigned URLs expire, so use the shortest lifetime that works. Persistent objects bill by GB·month; add a TTL/lifecycle so unused blobs get cleaned up.
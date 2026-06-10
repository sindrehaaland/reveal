# CEO Dashboard — Debug Context

## What this is

A Next.js app deployed on Vercel that displays a CEO dashboard. It fetches data from an external source on a nightly schedule, caches it in Vercel Blob, and serves it via API routes.

## URLs

- **Production domain**: `ceo-dashboard-red-ten.vercel.app`
- **Preview URL**: `ceo-dashboard-l7pm28to8-sindre-7665s-projects.vercel.app`
- **Vercel project**: `ceo-dashboard` under team `sindre-7665s-projects`

## The problem

Nightly cron runs are silently failing — the Blob data is not being updated. The cron has no logs in the Vercel dashboard, which means the API route is never reached.

## Root cause (diagnosed)

The middleware enforces **HTTP Basic Auth** on ALL routes, including `/api/*`.

Evidence: `curl -I https://ceo-dashboard-red-ten.vercel.app` returns:
```
HTTP/2 401
www-authenticate: Basic realm="CEO Dashboard"
```

Vercel Cron Jobs call the invalidate/update endpoint with:
```
Authorization: Bearer <CRON_SECRET>
```

The middleware does **not** have an exception for this header, so it rejects the cron request with 401 before it ever reaches the API route handler. This is why there are no logs — the function never executes.

## The fix

In `middleware.ts`, add an early-exit check for the Vercel cron secret **before** applying Basic Auth:

```typescript
export function middleware(request: NextRequest) {
  // Allow Vercel Cron Jobs through before Basic Auth check
  const authHeader = request.headers.get('authorization');
  if (authHeader === `Bearer ${process.env.CRON_SECRET}`) {
    return NextResponse.next();
  }

  // ... existing Basic Auth logic below ...
}
```

Also verify the cron route handler itself validates the secret:
```typescript
// In the API route (e.g. /api/cron/update or /api/invalidate)
if (req.headers.get('authorization') !== `Bearer ${process.env.CRON_SECRET}`) {
  return new Response('Unauthorized', { status: 401 });
}
```

## What to check in the source code

1. **`middleware.ts`** — Does it have a bypass for `Authorization: Bearer ...` before the Basic Auth check? This is the bug.
2. **`vercel.json`** — What path does the cron job call? (e.g. `/api/cron/update`)
3. **The cron API route** — Does it validate `CRON_SECRET`? Does it call the external data source and write to Vercel Blob?
4. **Environment variables** — Is `CRON_SECRET` set in the Vercel project settings?

## Architecture (assumed)

```
Vercel Cron (nightly)
  → POST /api/invalidate (or /api/cron/update)
      → fetch external data source (Chargebee / internal API)
      → write to Vercel Blob
  
Browser
  → GET /api/dashboard
      → read from Vercel Blob
      → return JSON
```

## Branch

All changes should go to: `claude/ceo-dashboard-vercel-access-v5XEC` on `sindrehaaland/reveal`

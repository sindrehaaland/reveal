# CEO Dashboard — Crash Investigation Report

**Date:** 2026-06-15  
**Reported:** Dashboard loads briefly then crashes (client-side)

---

## What we know

### The crash is client-side, not server-side

The Vercel runtime logs show the server returning **HTTP 200** for both `/` and `/api/dashboard` — the app loads and data is fetched successfully. The crash happens in the browser when React tries to render the data. No server errors in the logs.

### Timeline

| Time (UTC) | Event |
|---|---|
| ~07:30 | Latest deployment (`dpl_6jq1o295miQpH2k8pePueiTr4vXb`) went live |
| 07:40:31 | GET `/` → 304 (user accessed dashboard) |
| 07:40:33 | GET `/api/dashboard` → 200 (data fetched) |
| 07:40:36 | GET `/` → 200 (user refreshed) |
| 07:40:36 | GET `/api/dashboard` → 200 (data fetched again) |
| ~07:41 | User reports crash |

### What changed

The latest deployment (commit: `09e4d4274ec8a9cd01985e8807f9544075682732`) was a **cron fix** — it modified `middleware.ts` to allow Vercel Cron Jobs through Basic Auth. The commit message: `"Fix: allow Vercel Cron/CCR requests through middleware Basic Auth"`.

The previous working deployment was `dpl_E6hkZ6CmxoFRL2R84hntMmn6riq7`.

---

## Most likely root cause

The cron fix deployment likely **also changed the data structure** written to Vercel Blob (or how `/api/dashboard` formats its response). The Blob still contains data in the **old format**, but the updated frontend component expects **new fields**. React crashes with something like:

```
TypeError: Cannot read properties of undefined (reading 'someField')
```

This is a classic schema mismatch between cached blob data and updated frontend expectations.

---

## To confirm the exact cause

Open the browser, go to the dashboard, open **DevTools → Console (F12)**, reload the page, and paste the red error. It will show exactly which field is `null` or `undefined`.

---

## Options to fix

### Option 1 — Rollback (instant, safe)
Promote the last known good deployment back to production:
- Deployment: `dpl_E6hkZ6CmxoFRL2R84hntMmn6riq7`
- Caveat: loses the cron fix (nightly runs will go back to being blocked)

### Option 2 — Trigger data refresh (fixes without rollback)
Call `/api/invalidate` with the cron secret to repopulate the Blob with fresh data in the format the new frontend expects:
```
curl -X POST https://ceo-dashboard-red-ten.vercel.app/api/invalidate \
  -H "Authorization: Bearer <CRON_SECRET>"
```
If the data structure mismatch was the cause, this would fix it immediately.

### Option 3 — Fix the frontend component
Add null-safe access in the component so it handles missing/mismatched fields gracefully instead of crashing. Requires the source code.

---

## What's needed to proceed

- **Browser console error** → confirms exact crash location, enables targeted fix
- **Source code** from whoever did the cron fix → to compare data shape before/after
- **OR** just the `CRON_SECRET` env var → to try Option 2 first (least invasive)

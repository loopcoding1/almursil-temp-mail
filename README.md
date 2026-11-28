# Almursil — Temporary Email

Free temporary email on **almursil.com**. Get an instant disposable address,
receive verification codes, no signup. Receive-only.

- Site: `https://almursil.com` (once deployed)
- Brand: Almursil / المرسل
- Stack: a single static `index.html` — vanilla HTML/CSS/JS, no build step,
  no framework, no Tailwind CDN. Google Fonts with a system-font fallback.

## How receiving works

Mail is **not** stored on this site. It is received by Cloudflare:

1. `almursil.com` MX records point to Cloudflare Email Routing
   (`route1/2/3.mx.cloudflare.net`).
2. A catch-all rule `*@almursil.com` forwards every message to the
   Cloudflare Worker `almursil-inbox`.
3. The Worker extracts the first 6-digit code, stores one JSON record per
   address in KV (`msg:<address>`, 2-hour TTL), and serves it read-only at:

```
GET https://almursil-inbox.elkhabazzakaria1.workers.dev/api/messages?email=<address>
```

The page polls that endpoint every 10 seconds (when auto-refresh is on),
plus on load and on manual Refresh.

## Honest limitations — read before promising anything

The Worker stores **only the latest message per address**:

- Only the newest message is kept — a new message replaces the previous one.
- Only the **first 6-digit code** in the message is extracted — even if the
  latest message is not an OTP at all (verified live 2026-11-28: a Meta
  notification overwrote a real OTP and its first 6-digit number was shown
  as the "code"). Copy a code the moment it arrives.
- Only a **1,500-character plain-text snippet** is stored.
- **No message list, no attachments, no sending, no replies.**

The UI says this plainly. The "Codes seen on this device" list is only
localStorage in the visitor's own browser — it is not a server inbox.

Privacy: anyone who knows (or guesses) an address can read its latest
message within 2 hours. Never use a temporary address for banking, money,
or an account you want to keep.

## Check an inbox with curl

```bash
# No mail yet (fresh address)
curl "https://almursil-inbox.elkhabazzakaria1.workers.dev/api/messages?email=muse-test-28112211%40almursil.com"
# {"found":false,"code":null}

# A real delivered message (2-hour TTL — will expire, and a newer message
# replaces it; do NOT expect this exact code later)
curl "https://almursil-inbox.elkhabazzakaria1.workers.dev/api/messages?email=muse839jzwrn5abiqx2%40almursil.com"
# at 23:08 UTC: {"found":true,...,"from":"security@account.meta.com","subject":"Confirm your email for your new Meta account","code":"189342",...}
# at 23:26 UTC the SAME address returned a different, later message instead:
# {"found":true,...,"from":"notification@email.meta.com","subject":"Important information about your Meta Account","code":"141823","timestamp":"2026-11-28T23:14:27.828Z"}
# That proves the latest-only rule live: the 23:14 notification overwrote the
# 23:08 OTP, and "code" is just the first 6-digit number in that mail — it is
# NOT necessarily an OTP. Users must copy a code as soon as it arrives.
```

Note: a plain Python `urllib` request gets HTTP 403 from the Worker;
curl, or a browser `fetch()`, works. The page uses plain `fetch()`.

## Run locally

```bash
cd almursil-temp-mail
python3 -m http.server 8137
# open http://localhost:8137/
```

## Deploy (Vercel, static — no env vars)

1. Push this folder to a GitHub repo.
2. In Vercel: **Add New → Project → import the repo**.
   Framework Preset: **Other**. Build Command: *(empty)*.
   Output Directory: `.` (the repo root / this folder).
3. `vercel.json` in this folder already declares a static site with no
   functions — nothing else is needed, and no environment variables.
4. Point `almursil.com` at the Vercel deployment (Vercel dashboard →
   Domains → add `almursil.com` and `www.almursil.com`, follow its DNS
   instructions). **Do not change the MX records** — mail must keep
   flowing to Cloudflare Email Routing, not to Vercel.

## Files

- `index.html` — the whole site (inline CSS + JS)
- `vercel.json` — static-site config
- `.gitignore` — ignores `node_modules/` etc. (there are none)
- `README.md` — this file

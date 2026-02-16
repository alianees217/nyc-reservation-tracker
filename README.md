# NYC Reservation Drop Tracker — Quiet Luxury PWA (SMS)

Private, mobile-first PWA for you + your circle.

## What it does
- Stores restaurants (platform + booking window + drop time + booking link)
- Create watches (date/time/party size)
- Sends **SMS** at drop time (Twilio) with a “Book now” link
- Installable on iPhone (Safari → Share → Add to Home Screen)

---

## 1) Supabase setup
1. Create a new project in Supabase.
2. SQL Editor → run `supabase/schema.sql`.
3. Authentication → enable Email (magic links).
4. Project Settings → API → copy:
   - Project URL
   - anon public key
   - service role key (server-only)

---

## 2) Deploy to Vercel
Upload to GitHub, then Vercel: New Project → Import repo → Deploy

### Environment Variables (Vercel → Settings → Env Vars)
**Required**
- NEXT_PUBLIC_SUPABASE_URL
- NEXT_PUBLIC_SUPABASE_ANON_KEY
- SUPABASE_SERVICE_ROLE_KEY
- CRON_SECRET (any random string)

**Twilio**
- TWILIO_ACCOUNT_SID
- TWILIO_AUTH_TOKEN
- TWILIO_PHONE_NUMBER  (E.164 like +12125551234)

---

## 3) Turn on the Cron
Vercel → Project → Settings → Cron Jobs
- Path: `/api/cron?secret=YOUR_CRON_SECRET`
- Schedule: `*/1 * * * *`

---

## 4) Use it on iPhone
Open your Vercel URL in Safari → Share → Add to Home Screen

---

## Notes
- V1 sends SMS *at drop time* (fast + reliable).
- True auto-booking is usually blocked by platforms; a user-controlled browser extension is the next step if you ever want it.

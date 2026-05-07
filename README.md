# Run Richmond — Strava Training Tracker

A mobile-first PWA that connects to your Strava account and overlays your real running data on a structured half-marathon training plan. Built as a personal coaching dashboard — track pace trends, HR zones, readiness scores, and log every run directly from your Strava feed.

![App screenshot placeholder](https://placehold.co/600x400/0a0a0a/e8ff47?text=Run+Richmond)

---

## Features

- **Today view** — shows your scheduled workout, physiological readiness score, and your latest Strava activity
- **Week view** — full 7-day breakdown with completed run stats overlaid on the plan
- **Full Schedule** — colour-coded 27-week training plan grid
- **Progress chart** — pace + HR trend lines across your last 3 months of Strava runs
- **Strength Plan** — 3-day/week gym programme with exercise coaching tips
- **HR Zones** — Karvonen formula zones based on your personal MHR/RHR
- **Strava OAuth** — connects securely via your own Strava API credentials, no shared keys

---

## Tech Stack

- Vanilla HTML/CSS/JS — no build step, no framework
- [Chart.js](https://www.chartjs.org/) for the progress chart
- Vercel Serverless Functions (`/api/strava.js`) as a thin proxy for Strava OAuth
- Strava API v3

---

## Setup Guide

### Step 1 — Fork or clone this repo

```bash
git clone https://github.com/YOUR_USERNAME/run-richmond.git
cd run-richmond
```

### Step 2 — Create a Strava API Application

1. Go to [strava.com/settings/api](https://www.strava.com/settings/api) and log in
2. Click **Create & Manage Your App**
3. Fill in the form:
   - **Application Name:** anything (e.g. "My Run Tracker")
   - **Category:** Training
   - **Website:** your Vercel URL (you can update this after deploying — use `http://localhost` for now)
   - **Authorization Callback Domain:** your Vercel domain (e.g. `run-richmond.vercel.app`) — again, update after deploy
4. Click **Save** and note down your:
   - **Client ID** (a number, e.g. `12345`)
   - **Client Secret** (a long string)

### Step 3 — Deploy to Vercel

1. Push your repo to GitHub (if you haven't already)
2. Go to [vercel.com](https://vercel.com) and click **Add New Project**
3. Import your GitHub repo
4. In the **Environment Variables** section, add:

   | Key | Value |
   |-----|-------|
   | `STRAVA_CLIENT_ID` | your Client ID from Step 2 |
   | `STRAVA_CLIENT_SECRET` | your Client Secret from Step 2 |

5. Click **Deploy** — Vercel will give you a URL like `https://run-richmond-abc123.vercel.app`

### Step 4 — Update your Strava App callback URL

1. Go back to [strava.com/settings/api](https://www.strava.com/settings/api)
2. Edit your app and set:
   - **Website:** `https://your-vercel-url.vercel.app`
   - **Authorization Callback Domain:** `your-vercel-url.vercel.app` (no `https://`, no trailing slash)
3. Save

### Step 5 — Connect Strava in the app

1. Open your deployed app URL in a browser
2. Tap the **Strava** tab in the nav bar
3. Tap **Connect with Strava**
4. A prompt will ask for your **Strava Client ID** — enter the number from Step 2
   - This is saved in your browser's localStorage, so you only need to do it once
5. You'll be redirected to Strava's OAuth page — click **Authorize**
6. You'll be sent back to the app and your last 3 months of activities will load automatically

---

## Customising the Training Plan

The plan is hardcoded in `index.html` as the `PLAN` array near the top of the `<script>` block. Each entry looks like:

```js
{
  "date": "2026-05-04",
  "week": 1,
  "block": "RECOVERY",
  "dayName": "Monday",
  "type": "EASY",          // EASY | TEMPO | INTERVALS | LONG | STRENGTH | RECOVERY | REST
  "desc": "Easy Run — 30 min, conversational",
  "pace": "11:36–12:35/mi",
  "hr": "Z2: 123–144",
  "dist": "3 mi"
}
```

To adapt to your own race and schedule:
- Update `const RACE_DATE = new Date('2026-11-14');` to your race date
- Replace the `PLAN` array entries with your own dates and workouts
- Update the app title, topbar logo, and countdown label in the HTML if desired

---

## HR Zones

Zones are calculated using the **Karvonen formula** based on:
- **Max HR (MHR):** 206
- **Resting HR (RHR):** 63

To use your own numbers, find `renderZones()` in `index.html` and update the hardcoded zone values, and find `getZoneRange()` to adjust the bpm ranges shown on workout cards.

---

## File Structure

```
/
├── index.html          # Entire frontend — all views, logic, styles
├── api/
│   └── strava.js       # Vercel serverless function — Strava OAuth proxy
├── manifest.json       # PWA manifest (installable on iOS/Android home screen)
├── icon-192.png        # App icon (replace with your own)
└── icon-512.png        # App icon large (replace with your own)
```

---

## Installing as a PWA (optional)

On iPhone: open the app in Safari → tap the Share button → **Add to Home Screen**

On Android: open in Chrome → tap the three-dot menu → **Add to Home Screen**

---

## Troubleshooting

**"Connection Error" when refreshing activities**
- Check that your Vercel environment variables are set correctly (Client ID and Secret)
- Make sure the Authorization Callback Domain in your Strava app settings exactly matches your Vercel domain (no `https://`, no `/`)

**Activities not loading / stuck on "Loading page 1"**
- Your Strava token may have expired — tap **Disconnect Strava** then reconnect
- Make sure your Strava app has the `activity:read_all` scope (re-authorize if needed)

**Only seeing recent activities, not 3 months back**
- The app fetches up to 100 activities per page going back 90 days — if you've run more than 100 times in 90 days it pages automatically
- Make sure your `/api/strava.js` is using the version that forwards `per_page`, `page`, and `after` query params (see `strava.js` in this repo)

**LOG RUN button doesn't log the run**
- The button matches the Strava activity date to a date in your `PLAN` array — if the date isn't in the plan, nothing is logged
- Check the date format: Strava uses `start_date_local` which must match a `"date"` field in PLAN as `YYYY-MM-DD`

---

## License

MIT — use it, fork it, adapt it for your own race.

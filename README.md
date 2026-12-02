# Ugrow outreach dashboard

A one-page dashboard for the Ugrow cold email test. It shows every lead's status (emailed, follow-up, replied, booked, not interested, bounced), live from the Google Sheet through a Make webhook.

- `index.html`: the website. Set `API_URL` at the top to the Make "Dashboard API" webhook URL.
- `MAKE_SETUP.md`: how to build the Make scenarios (send, replies, bookings, dashboard API).

The page asks for an access key. The key is checked inside Make, so lead data is never stored in this repo.

## Go live on GitHub Pages
1. Create a repo `ugrow-dashboard` on the `bhatejaparteek-ui` account and upload `index.html`.
2. Settings → Pages → Source: **Deploy from a branch**, branch **main**, folder **/ (root)**.
3. After a minute it is live at `https://bhatejaparteek-ui.github.io/ugrow-dashboard/`.

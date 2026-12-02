# Ugrow: Make.com setup (one Make account, all 4 inboxes)

| Scenario | What it does | Plan |
|---|---|---|
| **1. Ugrow Webhook** | Cal.com bookings go into the sheet, and the website dashboard gets its data | Free, now |
| **2. Ugrow Send** | Sends Email 1, the follow-up and the final email from all 4 Gmail inboxes | Free, now |
| **3–6. Replies P1 / P2 / M1 / M2** | Reads replies and marks them in the sheet | After you buy Core (the free plan allows only 2 active scenarios) |

The email text comes from the sheet (`Templates` tab → `Subject` and `Body` columns), so Make only sends what the sheet says.

---

## Before you start (once)

1. Upload `Ugrow_Leads_Simple.xlsx` to Google Drive, then **Open with Google Sheets** and **File → Save as Google Sheets**.
2. **File → Settings**: Time zone **(GMT+05:30) Kolkata**, Calculation **On change and every minute**.
3. **Templates** tab: fill every `[bracket]` (Instagram handle, website). Keep the Dubai line only if it is true.
4. **Leads** tab: paste the 1,300 leads (Name, Email, Company, Website) from row 2. Fill **Sender** with P1 / P2 / M1 / M2, split evenly. Delete the example row.
5. In Make, open **Connections** and add:
   - **Google Sheets**: the Google account that owns the sheet
   - **Gmail ×4**: name them `P1`, `P2`, `M1`, `M2`, each logged in with that inbox

---

## Scenario 1: "Ugrow Webhook" (Cal.com + dashboard)

Use the webhook that is already connected to Cal.com:
`https://hook.eu1.make.com/6h31t55p93e6ucdgungdwlaoq34kfj7i`

```
Webhook ─ Router ─┬─ Route 1 "Booking"   → Sheets Search Rows → Sheets Update a Row
                  └─ Route 2 "Dashboard" → Sheets Get Range Values → Array aggregator → JSON → Webhook response
```

**Module 1: Webhooks → Custom webhook.** Pick the existing webhook (the Cal.com one).

**Module 2: Router.**

### Route 1: Booking
Filter on the route line: **triggerEvent** · *Exists*

- **Google Sheets → Search Rows**
  - Sheet `Leads`, Table contains headers **Yes**
  - Filter: `Email` · *Equal to* · `{{1.payload.attendees[1].email}}`
  - Limit: `1`
- **Google Sheets → Update a Row**
  - Row number: `Row number` from Search Rows
  - **Status**: `{{if(1.triggerEvent = "BOOKING_CANCELLED"; "Replied"; "Booked")}}`
  - **Booked**: `{{if(1.triggerEvent = "BOOKING_CANCELLED"; "CANCELLED"; formatDate(1.payload.startTime; "YYYY-MM-DD HH:mm"; "Asia/Kolkata"))}}`

### Route 2: Dashboard
Filter on the route line: **key** · *Equal to* · `your-secret-key` (your own password for the website)

- **Google Sheets → Get Range Values**
  - Sheet `Leads`, Range **`A2:N1501`**, Table contains headers **No**
- Filter on the next line: column **(B)** · *Exists* (skips empty rows)
- **Flow control → Array aggregator**: Source module = Get Range Values
- **JSON → Transform to JSON**: Object = `Array` from the aggregator
- **Webhooks → Webhook response**
  - Status: `200`
  - Body: `JSON string` from Transform to JSON
  - Custom headers:
    - `Content-Type` = `application/json`
    - `Access-Control-Allow-Origin` = `*`

> **If `key` and `triggerEvent` are missing from the mapping list:** type them in yourself as `{{1.key}}` and `{{1.triggerEvent}}`. Or click the webhook → **Redetermine data structure** → open `https://hook.eu1.make.com/6h31t55p93e6ucdgungdwlaoq34kfj7i?key=test` in your browser once.

**Schedule:** Immediately (as data arrives). Turn it **ON**.

**Test:**
1. Open https://bhatejaparteek-ui.github.io/ugrow-dashboard/ and enter your key. Your leads should appear.
2. Make a test booking on Cal.com with an email from the sheet. That row's Status becomes **Booked**.

---

## Scenario 2: "Ugrow Send" (all 4 inboxes)

```
Sheets Search Rows ─ Router ─┬─ [Sender = P1] → Gmail (P1) → Update a Row
                             ├─ [Sender = P2] → Gmail (P2) → Update a Row
                             ├─ [Sender = M1] → Gmail (M1) → Update a Row
                             └─ [Sender = M2] → Gmail (M2) → Update a Row
```

**Schedule:** At regular intervals, **every 30 minutes**.
Advanced scheduling → add 2 time windows: Mon–Fri **10:00–12:30** and **16:00–19:00**.

**Module 1: Google Sheets → Search Rows**
- Sheet `Leads`, Table contains headers **Yes**
- Filter: `Due` · *Equal to* · `YES`
- Limit: **`4`** (about 1 email per inbox each run, so ~44 emails a day per inbox at most)

**Module 2: Router**, 4 routes. Filter on each: `Sender` · *Equal to* · `P1` (then `P2`, `M1`, `M2`).

**In each route:**

**Gmail → Send an Email** (connection = that inbox)
- To: `{{1.Email}}`
- Subject: `{{1.Subject}}`
- Content: `{{1.Body}}`

**Google Sheets → Update a Row**
- Row number: `{{1.Row number}}`
- **Status**: `{{switch(1.Status; "Email 1 sent"; "Follow-up sent"; "Follow-up sent"; "Final sent"; "Email 1 sent")}}`
- **Email 1**: `{{if(1.Status = "" or 1.Status = "New"; formatDate(now; "YYYY-MM-DD HH:mm"; "Asia/Kolkata"); "")}}`
- **Follow-up**: `{{if(1.Status = "Email 1 sent"; formatDate(now; "YYYY-MM-DD HH:mm"; "Asia/Kolkata"); "")}}`
- **Final**: `{{if(1.Status = "Follow-up sent"; formatDate(now; "YYYY-MM-DD HH:mm"; "Asia/Kolkata"); "")}}`
- **Next send**: `{{switch(1.Status; "Email 1 sent"; formatDate(addDays(now; 4); "YYYY-MM-DD HH:mm"; "Asia/Kolkata"); "Follow-up sent"; ""; formatDate(addDays(now; 3); "YYYY-MM-DD HH:mm"; "Asia/Kolkata"))}}`

Build route 1 fully, then right-click the Gmail and Update modules → **Clone** for the other 3 routes. Change only the filter and the Gmail connection.

How the follow-ups work: after Email 1, `Next send` = +3 days. On that day `Due` becomes YES and the follow-up goes out. Then +4 days for the final email. If a lead's Status is **Replied / Booked / Not interested / Bounced**, `Due` = NO and nothing more is sent.

**Test before turning it ON:**
1. Put 4 rows with your own test emails at the top (Sender P1, P2, M1, M2).
2. Click **Run once**. 4 emails arrive and Status becomes **Email 1 sent**.
3. Change `Next send` on one row to a past time and **Run once** again. The follow-up arrives.

---

## Until you buy Core: replies by hand
When a lead replies, change that row's **Status** in the sheet:
- Interested → `Replied` (and reply from Gmail with the booking link)
- No / stop → `Not interested`
- Bounce email → `Bounced`

## After buying Core: Scenarios 3–6 "Replies P1…M2"
Make one, then clone it 3 times and change the Gmail connection.

- Schedule: every **12 hours**
- **Gmail → Watch Emails**: folder INBOX, max 30
- **Google Sheets → Search Rows**: `Email` = sender's email address · Limit 1
- Filter: `Row number` · *Exists*
- **Router**
  - Route "No": filter Text content contains (case insensitive) `stop`, `unsubscribe`, `not interested` or `remove me` → **Update a Row**: Status `Not interested`, Reply = text
  - Route "Reply" (fallback) → **Update a Row**: Status `Replied`, Reply = text

---

## Credits
- Free plan: **1,000 credits**. Sending costs about 2 per email + 1 per run, so the free credits last roughly the first **400 emails**.
- Everything (all 3 emails to 1,300 leads + replies + dashboard) needs about **9,500 credits a month**, which fits the **Core plan (10,000 credits)**.
- Each dashboard refresh costs ~5 credits, so refresh by hand when you need it.

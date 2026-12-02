# Ugrow outreach: Make.com setup (simple version)

**Flow:** Google Sheet (leads) → Make sends emails from 4 Gmail inboxes → Make reads replies → Cal.com booking updates the sheet → the website shows everything.

---

## 0. What you need

| Thing | Notes |
|---|---|
| Google Sheet | Upload `Ugrow_Leads_Simple.xlsx` to Drive, then **File → Save as Google Sheets**. Set **File → Settings → Time zone = Kolkata** and **Recalculation = On change and every minute**. |
| 4 Gmail connections in Make | One per inbox: P1, P2 (Prateek), M1, M2 (Muskan). |
| 1 Google Sheets connection in Make | The Google account that owns the sheet. |
| Make plan | See the credits table at the end. |

---

## 1. Scenario "Send P1" (make 4 copies: P1, P2, M1, M2)

**Schedule:** At regular intervals, **every 30 minutes**.
Advanced scheduling → **Restrict**: Mon–Fri, **10:00–12:30** and **16:00–19:00**.

**Module 1: Google Sheets → Search Rows**
- Spreadsheet: Ugrow leads · Sheet: `Leads` · Table contains headers: **Yes**
- Filter: `Sender` **equal to** `P1` **AND** `Due` **equal to** `YES`
- Maximum number of returned rows: **3**

**Module 2: Router** with 3 routes.

### Route A: Email 1
Filter: `Status` **does not exist** **OR** `Status` equal to `New`

**Gmail → Send an Email** (connection: inbox P1)
- To: `{{1.Email}}`
- Subject: `{{if(1.Name; 1.Name + ", a"; "A")}} cinematic reel for one of your listings`
- Content: Email 1 text (below)

**Google Sheets → Update a Row**
- Row number: `{{1.__ROW_NUMBER__}}` (shown as "Row number" from module 1)
- `Status` = `Email 1 sent`
- `Email 1` = `{{formatDate(now; "YYYY-MM-DD HH:mm"; "Asia/Kolkata")}}`
- `Next send` = `{{formatDate(addDays(now; 3); "YYYY-MM-DD HH:mm"; "Asia/Kolkata")}}`

### Route B: Follow-up (day 3)
Filter: `Status` equal to `Email 1 sent`

**Gmail → Send an Email**
- Subject: `Re: {{if(1.Name; 1.Name + ", a"; "A")}} cinematic reel for one of your listings`
- Content: Follow-up text

**Update a Row:** `Status` = `Follow-up sent` · `Follow-up` = now (same formula) · `Next send` = `addDays(now; 4)` (same formula)

### Route C: Final (day 7)
Filter: `Status` equal to `Follow-up sent`

**Gmail → Send an Email**, same "Re:" subject, Final text.

**Update a Row:** `Status` = `Final sent` · `Final` = now

> Copies: **Clone** the scenario, change the Search filter (`P2`, `M1`, `M2`) and the Gmail connection in the 3 Gmail modules. For M1 and M2, paste Muskan's texts.

---

## 2. Email texts (P1 / P2 = Prateek)

`{{ifempty(1.Name; "there")}}` puts the name, or "there" if the name is empty.
Fill the [brackets] before sending. Keep the proof line only if it is true.

**Email 1**
```
Hi {{ifempty(1.Name; "there")}},<br><br>I would like to make a high-end cinematic reel for one of your listings.<br><br>The deal: 15 minutes with me on a Google Meet, and you get a 30 second cinematic reel of your listing, ready to post. It is yours to keep, even if we never speak again.<br><br>Why me: we only work with real estate people. [One Dubai agency we work with now gets most of its enquiries from the reels we make.] I grew my own page to 22,000 followers the same way.<br><br>You do not shoot anything. Just share your listing photos, and we will turn them into a personalised cinematic video for your brand.<br><br>Which day this week suits you?<br><br>Prateek Bhateja<br>Founder, Ugrow<br><br>P.S. You can judge our work before replying. Instagram: [your handle]. Everything else is on [your website].<br><br>Reply stop and I will not email again.
```

**Follow-up**
```
Hi {{ifempty(1.Name; "there")}},<br><br>Making this easier: you do not shoot anything. Just share the photos of one listing, and we turn them into a personalised cinematic video for your brand.<br><br>All it takes is 15 minutes on a Google Meet. Should I send you two time slots?<br><br>Prateek
```

**Final**
```
Hi {{ifempty(1.Name; "there")}},<br><br>Last note from me, I do not want to fill your inbox.<br><br>You do not shoot anything: we make the cinematic reel from the photos you already have for the listing. It costs you 15 minutes on a Google Meet.<br><br>If that is useful, reply with the word "reel" and I will take it from there. If the timing is wrong, no problem at all.<br><br>Prateek Bhateja<br>Founder, Ugrow
```

### M1 / M2 = Muskan

**Email 1**
```
Hi {{ifempty(1.Name; "there")}},<br><br>We would like to make a high-end cinematic reel for one of your listings.<br><br>The deal: 15 minutes on a Google Meet with our founder, Prateek, and you get a 30 second cinematic reel of your listing, ready to post. It is yours to keep, even if we never speak again.<br><br>Why us: we only work with real estate people. [One Dubai agency we work with now gets most of its enquiries from the reels we make.] Prateek grew his own page to 22,000 followers the same way.<br><br>You do not shoot anything. Just share your listing photos, and we will turn them into a personalised cinematic video for your brand.<br><br>Which day this week suits you?<br><br>Muskan Nagpal<br>Co-founder, Ugrow<br><br>P.S. You can judge our work before replying. Prateek's Instagram: [his handle]. Everything else is on [your website].<br><br>Reply stop and I will not email again.
```

**Follow-up**
```
Hi {{ifempty(1.Name; "there")}},<br><br>Making this easier: you do not shoot anything. Just share the photos of one listing, and we turn them into a personalised cinematic video for your brand.<br><br>All it takes is 15 minutes on a Google Meet with Prateek. Should I send you two time slots?<br><br>Muskan
```

**Final**
```
Hi {{ifempty(1.Name; "there")}},<br><br>Last note from me, I do not want to fill your inbox.<br><br>You do not shoot anything: we make the cinematic reel from the photos you already have for the listing. It costs you 15 minutes on a Google Meet with Prateek.<br><br>If that is useful, reply with the word "reel" and I will take it from there. If the timing is wrong, no problem at all.<br><br>Muskan Nagpal<br>Co-founder, Ugrow
```

---

## 3. Scenario "Replies P1" (make 4 copies)

**Schedule:** every **12 hours** (start 09:00). Morning and evening, as the brief says.

1. **Gmail → Watch Emails** (inbox P1) · Folder: INBOX · Criteria: All email · Max: 30
2. **Google Sheets → Search Rows** · Filter: `Email` equal to the sender's email address from module 1 · Limit 1
3. **Filter:** "Row number" from module 2 **exists** (so only leads continue)
4. **Router:**
   - **Stop route** · Filter: Text content (case insensitive) contains `stop` **OR** `unsubscribe` **OR** `not interested` **OR** `remove me`
     → **Update a Row:** `Status` = `Not interested`, `Reply` = text content
   - **Reply route** · no filter (set as fallback route)
     → **Update a Row:** `Status` = `Replied`, `Reply` = text content
     → (optional) **Gmail → Send an Email** to Prateek: `🔥 {{2.Name}} replied` with the reply text

Once a lead is `Replied` or `Not interested`, `Due` becomes `NO`, so no more follow-ups go out.

**Bounces:** Gmail delivers "Delivery Status Notification" emails. When you see one, set that lead's Status to `Bounced` by hand. The dashboard warns when bounces pass 3%.

**Booking reply:** for positive replies, answer from Gmail yourself with the booking link (your reply message from the brief).

---

## 4. Scenario "Bookings" (only 1)

You already pointed Cal.com at a Make webhook. Use **that same webhook** as module 1.

Cal.com events to keep: **Booking created, Booking canceled, Booking rescheduled**. Remove all others, because each event costs a credit.

1. **Webhooks → Custom webhook** (the Cal.com one)
2. **Google Sheets → Search Rows** · Filter: `Email` equal to `{{1.payload.attendees[1].email}}` · Limit 1
3. **Update a Row**
   - `Status` = `{{if(1.triggerEvent = "BOOKING_CANCELLED"; "Replied"; "Booked")}}`
   - `Booked` = `{{if(1.triggerEvent = "BOOKING_CANCELLED"; "CANCELLED"; formatDate(1.payload.startTime; "YYYY-MM-DD HH:mm"; "Asia/Kolkata"))}}`

---

## 5. Scenario "Dashboard API" (only 1, feeds the website)

1. **Webhooks → Custom webhook** · name it `Ugrow dashboard` · copy its URL into `index.html` (`API_URL`)
2. **Filter** after module 1: `key` equal to **your secret key** (pick any password, e.g. `ugrow-7Hq2x`)
3. **Google Sheets → Get Range Values** · Sheet `Leads` · Range `A2:N1501` · Table contains headers: **No**
4. **Filter:** column `1` (Email) exists
5. **Flow control → Array aggregator** · Source module: 3
6. **JSON → Transform to JSON** · Object: `array` from module 5
7. **Webhooks → Webhook response**
   - Status `200` · Body: the JSON string from module 6
   - Custom headers: `Content-Type: application/json` and `Access-Control-Allow-Origin: *`

The website opens with that secret key. Without the key, Make sends nothing back, so the leads stay private even though the website is public.

---

## 6. Credits (be honest with the plan)

| What | Credits per month (approx.) |
|---|---|
| Send, 4 inboxes, all 3 emails to 1,300 leads (~3,900 emails × 2 + runs) | ~8,700 |
| Replies, 4 inboxes, twice a day | ~400 |
| Bookings | ~50 |
| Dashboard (~5 per page load) | ~300 |
| **Total** | **~9,500** |

- **Make Core plan (10,000 credits)** in **one** Make account covers everything, with all 10 scenarios in that one account.
- **Free plan (1,000 credits, 2 active scenarios per account):** each inbox account can only run Send + Replies and about 350 emails a month. That covers the first email for all leads, but not the follow-ups. Bookings and the dashboard need a 5th free account.

## 7. Test before 1,300 leads

1. Put 2 rows with your own test emails (Sender P1, Status blank).
2. Run "Send P1" once ("Run once"). The email arrives and Status becomes `Email 1 sent`.
3. Change `Next send` to a past time, then run again. The follow-up arrives.
4. Reply "yes" from the test inbox, then run "Replies P1". Status becomes `Replied`.
5. Book a slot on Cal.com with the test email. Status becomes `Booked`.
6. Open the website and enter the key. You should see all of it.

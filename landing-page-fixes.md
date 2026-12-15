# Landing page fixes needed before relaunching the webinar ads (15 Dec 2026)

Seminar: Ahmedabad, Friday 8 Jan 2027, ₹2,199. Checked live on 15 Dec by reading the pages.
I could not edit them: the Hostinger connector has no websites on it, and I have no WordPress login.

## 1. Webinar page: https://lp.ipcstudiogrowth.in/ipc-1/ (Elementor page 4528)
Decision (15 Dec): the page changes to match the ads. Ads stay as they are.
- Ads say: **45-minute, 50 free seats** (final)
- Page now says: 60-minute, 100 seats (must be changed)

| # | Where | Now | Change to |
|---|---|---|---|
| a | Browser title, top badge, hero, popup, "Session ki details", seat counter, "Entry" box, form button text | "Free 60-Minute Live Session", "60 Minutes", "Sirf 100 Seats", "100 seats bachi hain", "Sirf 100 seats" | "Free 45-Minute Live Session", "45 Minutes", "Sirf 50 Seats", "50 seats bachi hain", "Sirf 50 seats". Search the page for "60" and "100" so none is missed. |
| b | "Is Session Mein Kya Milega", item 02 | "Lucknow ke four-star hotel mein hone wale..." | "Ahmedabad ke four-star hotel mein hone wale..." |
| c | "Problem Kya Hai" paragraph | "Chandigarh, Ludhiana, Mohali, Ambala, Amritsar — poore Ahmedabad mein..." | "Ahmedabad, Surat, Vadodara, Rajkot — poore Gujarat mein..." |
| d | Testimonials | Rahul M., Kanpur (and others outside Gujarat) | Optional: swap for Gujarat names |
| e | Session time | "11 AM · 60 Minutes" (also change to 45 Minutes, see row a) | Real time. Date is filled in by script: today, or tomorrow after 10 AM IST. A Zoom session must really run at that time every day. |

### Double-post fix (causes the blank/duplicate leads)
Two scripts both post the form to Pabbly: the global one (no validation) and the popup one (validates).
1. Add the attribute `data-ipc-skip` to the popup form (`id="ipcupPopupForm"`). The global script then ignores it.
2. In the popup script, inside `showSuccess()`, before the redirect line, add: `if(window.fbq)fbq("track","Lead");` so Meta still gets the Lead event.

## 2. Thank-you page: https://lp.ipcstudiogrowth.in/thankyou-pw/
Now: "Congratulations / Your Payment was Successful!! / Check your email for course access details".
This is wrong for a free sign-up. Change to, for example:
- "You're registered!"
- "Your free seat is confirmed. Join the WhatsApp group below to get the Zoom link and reminders."
Keep the WhatsApp button. If this page is also used for paid sales, make a separate free-webinar thank-you page and point the form to it.

## 3. Direct-sale page: https://lp.ipcstudiogrowth.in/gujarat-2/ (only needed if direct-sale ads restart)
- "8 January 2026" appears about 8 times. Change to **8 January 2027**.
- Remove the "PREVIEW · date, venue, speaker bio and testimonial names are ..." banner.
- Replace "venue to be announced" with the real venue name (page says SG Highway, Ahmedabad).
- Replace the "Sample bio line" placeholders and the sample testimonial names.

## After the edits
Tell me "pages fixed". I will re-read the pages, then relaunch the webinar campaign (ad set 120252361371430412, ₹1,000/day, ads GJ5 + GJ6) and verify it is active.

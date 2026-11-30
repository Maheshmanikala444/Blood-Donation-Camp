# 🩸 BloodConnect – Donation Camp Coordinator

BloodConnect is a single-page web app for organising blood donation camps. Donors can check their eligibility, register, and book a time slot at an upcoming camp. Organisers get a dashboard to track attendance, send reminders, and see how full each camp is.

It is built with plain **HTML, CSS and JavaScript**, with no frameworks, no backend and no installation required.

## Features

- **Camp listings**: upcoming camps with date, location, timings and live "slots left" progress bars.
- **Eligibility checklist**: checks age (18–65), weight (at least 50 kg), the 90-day gap since the last donation, and health confirmations.
- **Donor registration**: name, blood group, phone, email and city. Duplicate phone numbers are rejected, and registration is only allowed after passing the checklist.
- **Appointment booking**: choose a donor, camp and hourly slot (5 donors per slot). Full slots are disabled, and a donor cannot hold two upcoming bookings.
- **Donation history**: completed donations per donor with the next eligible date.
- **Reminders**: appointment reminders with a pre-written message, a "Send SMS" link and a "Mark as sent" button. It also lists donors who are ready to donate again.
- **Organiser dashboard**: totals, no-show rate, camp fill levels, attendance marking (Donated / No-show) and a donor list.
- **Demo data button**: fills the app with sample donors for quick testing.

## How to run

1. Download `index.html` (or `index-working.html`).
2. Double-click it to open in any modern browser.

No server or build step is needed.

## Project structure

```
.
├── index.html     # the whole app (HTML + CSS + JS in one file)
└── README.md
```

## Data storage

All donor and appointment data is saved in the browser's **localStorage** under the key `bloodconnect`. This means:

- Data stays on your device and persists after refreshing.
- Data is **not shared** between browsers or devices.
- Clearing browser data erases it.

The three camps are defined in the `CAMPS` array in the script and can be edited there.

## Tech stack

- HTML5
- CSS3 (responsive layout with Grid and Flexbox)
- Vanilla JavaScript (ES6)
- Browser localStorage

## Limitations

- No real backend or login, so anyone using the page can see and edit all data.
- SMS reminders open the device's SMS app through an `sms:` link and are not sent automatically.
- Eligibility rules are basic guidelines. Final eligibility must be assessed by qualified blood-bank staff.

## Future improvements

- Backend and database for shared, multi-user data
- Organiser login
- Automatic SMS / email reminders
- Camp management (add or edit camps from the UI)

## Author

Your Name – B.Tech CSE, Lovely Professional University

# flyshare-app
Share a cab from Bangalore airport with people on your flight. Working prototype.
# FLYSHARE

Share a cab home from Bangalore airport with people who landed around the same time and are going the same way.

You add your flight and where you're headed. FLYSHARE groups you with other passengers and splits the fare.

> **Status:** working prototype. The screenshots are from the real app, but the passengers, flights, rides and numbers in them are demo data.

<img width="300" height="160" alt="image" src="https://github.com/user-attachments/assets/139615fd-2800-40d8-8167-f1276a5374f2" />

## How it works

1. Add your flight number and destination.
2. Choose your luggage and how long you're happy to wait.
3. See who you'd ride with, and what you'd pay compared with a cab on your own.
4. Confirm, then follow the ride.

| Your match | Your ride |
| --- | --- |
| <img width="300" height="160" alt="image" src="https://github.com/user-attachments/assets/b2c3a435-a9a6-40ed-8844-50e471afb325" /> | <img width="300" height="160" alt="image" src="https://github.com/user-attachments/assets/3a93f6b2-901d-4009-9453-40219131dcf8" /> |

There's also a driver app for accepting rides and tracking earnings, and an admin dashboard for watching over everything.

<img width="300" height="160" alt="image" src="https://github.com/user-attachments/assets/b946ecdb-238a-4bbd-8304-c50e6402da4e" />

## What works so far

- [x] Passenger, driver and admin screens
- [x] Rule-based matching by flight, destination and preference, using demo passengers
- [x] Saving ride requests to a database and viewing them later
- [ ] Matching between real ride requests
- [ ] Secure sign-in
- [ ] Live flight status
- [ ] Real maps and payments

## Architecture

<img width="615" height="482" alt="image" src="https://github.com/user-attachments/assets/5207bffc-9529-449c-bcee-4ebfb469a1ca" />


## Built with

- **Frontend:** React, TypeScript, TanStack Router, Tailwind CSS, Vite
- **Backend:** Node.js, Express, TypeScript
- **Database:** PostgreSQL on Supabase

## Source code

The code is private, so this page is for showing the project. If you'd like a walkthrough, email me at harshipaluru@gmail.com.

© 2026 Harshitha Paluru. All rights reserved.

<picture><source media="(max-width: 680px)" srcset="https://raw.githubusercontent.com/ayushpatel2012/ayushpatel2012/main/assets/river/cover-mobile.svg"><img width="100%" src="./assets/river/cover.svg" alt="Ayush Patel, full-stack developer based in Gandhinagar, Gujarat, India."></picture>

I use **React, Node.js and Django** to build scheduling tools and marketplaces. I’m especially interested in what happens between a click and a confirmation, like keeping a time slot available to exactly one customer when two people book at once.

[Email me](mailto:patelayush9929@gmail.com) &nbsp; / &nbsp; [Explore my work](#selected-work) &nbsp; / &nbsp; [Browse repositories](https://github.com/ayushpatel2012?tab=repositories)

## Tools I use

<picture><source media="(max-width: 680px)" srcset="https://raw.githubusercontent.com/ayushpatel2012/ayushpatel2012/main/assets/river/toolkit-mobile.svg"><img width="100%" src="./assets/river/toolkit.svg" alt="Interface — React, JavaScript, Tailwind CSS and Vite. Server — Node.js, Python, Django and PHP. Data — PostgreSQL, MySQL, MongoDB and Redis. Delivery — Git, Docker, GitHub Actions and Vercel."></picture>

<details>
<summary><strong>Which languages do I use most?</strong></summary>

Python powers my clinic app, JavaScript runs on both sides of Rentflix and Accurate Hair Cut, and I used PHP for Online Home Services.

<picture><source media="(max-width: 680px)" srcset="https://raw.githubusercontent.com/ayushpatel2012/ayushpatel2012/main/assets/river/mix-mobile.svg"><img width="100%" src="./assets/river/mix.svg" alt="Leading languages by repository. Rentflix uses 86.5% JavaScript, ClinicOn CareSync 56.8% Python, Accurate Hair Cut 98.3% JavaScript and Online Home Services 46.8% PHP."></picture>

<sub>Each bar shows the leading language’s share of code bytes in a public repository, measured by GitHub in December 2026.</sub>

</details>

## Selected work

<a href="https://github.com/ayushpatel2012/ClinicOn-CareSync#readme"><picture><source media="(max-width: 680px)" srcset="https://raw.githubusercontent.com/ayushpatel2012/ayushpatel2012/main/assets/river/clinic-mobile.svg"><img width="100%" src="./assets/river/clinic.svg" alt="ClinicOn CareSync, a Django and PostgreSQL app. Open project details. The preview shows the public doctor search page."></picture></a>

Patients can compare consultation fees and available times before they sign in. I built separate views for receptionists and doctors so each can follow the same visit from check-in to consultation.

**[Find a doctor](https://clinicon-caresync.onrender.com/)** &nbsp; / &nbsp; [Project details](https://github.com/ayushpatel2012/ClinicOn-CareSync#readme)

<details>
<summary>How I keep the calendar and booking form in sync</summary>

The booking form checks the requested time against the doctor’s schedule. I wrote tests that compare the calendar with accepted bookings, reject unlisted times and prevent a stale request from overwriting a completed visit.

[Read the clinic workflow tests](https://github.com/ayushpatel2012/ClinicOn-CareSync/blob/main/apps/api/tests/test_clinic_workflows.py)

</details>

<br>

<a href="https://github.com/ayushpatel2012/rentflix#readme"><picture><source media="(max-width: 680px)" srcset="https://raw.githubusercontent.com/ayushpatel2012/ayushpatel2012/main/assets/river/rental-mobile.svg"><img width="100%" src="./assets/river/rental.svg" alt="Rentflix, a rental marketplace built with React, Express and TiDB. Open project details."></picture></a>

Renters can filter homes and shops by location and budget, save a shortlist and request a visit. Owners manage prices and availability from their own dashboard.

**[Browse rentals](https://rentflix-rho.vercel.app/)** &nbsp; / &nbsp; [Project details](https://github.com/ayushpatel2012/rentflix#readme)

<details>
<summary>How I separate renter, owner and admin access</summary>

The API checks who is making each request. My tests cover cases where a renter tries to use an owner action, a user switches roles or an administrator restores an archived account.

[Read the marketplace tests](https://github.com/ayushpatel2012/rentflix/blob/main/browser-backend/tests/workflows.test.js)

</details>

<br>

<a href="https://github.com/ayushpatel2012/accurate-hair-cut#readme"><picture><source media="(max-width: 680px)" srcset="https://raw.githubusercontent.com/ayushpatel2012/ayushpatel2012/main/assets/river/salon-mobile.svg"><img width="100%" src="./assets/river/salon.svg" alt="Accurate Hair Cut, a booking system built with React, Node.js and MongoDB. Open project details."></picture></a>

Online appointments and walk-ins share one schedule. I built a booking flow that checks a barber’s availability for the full service, including any extras the customer adds at the desk.

**[View salon services](https://accurate-hair-cut.vercel.app/)** &nbsp; / &nbsp; [Project details](https://github.com/ayushpatel2012/accurate-hair-cut#readme)

<details>
<summary>How I prevent overlapping bookings</summary>

If the next appointment starts at 10:30, a 15-minute haircut fits at 10:15. Adding a ten-minute beard trim would run into the next customer’s time.

I split each service into five-minute blocks. A unique MongoDB index lets only one reservation hold each block for a given barber and date. If two customers compete for a block, the API returns a conflict so the second customer can choose another time.

[See the database constraint](https://github.com/ayushpatel2012/accurate-hair-cut/blob/main/backend/src/models/SlotLock.js) &nbsp; / &nbsp; [Read the walk-in tests](https://github.com/ayushpatel2012/accurate-hair-cut/blob/main/backend/test/barber_walkin_advance_booking.test.js)

</details>

**[Online Home Services](https://github.com/ayushpatel2012/online-home-services#readme)** is my PHP and MySQL project for booking home visits. Providers can manage orders, and customers can download invoices once the work is complete.

## Get in touch

For full-stack roles, collaborations or questions about my code, email me at **[patelayush9929@gmail.com](mailto:patelayush9929@gmail.com)**.

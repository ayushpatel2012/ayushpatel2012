<picture><source media="(max-width: 680px)" srcset="https://raw.githubusercontent.com/ayushpatel2012/ayushpatel2012/main/assets/studio/desk-sm.svg"><img width="100%" src="./assets/studio/desk.svg" alt="Ayush Patel, full-stack developer in Gandhinagar, India. Pixel art of a coding desk at sunset."></picture>

I build web apps for people who manage busy schedules. My work spans patient queues, rental listings and appointments that have to fit around walk-ins.

**[Email me](mailto:patelayush9929@gmail.com)** &nbsp; / &nbsp; [Browse my code](https://github.com/ayushpatel2012?tab=repositories) &nbsp; / &nbsp; [Engineering notes](#engineering-notes)

## Selected work

<a href="https://github.com/ayushpatel2012/ClinicOn-CareSync#readme"><img src="./assets/studio/clinicon.svg" width="32%" alt="ClinicOn CareSync public homepage. Read the project guide."></a> <a href="https://github.com/ayushpatel2012/rentflix#readme"><img src="./assets/studio/rentflix.svg" width="32%" alt="Rentflix rental listings. Read the project guide."></a> <a href="https://github.com/ayushpatel2012/accurate-hair-cut#readme"><img src="./assets/studio/salon.svg" width="32%" alt="Accurate Hair Cut salon homepage. Read the project guide."></a>

**[ClinicOn CareSync](https://github.com/ayushpatel2012/ClinicOn-CareSync#readme)** &nbsp; [Live demo ↗](https://clinicon-caresync.onrender.com/)<br>
Patients choose a doctor and book a visit. Staff follow each patient from check-in through billing.

**[Rentflix](https://github.com/ayushpatel2012/rentflix#readme)** &nbsp; [Live demo ↗](https://rentflix-rho.vercel.app/)<br>
Renters search for homes. Owners manage their listings through a separate dashboard.

**[Accurate Hair Cut](https://github.com/ayushpatel2012/accurate-hair-cut#readme)** &nbsp; [Live demo ↗](https://accurate-hair-cut.vercel.app/)<br>
Barbers can check whether a haircut and beard trim will fit before the next appointment.

## My toolkit

**Interface** &nbsp; React · JavaScript · Tailwind CSS<br>
**Server** &nbsp; Node.js · Python · Django · PHP<br>
**Data** &nbsp; PostgreSQL · MongoDB · MySQL · Redis<br>
**Delivery** &nbsp; Git · Docker · GitHub Actions · Vercel

## Engineering notes

<details>
<summary><strong>How do I prevent two bookings for the same time?</strong></summary>

Two customers try to move their appointments to 10:00 with the same barber. Both saw the slot as available. How do I make sure only one booking goes through?

<picture><source media="(max-width: 680px)" srcset="https://raw.githubusercontent.com/ayushpatel2012/ayushpatel2012/main/assets/engineering/race-sm.svg"><img width="100%" src="./assets/engineering/race.svg" alt="Example from Accurate Hair Cut. Request A claims the slot and receives 200 OK. The MongoDB unique index prevents request B from claiming it again, so the API returns 409 Conflict."></picture>

In **Accurate Hair Cut**, I split each appointment into five-minute blocks. A [unique MongoDB index](https://github.com/ayushpatel2012/accurate-hair-cut/blob/main/backend/src/models/SlotLock.js#L42) lets only one booking hold each block for a given barber and date. If a block is taken, the [rescheduling API](https://github.com/ayushpatel2012/accurate-hair-cut/blob/main/backend/src/controllers/bookingController.js#L1127-L1197) returns `409 Conflict` so the customer can choose another time.

[Read the walk-in scheduling tests](https://github.com/ayushpatel2012/accurate-hair-cut/blob/main/backend/test/barber_walkin_advance_booking.test.js)

</details>

<details>
<summary><strong>What if a patient cancels a visit from an outdated screen?</strong></summary>

Once a consultation is complete, an old browser tab might still offer a cancel button. In ClinicOn, the API checks the current visit status before accepting that change. The completed visit and its invoice stay intact.

[Read the ClinicOn test](https://github.com/ayushpatel2012/ClinicOn-CareSync/blob/main/apps/api/tests/test_clinic_workflows.py#L90-L99)

</details>

<details>
<summary><strong>Can a renter open an owner’s dashboard by changing the URL?</strong></summary>

Rentflix checks permissions on the server. Even if a renter sends a request directly to the owner endpoint, the API responds with `403 Forbidden`.

[Read the Rentflix access tests](https://github.com/ayushpatel2012/rentflix/blob/main/browser-backend/tests/workflows.test.js#L80-L89)

</details>

---

Also built in PHP and MySQL · [Online Home Services](https://github.com/ayushpatel2012/online-home-services#readme) for home visits, order tracking and invoices.

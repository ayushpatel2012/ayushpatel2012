<picture><source media="(max-width: 680px)" srcset="https://raw.githubusercontent.com/ayushpatel2012/ayushpatel2012/main/assets/engineering/identity-sm.svg"><img width="100%" src="./assets/engineering/identity.svg" alt="Ayush Patel · Full-stack developer · @ayushpatel2012"></picture>

I build booking systems and rental marketplaces from Gandhinagar, India. I work across the stack, from the calendar a customer sees to the database rules that keep it accurate.

[Email me](mailto:patelayush9929@gmail.com) · [Live projects](#live-projects) · [All repositories](https://github.com/ayushpatel2012?tab=repositories)

<picture><source media="(max-width: 680px)" srcset="https://raw.githubusercontent.com/ayushpatel2012/ayushpatel2012/main/assets/engineering/stack-sm.svg"><img width="100%" src="./assets/engineering/stack.svg" alt="I work with React, JavaScript, Node.js, Python, Django, MongoDB, PostgreSQL and Docker."></picture>

## Who gets the 10:00 appointment?

Two customers try to move their appointments to 10:00 with the same barber. Both saw an open slot. The database decides which request succeeds.

<picture><source media="(max-width: 680px)" srcset="https://raw.githubusercontent.com/ayushpatel2012/ayushpatel2012/main/assets/engineering/race-sm.svg"><img width="100%" src="./assets/engineering/race.svg" alt="Example from Accurate Hair Cut. Request A claims the slot and receives 200 OK. The MongoDB unique index prevents request B from claiming it again, so the API returns 409 Conflict."></picture>

In **Accurate Hair Cut**, I split each appointment into five-minute blocks. A [unique MongoDB index](https://github.com/ayushpatel2012/accurate-hair-cut/blob/main/backend/src/models/SlotLock.js#L42) lets only one booking hold each block for a given barber and date. If a block is taken, the [rescheduling API](https://github.com/ayushpatel2012/accurate-hair-cut/blob/main/backend/src/controllers/bookingController.js#L1127-L1197) returns `409 Conflict` so the customer can choose another time.

## Live projects

Select a preview to read the project guide or a project name to open the live app.

<a href="https://github.com/ayushpatel2012/ClinicOn-CareSync#readme"><img src="./assets/engineering/clinicon.svg" width="32%" alt="ClinicOn CareSync public homepage. Read the project guide."></a> <a href="https://github.com/ayushpatel2012/rentflix#readme"><img src="./assets/engineering/rentflix.svg" width="32%" alt="Rentflix rental listings. Read the project guide."></a> <a href="https://github.com/ayushpatel2012/accurate-hair-cut#readme"><img src="./assets/engineering/salon.svg" width="32%" alt="Accurate Hair Cut salon homepage. Read the project guide."></a>

**[ClinicOn CareSync](https://clinicon-caresync.onrender.com/)** · Patients book visits online. Clinic staff manage the queue, record consultations and issue invoices. [See how I protect completed visits](https://github.com/ayushpatel2012/ClinicOn-CareSync/blob/main/apps/api/tests/test_clinic_workflows.py#L90-L99).

**[Rentflix](https://rentflix-rho.vercel.app/)** · Renters browse listings while owners manage their inventory. [See how I test access to the owner dashboard](https://github.com/ayushpatel2012/rentflix/blob/main/browser-backend/tests/workflows.test.js#L80-L89).

**[Accurate Hair Cut](https://accurate-hair-cut.vercel.app/)** · Barbers can fit walk-ins between online bookings. [See which services fit before the next appointment](https://github.com/ayushpatel2012/accurate-hair-cut/blob/main/backend/test/barber_walkin_advance_booking.test.js).

<details>
<summary>More work in PHP and MySQL</summary>

I built [Online Home Services](https://github.com/ayushpatel2012/online-home-services#readme) for customers to book home visits and download invoices. Service providers manage orders through their own dashboard.

</details>

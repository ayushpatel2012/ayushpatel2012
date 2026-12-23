<picture><source media="(max-width: 650px)" srcset="https://raw.githubusercontent.com/ayushpatel2012/ayushpatel2012/main/assets/orbit/intro-m.svg"><img width="100%" src="./assets/orbit/intro.svg" alt="Ayush Patel, full-stack developer in Gandhinagar, Gujarat, India. React, Node.js and Django."></picture>

<p align="center"><a href="mailto:patelayush9929@gmail.com"><img alt="Email me" src="./assets/orbit/email.svg" width="110"></a> &nbsp; <a href="#technical-skills"><img alt="Skills" src="./assets/orbit/skills.svg" width="87"></a> &nbsp; <a href="#live-demos"><img alt="Demos" src="./assets/orbit/work.svg" width="96"></a> &nbsp; <a href="https://github.com/ayushpatel2012?tab=repositories"><img alt="Repositories" src="./assets/orbit/repos.svg" width="136"></a></p>

I build web applications for **scheduling, healthcare and property rentals**. I work across the stack, from the React screen where someone picks a time to the database rule that keeps two people from booking it.

## Technical skills

<picture><source media="(max-width: 650px)" srcset="https://raw.githubusercontent.com/ayushpatel2012/ayushpatel2012/main/assets/orbit/stack-m.svg"><img width="100%" src="./assets/orbit/stack.svg" alt="Frontend — React, JavaScript, Tailwind CSS, Vite. Backend — Node.js, Python, Django, PHP. Databases — PostgreSQL, MongoDB, MySQL, Redis. Delivery — Git, Docker, GitHub Actions, Vercel."></picture>

## GitHub overview

I joined GitHub in June 2024. My [public repositories](https://github.com/ayushpatel2012?tab=repositories) span JavaScript, Python and PHP.

<picture><source media="(max-width: 650px)" srcset="https://raw.githubusercontent.com/ayushpatel2012/ayushpatel2012/main/assets/orbit/languages-m.svg"><img width="100%" src="./assets/orbit/languages.svg" alt="Language breakdown by bytes for four public repositories. JavaScript leads in Rentflix and Accurate Hair Cut, Python in ClinicOn CareSync and PHP in Online Home Services."></picture>

<sub>GitHub language data from four public apps, December 2026. Each bar shows the share of code bytes in one repository.</sub>

## How I build

**Interfaces** · Patients can search for a doctor and check fees before signing in. Receptionists see the queue, and doctors see the next patient’s record.

**APIs and data** · I check permissions on the server and use database constraints for rules that must hold even when requests arrive together.

**Testing** · I write tests for cases that are easy to miss in a browser, including [session isolation across roles](https://github.com/ayushpatel2012/accurate-hair-cut/blob/main/backend/test/multi_role_session_isolation.test.js) and [invalid calendar dates](https://github.com/ayushpatel2012/rentflix/blob/main/browser-backend/tests/workflows.test.js).

### What if two people book the same time?

A customer books a barber from 10:00 to 10:30. At 10:15, a walk-in asks for 15 minutes. The two appointments start at different times, but they still overlap.

<picture><source media="(max-width: 650px)" srcset="https://raw.githubusercontent.com/ayushpatel2012/ayushpatel2012/main/assets/orbit/schedule-m.svg"><img width="100%" src="./assets/orbit/schedule.svg" alt="Example timeline. Six five-minute blocks are booked from 10:00 to 10:30. A 10:15 walk-in conflicts with three blocks and can start at 10:30 instead."></picture>

I split each appointment into five-minute blocks. MongoDB allows only one lock for each combination of barber, date and block. If two requests compete, the API returns `409 Conflict` so the customer can choose another time.

[See the database rule](https://github.com/ayushpatel2012/accurate-hair-cut/blob/main/backend/src/models/SlotLock.js#L39-L45) · [Explore the booking logic](https://github.com/ayushpatel2012/accurate-hair-cut/blob/main/backend/src/controllers/bookingController.js)

## Live demos

Select a screenshot to explore the code or a project name to open the live app.

<a href="https://github.com/ayushpatel2012/rentflix#readme"><img src="./assets/orbit/app0.svg" width="32%" alt="Rentflix project details"></a> <a href="https://github.com/ayushpatel2012/ClinicOn-CareSync#readme"><img src="./assets/orbit/app1.svg" width="32%" alt="ClinicOn CareSync public doctor search homepage and project details"></a> <a href="https://github.com/ayushpatel2012/accurate-hair-cut#readme"><img src="./assets/orbit/app2.svg" width="32%" alt="Accurate Hair Cut project details"></a>

**[Rentflix](https://rentflix-rho.vercel.app/)** · Search properties and compare rentals. [Project details](https://github.com/ayushpatel2012/rentflix#readme)

**[ClinicOn CareSync](https://clinicon-caresync.onrender.com/)** · Find a doctor and book a visit. [Project details](https://github.com/ayushpatel2012/ClinicOn-CareSync#readme)

**[Accurate Hair Cut](https://accurate-hair-cut.vercel.app/)** · Explore salon services and booking times. [Project details](https://github.com/ayushpatel2012/accurate-hair-cut#readme)

[Browse all repositories](https://github.com/ayushpatel2012?tab=repositories) · [Email me](mailto:patelayush9929@gmail.com)


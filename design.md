# Ayush Patel · GitHub profile design

[Published Overview](https://github.com/ayushpatel2012) · [Profile source](./README.md) · [Artwork](./assets/engineering)

## What the first screen should answer

A hiring manager should see my role, the applications I build and a way to reach me. An engineer should be able to follow a specific design decision into the code. The booking example connects those two audiences. Anyone can understand the problem of two people choosing the same time.

## Reading order

1. **Identity.** The header pairs my name and role with a branching Git graph. The graph is decorative. GitHub’s own contribution section shows real activity.
2. **Introduction.** Two sentences connect the calendar a customer sees with the database rules behind it. Keep email, demos and repositories within one line on typical phones.
3. **Stack.** Eight labelled tools cover the interface, server, data and deployment. The [Devicon license](./assets/engineering/DEVICON-LICENSE.txt) accompanies the embedded icons.
4. **Engineering example.** Two rescheduling requests compete for the same barber at 10:00. Follow the [unique index](https://github.com/ayushpatel2012/accurate-hair-cut/blob/main/backend/src/models/SlotLock.js#L42) and [response handling](https://github.com/ayushpatel2012/accurate-hair-cut/blob/main/backend/src/controllers/bookingController.js#L1127-L1197). The example assumes valid requests and illustrates one possible order.
5. **Projects.** Screenshots open project guides. Names open deployed apps. Each description ends with a test a developer can inspect. A disclosure holds the additional PHP and MySQL project so GitHub’s pinned repositories remain close to the README.

## Visual system

| Element | Choice | Purpose |
| --- | --- | --- |
| Canvas | `#0B1120` with a navy gradient in the header | Keep artwork consistent across GitHub themes |
| Primary and secondary type | `#F4F8FF` and `#AFC0DD` | Separate names and results from supporting labels |
| Mint and coral | `#56E6BF` and `#FF9C7D` | Pair each outcome with its HTTP status in text |
| Blue and violet | `#77ADFF` and `#B9A2FF` | Distinguish branches and highlight the index fields |
| Typography | GitHub Markdown for prose, Arial or Helvetica in graphics, Consolas or Menlo for code | Keep links selectable and technical labels distinct |

### Responsive layout and motion

The README uses picture elements with a 680 px breakpoint. Each graphic has a desktop SVG and a dedicated `-sm.svg` variant. The stack changes from eight columns to two. The request diagram switches from horizontal to vertical flow. Project previews use 32% width each, with readable text links below them.

The identity animation follows branches over nine seconds. The six-second booking animation traces two requests and briefly highlights their results. Both use CSS inside SVGs and run only when the browser reports no preference for reduced motion. All essential information remains visible in a still frame and in image descriptions.

## Keeping the projects current

| Public preview | What to capture when updating | Engineering link |
| --- | --- | --- |
| [ClinicOn CareSync](https://clinicon-caresync.onrender.com/) | Signed-out doctor search homepage | [Completed visit safeguards](https://github.com/ayushpatel2012/ClinicOn-CareSync/blob/main/apps/api/tests/test_clinic_workflows.py#L90-L99) |
| [Rentflix](https://rentflix-rho.vercel.app/) | Public rental search | [Owner access checks](https://github.com/ayushpatel2012/rentflix/blob/main/browser-backend/tests/workflows.test.js#L80-L89) |
| [Accurate Hair Cut](https://accurate-hair-cut.vercel.app/) | Public salon landing page | [Walk-in scheduling tests](https://github.com/ayushpatel2012/accurate-hair-cut/blob/main/backend/test/barber_walkin_advance_booking.test.js) |

Use a signed-out browser for screenshots. Exclude account menus, private records and staff dashboards. Keep the three preview files at a 520 × 328 aspect ratio. When a source file changes, confirm its linked lines still demonstrate the claim. Review the published Overview at 1330 × 920 and 390 × 844, then test every demo and repository link.

## Design references

[GitHub’s résumé guidance](https://docs.github.com/en/account-and-profile/tutorials/using-your-github-profile-to-enhance-your-resume) informed the short introduction and selection of work. [Anthony Fu’s profile](https://github.com/antfu) informed the compact navigation. [Sindre Sorhus’s profile](https://github.com/sindresorhus) illustrated how a distinctive visual can sit alongside brief personal copy.

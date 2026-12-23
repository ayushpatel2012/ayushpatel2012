# Ayush Patel · GitHub Overview

[Live profile](https://github.com/ayushpatel2012) · [README](./README.md) · [Illustrations](./assets/studio)

![Pixel art of Ayush’s developer workspace](./assets/studio/desk.svg)

## Reading order

The first screen introduces my work and gives visitors a short route to a demo, my code or my email. Each project has a plain-text name and a separate **Live demo** link. The name and screenshot both open the project guide. Keep the description to one short workflow.

The toolkit groups skills by interface, server, data and delivery. Three expandable engineering notes explain how each app handles a specific failure. Each answer links to public code or tests so readers can check the behavior. The final link leads to a fourth project built with PHP and MySQL.

## Artwork and layout

The illustrated desk uses a sunset palette and pixel geometry. A monitor, keyboard, plant, cat and coffee cup give the scene a human scale. The illustration is fictional.

| Element | Specification |
| --- | --- |
| Background and lettering | Deep plum `#291F40`, cream `#FFF2CA`, orange `#FFAB67` |
| Preview backgrounds | Mint `#B3EBDA` for ClinicOn, lilac `#DAC7FA` for Rentflix, peach `#FFC89C` for Accurate Hair Cut |
| Type | Arial or Helvetica for the name, Consolas or a monospace fallback for the role and location. GitHub renders the body text and links. |
| Wide header | `desk.svg` places the name beside the scene at 1440 × 384 |
| Narrow header | At 680 px and below, `desk-sm.svg` stacks the name above the scene at 720 × 650 |
| Previews | Three 540 × 338 browser frames, each displayed at 32% width. Keep essential text in Markdown below the images. |

The cursor pulses, stars twinkle, steam rises and the cat blinks. SVG animations run only when the browser reports no preference for reduced motion. The booking note reuses [the request diagram](./assets/engineering/race.svg) and its [mobile version](./assets/engineering/race-sm.svg). Every outcome includes an HTTP status and a written explanation.

## Keeping the projects current

| Public preview | What to capture when updating | Engineering link |
| --- | --- | --- |
| [ClinicOn CareSync](https://clinicon-caresync.onrender.com/) | Signed-out doctor search homepage | [Completed visit safeguards](https://github.com/ayushpatel2012/ClinicOn-CareSync/blob/main/apps/api/tests/test_clinic_workflows.py#L90-L99) |
| [Rentflix](https://rentflix-rho.vercel.app/) | Public rental search | [Owner access checks](https://github.com/ayushpatel2012/rentflix/blob/main/browser-backend/tests/workflows.test.js#L80-L89) |
| [Accurate Hair Cut](https://accurate-hair-cut.vercel.app/) | Public salon landing page | [Walk-in scheduling tests](https://github.com/ayushpatel2012/accurate-hair-cut/blob/main/backend/test/barber_walkin_advance_booking.test.js) |

Use a signed-out browser for screenshots. Exclude account menus, private records and staff dashboards. Keep the three preview files at a 540 × 338 aspect ratio. When a source file changes, confirm its linked lines still demonstrate the claim. Review the published Overview at 1330 × 920 and 390 × 844, then test every demo and repository link.

## Design references

[GitHub’s résumé guidance](https://docs.github.com/en/account-and-profile/tutorials/using-your-github-profile-to-enhance-your-resume) informed the short introduction and selection of work. [Anthony Fu’s profile](https://github.com/antfu) informed the compact navigation. [Sindre Sorhus’s profile](https://github.com/sindresorhus) illustrated how a distinctive visual can sit alongside brief personal copy.

# Wedding Invite

A one-page digital wedding invitation in Romanian: countdown, ceremony and reception details with maps, calendar buttons and RSVP links. The whole app is one zoneless
Angular 22 component, `src/app/app.ts` with `app.html` and `app.css`: no routes, no backend, no prerendering. All details are fields in `app.ts`.

This file is the only agent doc. `README.md` and `Documentation/` are for people.

## Commands (repo root)

| Task | Command |
|---|---|
| Full check, starts nothing | `./build-test.sh` (`--skip-tests` for a faster one) |
| The same checks and tests without the build | `./test.sh` |
| Build only | `./build.sh` |
| Unit tests | `npm test -- --watch=false` |
| One spec | `npm test -- --watch=false --include='src/app/app.spec.ts'` |
| Lint, format check, build | `npm run lint`, `npm run format:check`, `npm run build` |
| Run the app | `./run.sh` (opens a browser) |
| Finished site in `output/site/`, deploys nothing | `./publish.sh` (builds first; no checks or tests) |
| Deploy (the user's to run) | `firebase deploy --only hosting`, after a build |

## Environment

- Dev server `http://localhost:4209`. Check the port before starting it.
- All tests are in `src/app/app.spec.ts`. No e2e tests, no CI.
- Production build: `dist/wedding-invite/browser`. `firebase deploy --only hosting` ships whatever is in there, without asking. `./publish.sh` builds and copies it to `output/site/`.
- The five root scripts and `scripts/common.sh` (steps, failure messages, tool checks) are byte-identical in bakery-, crbrvs-, dan-frunza-, imalo-education-website and wedding-invite: change all five together.

## What to change together

| Change | Files |
|---|---|
| Date or time | the display fields and the `…StartIso`/`…EndIso` fields in `app.ts`, the date in `computeCountdown()`, `public/calendar/ceremonie.ics` or `receptie.ics` (in UTC: 3 hours less in September), `app.spec.ts`, and the date in `README.md` and `Documentation/` |
| Venue or address | `app.ts` (fields and map link), the `.ics` file, `app.spec.ts` |
| Phone number | the phone and WhatsApp fields in `app.ts`, `app.spec.ts` |

If the `.ics` files are forgotten, the Apple button shows another time than the Google one, and no test fails.

## Hard rules

- The page holds real names, phone numbers and addresses. Never copy them into docs, commit messages or other repos.
- `buildSamsungCalendarUrl` must keep the target `content://com.android.calendar/events` with the `INSERT` action. Otherwise Android calendar apps fail with "Unable to launch event".
  It works only in Android browsers; elsewhere the `.ics` file is the fallback.
- Keep the `text/calendar` header for `/calendar/**` in `firebase.json`: without it some phones download the file instead of offering to add the event.
- Times are written with their offset (`+03:00`), so the countdown is right in any time zone. The countdown aims at midnight at the start of the day, not at the ceremony.
- State a template reads must be a signal: the app is zoneless.
- `bypassSecurityTrustResourceUrl` is only for the Google Maps address built in `buildMapEmbed`, never for outside input.
- One agent at a time: everything is in the same three files.

When code and this file disagree, trust the code and fix this file in the same change.

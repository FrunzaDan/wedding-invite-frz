# Wedding Invite — Project Overview

## What is it?

A **digital wedding invitation** for Dan & Maria's wedding on **11 September 2027** in Sibiu. Instead of (or alongside) a paper card, guests get a link that opens a single page on their phone with everything they need:

- a **countdown** to the big day (days, hours, minutes);
- the **ceremony** and **reception** details: time, venue and address, each with an embedded map and a link that opens the location in the phone's maps app;
- **add-to-calendar** buttons for Google Calendar, Samsung Calendar and Apple Calendar, so guests don't have to type anything in;
- **RSVP** buttons to call or WhatsApp Dan or Maria with one tap, and the date by which to reply.

The text is in Romanian.

## Why it exists

A link is easier to share than a printed card, and it can do things paper can't: count down, put the event in your calendar and open directions. It's also deliberately tiny: the whole Angular app is a single component.

---

## The big picture

```
┌──────────────────────────┐        ┌───────────────────────────────────────────────────┐
│  Firebase Hosting        │  ───►  │  Guest's phone — one Angular component            │
│  serves the built app,   │        │                                                   │
│  the photo and two .ics  │        │   Countdown (updates every second)                │
│  calendar files          │        │   Ceremony + reception, embedded Google Maps      │
└──────────────────────────┘        │   Add to calendar:                                │
                                    │     Google  ──► prefilled Google Calendar link    │
                                    │     Samsung ──► Android "new event" screen        │
                                    │     Apple   ──► downloads a .ics file             │
                                    │   RSVP ──► phone call / WhatsApp                  │
                                    └───────────────────────────────────────────────────┘
```

No backend, no database and no external services apart from Google Maps embeds. All the details are written directly in the code.

---

## The building blocks

The whole user interface is three files:

| File | What it holds |
|---|---|
| `src/app/app.ts` | All the data (names, date, times, venues, map links, phone numbers) and the logic: the countdown and the three calendar link builders. |
| `src/app/app.html` | The page layout. |
| `src/app/app.css` | The styling. |

Plus:

| File | What it holds |
|---|---|
| `public/calendar/ceremonie.ics`, `receptie.ics` | Hand-written calendar files for the Apple button. |
| `public/images/chunk_invites_you.webp` | The invitation picture. |
| `src/app/app.spec.ts` | Tests for the countdown, the calendar links and the rendered page. |

---

## How things work

### The countdown

The time left until the wedding (Romanian time) is recalculated **every second**, so the minute ticks over at the right moment. It runs only in the browser and stops at zero on the day, rather than counting into negative numbers.

### Add to calendar

Each event (ceremony and reception) has its start and end time stored as a full date-time with time zone, for example `2027-09-11T13:00:00+03:00`. From that, three kinds of link are built:

| Button | How it works |
|---|---|
| **Google** | A Google Calendar link with the title, time, place and description already filled in. Opens in the browser or the Google Calendar app. |
| **Samsung** | An Android `intent://` link that opens the phone's own "new event" screen with the details filled in. It works in Android browsers, and falls back to the `.ics` file elsewhere. |
| **Apple** | Downloads the matching `.ics` file, which iPhones and Macs offer to add to Calendar. |

For the `.ics` files to open as calendar events instead of plain downloads, Firebase Hosting serves them with the `text/calendar` content type (set in `firebase.json`).

### Maps

Each venue has a Google Maps embed on the page and a separate link that opens the location in the phone's maps app for directions.

### RSVP

Tap-to-call (`tel:`) and WhatsApp (`wa.me`) links for both Dan and Maria, so a guest can reply with one tap.

---

## Packages and tools, and why they're used

| Package / tool | Why |
|---|---|
| `@angular/core`, `common`, `platform-browser`, `router`, `forms` | The framework. The app is a single standalone, zoneless component that uses signals for the countdown. |
| `rxjs` | Part of Angular's standard setup. |
| `vitest`, `jsdom` | Unit tests for the countdown and calendar links. |
| `eslint`, `angular-eslint`, `prettier` | Code style and formatting. |
| **Firebase Hosting** | Serves the site and the calendar files with the right headers. |

No CSS framework, no icon library, no analytics and no email service: the page doesn't need any of them.

---

## Setting it up (for future me)

### What you need

- Node.js 22, 24 or 26 with npm
- Firebase CLI (`npm install -g firebase-tools`), only for deploying

### Run it

```bash
./run.sh               # dev server on http://localhost:4209, opens the browser
```

### Build and check

```bash
./build.sh             # npm ci and the production build
./build-test.sh        # build.sh, then format check, lint, tests (--skip-tests to skip tests)
./test.sh              # the same checks and tests, without the build
```

### Publish and deploy

```bash
./publish.sh                   # builds, then puts the finished site in output/site/; deploys nothing
./build.sh                     # makes the build to deploy
firebase deploy --only hosting # deploys dist/wedding-invite/browser to the Firebase project in .firebaserc
```

### Where to change things

| To change… | Look in… |
|---|---|
| Names, venues, times, map links, phone numbers, RSVP date | The fields at the top of `src/app/app.ts` |
| Event start and end times (used by the calendar buttons) | `ceremonyStartIso`, `ceremonyEndIso`, `receptionStartIso`, `receptionEndIso` in `app.ts` |
| The countdown's target | `computeCountdown()` in `app.ts` |
| The Apple calendar events | `public/calendar/ceremonie.ics` and `receptie.ics` (edit by hand) |
| The tests that pin the dates | `src/app/app.spec.ts` |

**When changing a date or time, change it in three places:** the fields in `app.ts`, the matching `.ics` file, and the tests. Otherwise the Apple button and the Google button will disagree.

---

## Decisions and why I made them

- **One component, no backend.** An invitation is a single page of fixed information. Splitting it into many components, or adding a server, would only add work.
- **Everything hardcoded in `app.ts`.** All the details are in one place, so updating them is one file and nothing can get out of sync between a config file and the code (apart from the `.ics` files).
- **Three calendar buttons, not one.** Guests use different phones. Google covers Android and the web, the Samsung link opens Samsung's own calendar directly, and the `.ics` file covers iPhones and everything else.
- **Static `.ics` files.** Generating them on the fly would need a server. Two small hand-written files are simpler.
- **WhatsApp and phone instead of an RSVP form.** Guests can answer with one tap, and there's nothing to store, so no backend is needed.
- **Made for phones.** The invite is shared as a link, so the tap-to-call, WhatsApp, maps and calendar buttons are all built around what a phone can do.

---

## Interesting bits

- **The Samsung button is fiddly.** It must target Android's events collection (`content://com.android.calendar/events`) with the "insert" action, or Samsung Calendar refuses with "Unable to launch event". The tests pin this down.
- **The `text/calendar` header matters.** Without it, some phones download the `.ics` as an unknown file instead of offering to add the event.
- **The countdown is tested at the exact wedding moment** and after it, to make sure it stops at zero.
- **Time zones are explicit.** Every event time carries `+03:00` (Romanian summer time), so calendars show the right time wherever the guest is.

## Glossary

| Term | Meaning |
|---|---|
| `.ics` file | A standard calendar file that most calendar apps can import. |
| `intent://` link | An Android-only link that opens a specific app screen. |
| RSVP | "Please reply": letting the couple know whether you're coming. |
| Zoneless / signals | Angular's newer way of updating the page only where a value changed. |

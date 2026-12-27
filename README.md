# AMDEC Terrain (FMECA Field) — report a fault on board, straight from your phone

Proof of concept for a maintenance application: the technician files an FMECA report on site, the engineer reviews and approves it at the office. (AMDEC is the French acronym for FMECA.)

**Status: proof of concept, in progress** (all data is fictitious).

## Promo video

[![Watch the promo video: a technician reports a leak in a refinery and the engineer reviews it](promo-thumbnail.jpg)](https://youtu.be/GdD-RhyBArg)

*Click to watch on YouTube (53 seconds).* The refinery is an illustrative use case: the plant scenes are AI-generated, with application screens added. Sending photos to the engineer is planned, not yet available.

## Demo

![Animated demo: a technician reports a fault on the phone, then the engineer approves it on the PC](demo.gif)

*The demo plays automatically (66 seconds, loops).* [Download the MP4 version](AMDEC_Terrain_demo.mp4)

Recorded locally with fictitious data and a simulated sign-in. The application's interface is currently in French; the video and screenshots show an English version.

## Preview

### On the technician's phone

| Equipment | Typing or dictation | Rating | Summary |
|:---:|:---:|:---:|:---:|
| <img src="captures/1-telephone-equipement.png" width="200" alt="Equipment selection"> | <img src="captures/2-telephone-saisie.png" width="200" alt="Entering the symptom"> | <img src="captures/3-telephone-notation.png" width="200" alt="Severity rating"> | <img src="captures/4-telephone-recapitulatif.png" width="200" alt="Report summary"> |

### On the engineer's PC

![Review queue](captures/5-bureau-validation.png)

![FMECA register](captures/6-bureau-registre.png)

![Dashboard](captures/7-bureau-tableau-de-bord.png)

*Application screens with fictitious demo data.*

## The problem

Writing a fault report takes the technician time, details are often missed and wording varies from one person to another.

## The solution

- Guided entry in a few screens, with large buttons usable with gloves.
- Equipment picked from a tree of the ship (inspired by ISO 14224) instead of free text.
- Voice dictation for descriptions.
- Criticality computed as Severity × Occurrence × Detectability (RPN).
- For the engineer: review queue, return of a report with a reason, register, CSV export and dashboard.

## Life of a report

```mermaid
flowchart LR
    T[Technician<br/>Android app] -->|sends the report| API[FastAPI API]
    API --> DB[(PostgreSQL)]
    API --> I[Engineer<br/>PC interface]
    I -->|approves or returns with a reason| API
```

## Technical choices

| Need | Choice |
|---|---|
| Mobile app | HTML / JavaScript packaged with Capacitor (Android APK) |
| API | Python, FastAPI |
| Database | PostgreSQL (`ltree` for the equipment tree, `pg_trgm` for search) |
| Authentication | Supabase Auth, JWT tokens verified by the API |
| Planned deployment | Docker, Render (API), Vercel (pages), Supabase (database) |
| Quality | Automated tests with pytest and `node --test` |

## How I worked

- Specifications written before the code: one sheet per feature, with its acceptance criteria.
- Database schema approved table by table.
- Mock-up tested on a real phone before building the application.
- AI-assisted development (Claude Code), under my specifications and approvals.

## Progress

| Step | State |
|---|---|
| Database and fictitious data set | Done |
| API and authentication | Developed and tested locally |
| Engineer interface (PC) | Developed, partially verified |
| Android application | Developed, test against the hosted API still to do |
| Going live | To do |
| Photos and Metabase dashboards | To do |

The source code is in a private repository; I can walk you through it in an interview.

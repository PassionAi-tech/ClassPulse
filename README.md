# Student Learning Platform — Prototype

This branch turns the ClassPulse starter into a student-facing learning-platform prototype intended for product discussions and usability testing.

## What's in this prototype

- Responsive student home dashboard
- Course cards with sample progress indicators
- Live-class schedule views
- Tests and practice entry points
- Weekly schedule and student profile views
- Mobile-friendly navigation

## Important: demo only

All student names, progress, courses, lessons and schedules are illustrative. This is a front-end prototype; it does not yet include real accounts, a database, payments, video streaming, live classes, notifications, assessments, analytics or admin/teacher tools. Buttons that depend on those systems show an explanatory demo message.

## Production architecture to build next

1. **Identity and access:** secure student, parent, teacher and admin roles; consent and account recovery.
2. **Core backend:** PostgreSQL data model for courses, batches, enrolments, lessons, schedules, attendance, tests and results.
3. **Content delivery:** authorised video provider/CDN, playback entitlements and progress tracking.
4. **Learning engine:** question bank, timed assessments, automatic marking where appropriate, explanations and performance analytics.
5. **Operations console:** web admin and teacher tools for managing content, batches, schedules, student support and announcements.
6. **Integrations:** payment gateway, push notifications, support workflows and data migration.
7. **Reliability:** monitoring, backups, access controls, rate limits, privacy reviews and load testing.

## Brand and content

This is an independent prototype. Do not use Next Toppers' name, logo, copyrighted course content, student data or other proprietary assets in a public deployment without written authorisation. A production replacement would require the organisation's approval, technical cooperation and a documented migration plan.

## Run

Open `index.html` in a modern browser. No build step is required for this prototype.

# Decisions

Short notes on the choices that shaped this project, oldest first. Each one says what was chosen, what else was possible and why.

## 1. The database rejects overlapping bookings

2026-11-25

Overlaps are blocked by exclusion constraints in PostgreSQL as well as by validations in the app. The alternatives were validations alone, or a lock around each booking.

A validation reads and then writes, so two requests at the same moment can both pass the check. A constraint closes that gap for every code path, including the ones written later.

## 2. One database, with a school on every row

2026-11-25

Every table carries a school id and every query is scoped by it. The alternatives were a schema or a database for each school.

This is the simplest setup to run and migrate at this size. The cost is that isolation depends on the code, so every endpoint gets a test that tries to read another school's data.

## 3. React through Inertia

2026-11-25

Pages are React and TypeScript, served by Rails through Inertia. The alternatives were server-rendered views with Hotwire, or a separate API and single-page app.

The calendar needs a rich client. Inertia gives that while keeping one app to deploy, with routing and sign in on the server.

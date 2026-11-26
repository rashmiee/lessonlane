# Roadmap

Twelve slices. Each one is small, ends with passing tests and leaves the app working. A slice is finished when its check passes, not when the code exists.

- [ ] **1. Walking skeleton.** A Rails app that renders a React and TypeScript page through Inertia, with Ruby and frontend tests and lint in CI. Done when CI is green and the README shows how to run it locally.
- [ ] **2. Schools and sign in.** Signing up creates a school and its owner. Sign in and sign out. Every request knows its school and every query goes through it. Done when a request spec shows a user from one school gets a 404 for another school's records.
- [ ] **3. People and cars.** Instructors, students and cars, with the fields the rules will need later, such as which transmission a car has and which ones an instructor teaches. Done when staff can add, edit and archive each of them and the cross-school spec covers the new endpoints.
- [ ] **4. Availability.** Weekly working hours and time off for each instructor, and opening hours for the school. Done when specs cover overlapping hours, time off inside working hours and a week that crosses a daylight saving change.
- [ ] **5. Booking a lesson.** A booking takes an instructor, a student and a car for a time range. Exclusion constraints in PostgreSQL reject any overlap for each of the three. Done when a spec that races two bookings for the same car sees exactly one succeed and the loser gets a clear message.
- [ ] **6. Rules.** Buffer time between lessons, minimum notice, instructor and car must match, and lessons that must be completed first. Each refusal says which rule blocked it. Done when every rule has a spec for the allowed case, the refused case and the message.
- [ ] **7. Calendar.** A week view for staff. Click a free time to book, and move or cancel an existing lesson. Done when a browser spec books, moves and cancels a lesson and the times are right in the school's time zone.
- [ ] **8. Find a slot.** Given a lesson type and a student, list the next free slots across instructors and cars, with the rules applied. Done when the results match a slow brute-force check on generated schedules.
- [ ] **9. Student booking.** Students sign in and book from the slots they are allowed to take. Done when a student can only see and book their own lessons and repeated requests are rate limited.
- [ ] **10. Roles and isolation.** Owner, staff, instructor and student permissions. Done when every endpoint has a spec for the wrong role and for the wrong school.
- [ ] **11. Email and calendar feed.** Confirmation and reminder emails from background jobs, and an ICS feed for each instructor. Done when a reminder job that runs twice sends one email and the feed opens in a calendar app.
- [ ] **12. Polish.** A demo school with realistic data loaded by the seeds. Queries and indexes checked on the busy pages. Screenshots, a short screen recording and a write-up of the double booking problem in the README. Done when a stranger can run it locally with `bin/setup` and no page runs a query per row.

The slot search from slice 8 is planned to move into its own gem, [free_slots](https://github.com/rashmiee/free_slots).

## Later, maybe

- Lesson packages paid through Stripe in test mode.
- A public API with webhooks.
- Row-level security in PostgreSQL as a second layer of tenant isolation.

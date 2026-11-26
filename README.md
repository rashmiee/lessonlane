# Lessonlane

Scheduling for driving schools. A lesson needs an instructor, a student and a car to be free at the same time, and Lessonlane keeps that true even when two people book in the same second.

Status - just started. The plan is in [ROADMAP.md](ROADMAP.md) and the choices behind it are in [DECISIONS.md](DECISIONS.md).

## Why

Booking one calendar is easy. Booking three things at once is where scheduling goes wrong. The instructor is free but the car is not. The car is free but the instructor only teaches automatics. The slot is open but it starts five minutes after the previous lesson ends. Schools cover these gaps with phone calls and spreadsheets.

## What it will do

- Each school is its own account with its own instructors, students, cars and rules. One school can never see another school's data.
- Instructors have weekly working hours and time off.
- A booking takes an instructor, a student and a car. Overlaps are rejected by the database itself, so two requests at the same moment cannot both succeed.
- A school sets its own rules for buffer time between lessons, minimum notice, which instructors teach in which cars, and lessons that must be completed first.
- Staff get a week calendar and a search that finds the next free slots.
- Students book their own lessons from the slots they are allowed to take.
- Confirmations and reminders go out by email, and instructors get a calendar feed.

## What has to be true

- Double booking is impossible, and a test that races two bookings proves it.
- Tenant isolation is tested for every endpoint.
- Every "no" comes with a reason, such as "the car is booked until 10:30 and your school keeps 15 minutes between lessons".
- Times are stored in UTC and shown in the school's time zone, including across daylight saving changes.

## Stack

Ruby on Rails, PostgreSQL, React and TypeScript through Inertia, Solid Queue, RSpec.

## License

MIT

\# GroundBook

Four grounds and one booking book: every slot with the buffers around it, so no two clubs ever meet at the gate.

## Run it in a container

You need Docker and nothing else: the image builds the app itself. From this folder:

    cp .env.example .env
    docker build -t groundbook .
    docker run --env-file .env -v groundbook-data:/data -p 8080:8080 groundbook

`.env` holds the settings (`.env.example` lists them all). The volume `groundbook-data` keeps the bookings between runs, because the database lives in `/data`.

Open http://localhost:8080/ for the day strip - or http://<the office PC's IP>:8080/ from Sabu's gate tablet.

`http://localhost:8080/actuator/health` answers `{"status":"UP"}` while the app is up and can reach its database.

## One booking, from request to the gate

With the container running, in a second terminal:

    curl -s -X POST http://localhost:8080/bookings \
      -H "Content-Type: application/json" \
      -d '{"ground":"A","event":"league","from":"2026-10-03T14:00:00Z","to":"2026-10-03T17:00:00Z","club":"Ambedkar Nagar CC"}'

The answer holds a `bookingId`, for example BK0001. Use the id from that answer in the next three calls:

    curl -s -X POST http://localhost:8080/bookings/BK0001/confirm
    curl -s "http://localhost:8080/venues/deccan/grounds/A/day?date=2026-10-03"
    curl -s http://localhost:8080/bookings/BK0001

The first call confirms the booking, the second returns the day strip's data, and the last is the gate check for that booking.

<!-- learntube:start -->
---

[![tests](https://github.com/Umesh2008m/groundbook-java/actions/workflows/tests.yml/badge.svg)](https://github.com/Umesh2008m/groundbook-java/actions/workflows/tests.yml)

### Progress

- [x] Ticket 1 · The complex, as a day you can look at
- [x] Ticket 2 · A club asks for a slot
- [x] Ticket 3 · Confirm, cancel, and the hour that has already gone
- [x] Ticket 4 · The refusals, once the shadows are counted
- [x] Ticket 5 · Moving a booking without breaking the day
- [x] Ticket 6 · A planner nobody can erase
- [x] Ticket 7 · One file becomes an app
- [x] Ticket 8 · The rule table, and then the rule changes
- [x] Ticket 9 · It runs on the office machine
- [x] Ticket 10 · It survives being switched off

Built by Umesh Maulia on [LearnTube Guided Projects](https://guidedprojects.learntube.ai).
<!-- learntube:end -->

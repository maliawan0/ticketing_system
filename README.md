# Cinema Booking System — Rails

A cinema ticketing platform. Browse what's showing, pick a showtime, choose seats, book. Behind that sits a full venue model — cinemas in locations, screens inside cinemas, areas and seats inside screens — so a booking resolves down to specific physical seats rather than a bare ticket count.

## Features

- **Movie catalogue** — full CRUD, with **soft delete and restore** (`PATCH /movies/:id/restore`) so pulling a film doesn't destroy its booking history
- **Venue hierarchy** — Location → Cinema → Screen → Area → Seat
- **Showtimes** — generated in the background, with seat inventory created per showtime
- **Seat-level bookings** — a booking holds tickets, each tied to a real seat
- **Authentication** — Devise with confirmable, lockable, and OmniAuth callbacks
- **Authorization** — CanCanCan `Ability` model separating customer and admin permissions

## Data model

```
Location ── Cinema ── Screen ─┬─ Area ── Seat
                              └─ ShowTime ── Ticket ── Booking ── User
                                    │                     
                                  Movie
```

## Background jobs

| Job | Purpose |
|---|---|
| `CreateShowTimesJob` | Schedules showtimes for a movie across screens |
| `CreateShowTimeSeatsJob` | Materialises the seat inventory for a created showtime |

Splitting these out keeps showtime creation cheap at request time — a single showtime can fan out to hundreds of seat rows.

## Routes

| Method | Route | Purpose |
|---|---|---|
| `GET` | `/` | Now showing |
| — | `/movies` | Movie CRUD |
| `PATCH` | `/movies/:id/restore` | Undo a soft delete |
| `GET` | `/show_times`, `/show_times/:id` | Browse showtimes |
| `GET/POST` | `/bookings` | List and create bookings |
| — | `/users/...` | Devise: sessions, registrations, confirmations, passwords, unlocks, OmniAuth |

## Stack

Rails · MySQL · Devise · CanCanCan · Active Job · Docker · Kamal for deploy · RuboCop + Brakeman · GitHub Actions CI

## Running it locally

```bash
bundle install
bin/rails db:create db:migrate db:seed
bin/rails server
```

Then open `http://localhost:3000`.

## Quality gates

```bash
bin/rubocop      # style
bin/brakeman     # security scan
bin/rails test   # tests
```

CI runs these on every push — see [`.github/workflows/ci.yml`](.github/workflows/ci.yml).

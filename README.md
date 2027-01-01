# BeeSports

A sports matchmaking app for BINUS students. Create or join a lobby, find people to play with nearby, and keep track of your matches.

Final project (AOL) for Software Engineering at BINUS University.

> **Status:** the full app is on the [`dio-testbuild`](../../tree/dio-testbuild) branch. `main` only has the starter code.

## Features

- **Lobbies:** create one, browse the list, join, and chat with the other players
- **Nearby games:** pick a location on a map and search for lobbies close to you
- **Attendance confirmation** and a reliability record for each player
- **Matches:** history, skill ratings, and a leaderboard
- **Social:** friends, user search, and notifications
- **Missions and achievements**
- **Credit wallet** with top-up and withdraw screens

## Tech stack

| Part | Tools |
|---|---|
| App | Flutter, `flutter_bloc`, `go_router`, `get_it` |
| Maps | `flutter_map`, `google_maps_flutter` |
| Backend | Supabase (PostgreSQL, auth, storage) |
| CI | GitHub Actions |

## Getting started

You need Flutter with Dart 3.5.3 or newer, and a Supabase project.

```bash
git checkout dio-testbuild
cp .env.example .env    # add your SUPABASE_URL and SUPABASE_ANON_KEY
flutter pub get
flutter run
```

The database schema, RPC functions, and mock data are in `database/`.

## Project structure

```text
lib/
  app/        Theme, router, and dependency injection
  blocs/      State management
  models/     Data models
  screens/    App screens
database/     SQL schema, RPC functions, and seed data
```

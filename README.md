# Cuddly Lamp

A small habit tracker project for keeping daily and weekly routines in one place.

## Status

Planning and initial documentation.

## Planned features

- Define habits with a daily or weekly goal.
- Record completed habits and optional notes.
- Review recent progress and streaks.
- Export habit history as CSV.

## First milestone

Build a terminal prototype that stores habits and daily entries in a local JSON file.

## Roadmap

- [ ] Define the habit and entry data models.
- [ ] Add commands to create, list, and complete habits.
- [ ] Save and load data with input validation.
- [ ] Test entry recording and progress summaries.

## Contributing

Open an issue to suggest a feature or discuss the first implementation.

## Fleet worker

The fleet workflow runs one Linux VM with separate agents for Runners and Maestro.
Repository concurrency allows one active VM and one queued replacement. Scheduled
starts run at minute 53 of each hour, UTC.

See the [fleet operating guide](docs/fleet-machine.md) for health checks, replacement
behavior, and instructions for stopping the worker.

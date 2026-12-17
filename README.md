## What It Is
This is a web app for game masters to plan out campaigns in.

## Status
Planning: requirements in progress

## Quick Start
cp .env.example .env
docker compose config --quiet   # no output means the file is valid
docker compose up -d db
docker compose ps               # STATUS shows (healthy) within about 30 s
docker compose down             # stops it; the volume and data stay

## Tech Stack
Will link to ADR

## Contributing
These people [contributed](CONTRIBUTING.md) to the development of this application.

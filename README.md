# bagg

A tiny, self-hosted **read-later** service that speaks the [wallabag](https://wallabag.org) API — so the official wallabag mobile/Safari apps and browser extensions can save and sync articles against your own server.

It's deliberately small: a single Node/Express server backed by SQLite, plus a built-in PWA frontend. No build step, no external services.

## Features

- wallabag-compatible REST API: OAuth2 token auth (`/api/v1/oauth/v2/token`), entries CRUD (`/api/v1/entries`), tags, and `exists`/`version` endpoints
- Works with the official wallabag iOS app (set Client ID / Secret from your `.env`)
- Built-in installable PWA (`/`) with login, list and reader views
- Single SQLite file for storage — trivial to back up

## Getting started

```sh
npm install
cp .env.example .env    # set ADMIN_USERNAME / ADMIN_PASSWORD and OAuth client creds
npm start               # node server.js, listens on PORT (default 3000)
```

Or with Docker:

```sh
docker compose up
```

Then open http://localhost:3000 and log in with the admin credentials from your `.env`.

## Configuration

| Variable | Default | Description |
|----------|---------|-------------|
| `PORT` | `3000` | HTTP port |
| `DATABASE_PATH` | `./data/bagg.sqlite` | SQLite database file |
| `ADMIN_USERNAME` / `ADMIN_PASSWORD` | `admin` / `changeme` | Initial user, created on first run — **change these** |
| `ADMIN_CLIENT_ID` / `ADMIN_CLIENT_SECRET` | `bagg_ios` / `bagg_secret` | OAuth2 client credentials for the wallabag app |

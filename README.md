# Gator

A CLI RSS feed aggregator written in Go, backed by PostgreSQL.

## Overview

Gator is a command-line tool that lets users follow and aggregate RSS feeds. It stores feed data in a PostgreSQL database and uses a local config file to track the current user.

## Project Structure

```
gator/
├── main.go                      # CLI entry point, command routing
├── internal/
│   ├── config/
│   │   └── config.go            # Config file read/write (~/.gatorconfig.json)
│   └── database/                # sqlc-generated database layer
│       ├── db.go
│       ├── models.go
│       └── users.sql.go
├── sql/
│   ├── schema/
│   │   └── 001_users.sql        # Goose migration: users table
│   └── queries/
│       └── users.sql            # sqlc queries
└── sqlc.yaml                    # sqlc configuration
```

## Configuration

Gator stores its configuration at `~/.gatorconfig.json`:

```json
{
  "db_url": "postgres://user:password@localhost:5432/gator",
  "current_user_name": "alice"
}
```

## Requirements

- Go 1.22+
- PostgreSQL
- [goose](https://github.com/pressly/goose) for migrations
- [sqlc](https://sqlc.dev) for query generation

## Setup

1. Create a PostgreSQL database for gator.
2. Run migrations:
   ```bash
   goose -dir sql/schema postgres "your-connection-string" up
   ```
3. Create `~/.gatorconfig.json` with your database URL.

## Usage

```bash
# Set the current user
go run . login <username>
```

## Commands

| Command | Arguments | Description |
|---------|-----------|-------------|
| `login` | `<username>` | Set the current user in the config file |

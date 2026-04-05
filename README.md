# Gator

A CLI RSS feed aggregator written in Go, backed by PostgreSQL.

## Overview

Gator is a command-line tool that lets users follow and aggregate RSS feeds. It stores feed data in a PostgreSQL database and uses a local config file to track the current user.

## Project Structure

```
gator/
├── main.go                              # CLI entry point, command routing, handlers
├── rss.go                               # RSS feed fetching and XML parsing
├── internal/
│   ├── config/
│   │   └── config.go                    # Config file read/write (~/.gatorconfig.json)
│   └── database/                        # sqlc-generated database layer
│       ├── db.go
│       ├── models.go
│       ├── users.sql.go
│       ├── get_user.sql.go
│       ├── get_users.sql.go
│       ├── reset.sql.go
│       ├── feeds.sql.go
│       └── feed_follows.sql.go
├── sql/
│   ├── schema/
│   │   ├── 001_users.sql                # Goose migration: users table
│   │   ├── 002_feeds.sql                # Goose migration: feeds table
│   │   └── 003_feed_follows.sql         # Goose migration: feed_follows table
│   └── queries/
│       ├── users.sql                    # CreateUser query
│       ├── get_user.sql                 # GetUser query
│       ├── get_users.sql                # GetUsers query
│       ├── reset.sql                    # DeleteAllUsers query
│       ├── feeds.sql                    # CreateFeed, GetFeedByURL, GetFeeds queries
│       └── feed_follows.sql             # CreateFeedFollow, DeleteFeedFollow, GetFeedFollowsForUser queries
└── sqlc.yaml                            # sqlc configuration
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
3. Create `~/.gatorconfig.json` with your database URL:
   ```json
   {
     "db_url": "postgres://user:password@localhost:5432/gator"
   }
   ```

## Usage

```bash
go run . <command> [arguments]
```

## Commands

| Command | Arguments | Description |
|---------|-----------|-------------|
| `register` | `<username>` | Create a new user and set them as current |
| `login` | `<username>` | Switch to an existing user |
| `users` | | List all users; marks the current user with `(current)` |
| `reset` | | Delete all users from the database |
| `addfeed` | `<name> <url>` | Add a new RSS feed and auto-follow it (requires login) |
| `feeds` | | List all feeds with their URL and creator |
| `follow` | `<url>` | Follow an existing feed by URL (requires login) |
| `unfollow` | `<url>` | Unfollow a feed by URL (requires login) |
| `following` | | List all feeds the current user is following (requires login) |
| `agg` | | Fetch and print the aggregated RSS feed from wagslane.dev |

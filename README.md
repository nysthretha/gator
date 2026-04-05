# Gator

A CLI RSS feed aggregator written in Go, backed by PostgreSQL.

## Overview

Gator is a command-line tool that lets users register, follow RSS feeds, and browse the latest posts — all from the terminal. A background aggregator continuously fetches feeds and stores posts in a PostgreSQL database.

## Project Structure

```
gator/
├── main.go                              # CLI entry point, command routing, all handlers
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
│       ├── feed_follows.sql.go
│       └── posts.sql.go
├── sql/
│   ├── schema/
│   │   ├── 001_users.sql                # Goose migration: users table
│   │   ├── 002_feeds.sql                # Goose migration: feeds table
│   │   ├── 003_feed_follows.sql         # Goose migration: feed_follows table
│   │   ├── 004_feeds_last_fetched.sql   # Goose migration: last_fetched_at column
│   │   └── 005_posts.sql               # Goose migration: posts table
│   └── queries/
│       ├── users.sql                    # CreateUser query
│       ├── get_user.sql                 # GetUser query
│       ├── get_users.sql                # GetUsers query
│       ├── reset.sql                    # DeleteAllUsers query
│       ├── feeds.sql                    # CreateFeed, GetFeedByURL, GetFeeds, MarkFeedFetched, GetNextFeedToFetch queries
│       ├── feed_follows.sql             # CreateFeedFollow, DeleteFeedFollow, GetFeedFollowsForUser queries
│       └── posts.sql                    # CreatePost, GetPostsForUser queries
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
| `login` | `<username>` | Switch to an existing user (must already exist) |
| `users` | | List all users; marks the current user with `(current)` |
| `reset` | | Delete all users (and cascades to feeds, follows, posts) |
| `addfeed` | `<name> <url>` | Add a new RSS feed and auto-follow it (requires login) |
| `feeds` | | List all feeds with their URL and creator |
| `follow` | `<url>` | Follow an existing feed by URL (requires login) |
| `unfollow` | `<url>` | Unfollow a feed by URL (requires login) |
| `following` | | List all feeds the current user is following (requires login) |
| `agg` | `<interval>` | Run the feed aggregator on a loop (e.g. `agg 1m`) |
| `browse` | `[limit]` | Print recent posts from followed feeds; default limit 2 (requires login) |

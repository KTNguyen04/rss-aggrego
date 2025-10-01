# RSS Reader Server

A simple RSS aggregator server written in Go.

## Prerequisites

- Go 1.20+
- PostgreSQL

## Setup

### 1. Clone the repository

```bash
git clone https://github.com/yourusername/rss-aggrego.git
cd rss-reader-server
```

### 2. Install dependencies

```bash
go mod tidy
```

### 3. Install sqlc

```bash
go install github.com/sqlc-dev/sqlc/cmd/sqlc@latest
sqlc version
# sqlc generate
```

### 4. Install Goose (database migration tool)

```bash
go install github.com/pressly/goose/v3/cmd/goose@latest
cd sql/schema
# goose postgres "postgres://<username>:<password>@<host>:<port>/<database>" up
```

### 5. Build and run the server

```bash
go build
./rss-aggrego
```

Install sqlc
go install github.com/sqlc-dev/sqlc/cmd/sqlc@latest
sqlc version
sqlc generate
Install Goose
go install github.com/pressly/goose/v3/cmd/goose@latest
cd sql/schema
goose postgres postgres://<username>:<password>@<host>:<port>/<database> up

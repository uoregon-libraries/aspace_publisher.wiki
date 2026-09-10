In the future, this should be included in a script that runs as needed, but at the moment the initial steps are:
1. go install github.com/riverqueue/river/cmd/river@latest
2. PGHOST=localhost PGPORT=5432 PGDATABASE=riverqdb PGUSER=riverquser PGPASSWORD=riverqpass river migrate-up<br>
optional flags: --dry-run --show-sql
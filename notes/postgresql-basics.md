# PostgreSQL Basics

- `EXPLAIN ANALYZE` shows what a query really does; read it before adding indexes.
- Index foreign keys and columns used in frequent filters.
- Use transactions for multi-step writes that must succeed together.
- Schedule regular backups and test restoring them.
- `pg_stat_activity` reveals long-running and blocked queries.

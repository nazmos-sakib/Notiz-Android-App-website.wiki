Stop Parse, but leave PostgreSQL running
```bash
sudo docker compose stop parse
```


```bash
sudo docker compose exec -T db \
  psql -U postgres -d postgres
```
Hier haben die beiden postgres unterschiedliche Bedeutungen:
- -U postgres: Verbindung mit der PostgreSQL-Administratorrolle.
- -d postgres: Verbindung zur administrativen Datenbank namens postgres.


```bash
 sudo docker compose exec db psql -U postgres -d postgres -c "
SELECT rolname, rolcanlogin, rolsuper
FROM pg_roles
WHERE rolname = 'notiz_parse';
"
```

Drop and recreate only the notiz database
This intentionally deletes all records and tables in the development notiz database.
```bash
sudo docker compose exec -T db \
  psql -U postgres -d postgres -v ON_ERROR_STOP=1 <<'SQL'
DROP DATABASE IF EXISTS notiz WITH (FORCE);
CREATE DATABASE notiz OWNER postgres;
SQL 
```

Enable PostGIS and restore Parse’s permissions
```bash
sudo docker compose exec -T db \
  psql -U postgres -d notiz -v ON_ERROR_STOP=1 <<'SQL'
CREATE EXTENSION IF NOT EXISTS postgis;
GRANT CONNECT ON DATABASE notiz TO notiz_parse;
GRANT USAGE, CREATE ON SCHEMA public TO notiz_parse;
SQL
```
Verify the fresh database
```bash
sudo docker compose exec db psql -U postgres -d notiz -c "
SELECT current_database(), PostGIS_Version();
" 
```

```bash
sudo docker compose exec db psql -U postgres -d notiz -c "
SELECT tablename, tableowner
FROM pg_tables
WHERE schemaname = 'public'
ORDER BY tablename;
" 
```
Build and start the updated Parse server
```bash
sudo docker compose config --quiet 
```

```bash
sudo docker compose up -d --build --no-deps parse
```
Check:

```bash
sudo docker compose ps 
```

Create the updated application schema

```bash
sudo docker compose exec -T parse node --check \
  < scripts/setup-schema.js
```
Then execute:
```bash
sudo docker compose exec -T parse node \
  < scripts/setup-schema.js
```

Create all eighteen indexes
```bash
sudo docker compose exec -T db \
  psql -U postgres -d notiz -v ON_ERROR_STOP=1 \
  < scripts/setup-indexes.sql
```

Verify their definitions:
```bash
sudo docker compose exec db psql -U postgres -d notiz -c "
SELECT tablename, indexname, indexdef
FROM pg_indexes
WHERE schemaname = 'public'
  AND starts_with(indexname, 'notiz_')
ORDER BY tablename, indexname;
"
```
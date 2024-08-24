# Postgresql

There is currently one main database being used to store multiple tables. Each table represents and stores data for individual sections of my blog. For example there are tables for:

* Blog Posts
* Self proclaimed Skills data and content
* Worklog and experience

Each table schema entry generally contains it's own id for each entry and then some other fields of data such as blog post title or skill_name etc. 

There are two databases, 1 for the actual app, the other for testing. 

## Docker 

If no instance of postgres and databases are present then we can spin up docker containers containing our databases using Docker 

### Start up postgres in docker container if not present  
docker-compose up -d

Then two containers should be present one for the app another for testing.

- The real database will point to port:5432
- The test database will point to port:5430, however for unit tests, whilst testing endpoints the container will route all requests from port 5432 to port 5430. Please check docker-compose file for DB details.


## Diesel commands

### Set up database table if not present
diesel migration run

## Postgres commands

### Superuser
psql -U postgres

### Logging into the specific databases example commands

```
psql -U myuser -d postgres -h localhost -p 5432
```

```
psql postgres://myuser:mypassword@localhost:5432/postgres
```

```
psql postgres://test:test-password@localhost:5430/test_db
```

### View only a single column for a table
```
SELECT <column name> FROM <table name> 
```

### View all table entries
```
SELECT * FROM <table name> 
```

### Manually create a table within a database 
```
CREATE TABLE <table name> (
 id SERIAL PRIMARY KEY,
 title VARCHAR NOT NULL,
 body TEXT NOT NULL
);
```

### Delete a single entry in a table
```
DELETE FROM <tablename> WHERE id = 1;
```


### Delete a single table
```
DROP TABLE IF EXISTS <table name> CASCADE;
```

### Delete all tables in database
```
DO $$
DECLARE
r RECORD;
BEGIN
-- Loop over all tables
FOR r IN (SELECT tablename FROM pg_tables WHERE schemaname = current_schema()) LOOP
EXECUTE 'DROP TABLE IF EXISTS ' || quote_ident(r.tablename) || ' CASCADE';
END LOOP;
END $$;
```


### Delete all tables in database
```
DO $$
DECLARE
r RECORD;
BEGIN
-- Loop over all tables
FOR r IN (SELECT tablename FROM pg_tables WHERE schemaname = current_schema()) LOOP
EXECUTE 'DROP TABLE IF EXISTS ' || quote_ident(r.tablename) || ' CASCADE';
END LOOP;
END $$;
```

## Create Table commands
```
CREATE TABLE posts (
    id SERIAL PRIMARY KEY,
    post_id VARCHAR NOT NULL,
    title VARCHAR NOT NULL,
    body TEXT NOT NULL,
    created_at TIMESTAMPTZ DEFAULT now()
);
```
```
CREATE TABLE skills (
    id SERIAL PRIMARY KEY,
    skill_id VARCHAR NOT NULL,
    skill_name VARCHAR NOT NULL,
    body TEXT NOT NULL,
    created_at TIMESTAMPTZ DEFAULT now()
);
```
```
CREATE TABLE worklog (
    id SERIAL PRIMARY KEY,
    worklog_id VARCHAR NOT NULL,
    worklog_title VARCHAR NOT NULL,
    body TEXT NOT NULL,
    created_at TIMESTAMPTZ DEFAULT now(),
    updated_at TIMESTAMPTZ DEFAULT now()
);
```


 



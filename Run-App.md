# To run the App

1. Ensure docker containers for postgresql databases are running.

```
docker-compose up -d
```

2. Ensure the tables have been created and postgresql databases is populated with said tables. You can use diesel migrations for this or create the tables manually.

```
diesel migration run
```

3. 
> to compile:
```
cargo build
```
> to run the App:
```
cargo run
```
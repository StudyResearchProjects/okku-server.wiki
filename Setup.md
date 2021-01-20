## Requirements

- Rust
- Docker

## Create a .env file

A `.env` file is required to define application environment
variables.

A script to generate a predefined `.env` file is available at
`bin/dotenv`, if you are running on a Unix based system, feel free
to run:

```shell
bin/dotevn
```

And expect a `.env` file to be generated with values similar to
the `.env.sample` file.

Otherwise copy and paste the contents from the `.env.sample` file
into a `.env` file in the project root directory.

## Running the PostgreSQL instance

A PostgreSQL instance is required to run this project, to accomplish
this is recommended to have Docker installed in your system.

With Docker installed in your system run:

```shell
docker-compose up --build database
```

As well as for the `.env` file creation, a script to run this command is
available at `bin/start-docker`.

When Docker finishes building and running the desired containers, you must
run the respective SQL database migrations. To accomplish this SQLx is
used.

Make sure you have `sqlx-cli installed in your system, if not refer to [Rust SQL
Official Repository](https://github.com/launchbadge/sqlx/tree/master/sqlx-cli).

With `sqlx-cli` ready, you must run migrations with:

```shell
sqlx-cli migrate run
```

## Server

When your database instance is ready and running you must initialize your server,
run `cargo run` to wake up the server.

If everything is fine (and you made use of the `dotenv` script), your Rust server instance
must be available from `http://127.0.0.1:3000` address in your system, as well as the PostgreSQL
instance from Docker at the `http://127.0.0.1:5432` address.

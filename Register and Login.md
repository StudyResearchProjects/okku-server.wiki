## Contents

- [Registering an User](#registering-an-user)
- [Logging in an existing User](#logging-in-an-existing-user)

## Registering an User

Currently Hoth Server provides a REST API for client consumption,
for every request a JWT token is required, in order to have a JWT
token generated you must first register a `User`.

Execute the following cURL request to register an `User`:

```shell
curl -i \
  -X POST \
  -H "Content-Type: application/json" \
  -d '{"name": "elliotanderson", "password": "admin", "email": "user@hoth.com"}' \
  http://127.0.0.1:3000/api/v1/auth/signup
```

The resulting payload must contain your token, and user details such
`id` and `name`.

```json
{
  "token": <token>,
  "user": {
    "id": "e9aade57-6cc1-493b-96da-747b58ed71ec",
    "name": "elliotanderson"
  }
}
```

## Logging in an existing User

If you have an existent `User`, you can use the `login` endpoint to
retrieve your token and consume the API.

Perform the following cURL request to retrieve a new token for the
previously created user `elliotanderson`:

```shell
curl -i -u elliotanderson:admin http://127.0.0.1:3000/api/v1/auth/login
```

You must expect a JSON payload with a property `token` with the corresponding
JWT as a value:

```json
{ "token": <token> }
```

At this point you are ready to consume the API as intended, if you find
any bugs don't hesitate on openning either an Issue or a Pull Request to
the `hoth-server` repository.

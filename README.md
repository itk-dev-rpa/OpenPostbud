# OpenPostbud

## Introduction

OpenPostbud is a web application that makes it possible to do mail merge and mass shipment of
Digital Post and Fjernpost using Kombit's Serviceplatformen.

A shipment can be sent in one of three ways, chosen by the user when the shipment is created:

- **Digital Post**: Sent as Digital Post. Recipients not registered for Digital Post are marked as failed.
- **Fysisk Post**: Sent as physical mail (Fjernprint). The recipient's address must be printed in the
  letter itself so it is visible through the window of the envelope.
- **Digital med fysisk fallback**: Sent as Digital Post if the recipient is registered for it, otherwise
  sent as physical mail. The channel each individual letter was sent through is recorded and shown in the UI.

OpenPostbud can also send NemSMS messages through Serviceplatformen.

OpenPostbud is split into two logical parts: The web app and the task workers.
The web app is the frontend presented to the user. The workers run in separate processes
performing any queued up shipment or registration tasks.

The user documentation (in Danish) is at <https://itk-dev-rpa.github.io/OpenPostbud-docs/>.

## Installation

OpenPostbud comes with a Docker compose file that will install and start all necessary processes.

Remember to create a `.env` file with all needed environment variables.
See below for explanations as well as `.env.example`.

### Install on a new server

Do these steps to install OpenPostbud on a new server:

1. Clone the repository on the server.
2. Copy `.env.example` to `.env`. Set all the variables. See [Environment variables](#environment-variables).
3. Generate a new Fernet key for `database_storage_secret`. Do not use the key from a different installation.

   ```shell
   docker compose run --rm --no-deps app python -c "from cryptography.fernet import Fernet; print(Fernet.generate_key().decode())"
   ```

   The `--no-deps` option prevents the start of `database_migration`, because that service needs the key.
4. Put the Service Platformen certificate in `./certs/`. Set `kombit_cert_path` to the certificate, for example
   `certs/Certificate.pem`.
5. Register the redirect URL of the app on the identity provider. See [Authentication](#authentication).
6. Start the stack with `docker-compose.server.yml`. The `database_migration` service creates `database.db`.
7. Get a login URL for the first admin with `OpenPostbud admin_access` in the `app` container.
8. Add the cron job for the cleanup. See [Cleanup of old data](#cleanup-of-old-data).

The app keeps its data in the root of the checkout:

- `database.db`: the SQLite database.
- `OpenPostbud_document_storage/`: the letters and the attachments of the shipments.
- `failed_messages/`: the messages from the message broker that the worker could not process.

To move an installation to a new server, copy these files and folders. Use the same `database_storage_secret`.
If the key is different, the app cannot decrypt the encrypted columns.

### Gotenberg

OpenPostbud uses [Gotenberg](https://gotenberg.dev/) to convert docx files to pdf.
The Docker compose file starts the `gotenberg` service. The app sends the files to `http://gotenberg:3000`.
Thus, the conversion works only in the Docker compose network.

### Cleanup of old data

The `OpenPostbud database_cleanup` command deletes the shipments and the registration jobs that are older
than their lifetime. Nothing runs this command automatically. On a server, run it from cron:

```shell
0 2 * * * cd /path/to/openpostbud && idc exec app OpenPostbud database_cleanup >> database_cleanup.log 2>&1
```

## Environment variables

### OpenPostbud app

OpenPostbud needs the following environment variables set:

| Name                           | description                                                                | Type                    | Default |
| ------------------------------ | -------------------------------------------------------------------------- | ----------------------- | ------- |
| nicegui_storage_secret         | The secret used to store user session tokens                               | String                  |         |
| database_storage_secret        | The encryption key used to encrypt database columns                        | A valid 128-bit AES key |         |
| client_id                      | OIDC client id                                                             | String                  |         |
| client_secret                  | OIDC client secret                                                         | String                  |         |
| discovery_url                  | OIDC discovery url                                                         | URL                     |         |
| redirect_url                   | OIDC redirect url                                                          | URL                     |         |
| jwt_leeway                     | The number of seconds of leeway for the expiry check of OIDC tokens        | Number                  |         |
| admin_role_name                | The OIDC role that gives admin access                                      | String                  |         |
| user_role_name                 | The OIDC role for users                                                    | String                  |         |
| auth_lifetime_seconds          | How long a user session is valid                                           | integer                 |         |
| shipment_lifetime_days         | How long a shipment should be kept in the database after creation          | integer                 |         |
| registration_job_lifetime_days | How long a registration task should be kept in the database after creation | integer                 |         |
| app_reload                     | Whether the app should reload on code changes                              | boolean                 | False   |

### Workers

The shipment, NemSMS, registration and message broker workers need the following environment variables set.
The NemSMS worker uses the settings of the shipment worker.

| Name                             | description                                                               | Type        | Default |
| -------------------------------- | ------------------------------------------------------------------------- | ----------- | ------- |
| cvr                              | The CVR number of the organisation                                        | String      |         |
| kombit_cert_path                 | Path to the Service Platformen certificate. Absolute or from `/app`       | Path string |         |
| Kombit_test_env                  | Whether to use the test environment of Service Platformen                 | boolean     |         |
| registration_worker_sleep_time   | The number of seconds for the registration worker to idle                 | Integer     |         |
| shipment_worker_sleep_time       | The number of seconds for the shipment worker to idle                     | Integer     |         |
| shipment_worker_delay            | The number of seconds to wait before a new shipment is processed          | Integer     | 300     |
| sender_label                     | The label to set on the sender of Digital Post                            | String      |         |
| physical_mail_forsendelse_type   | The forsendelsestype id agreed with the print provider (Fjernprint)       | Integer     |         |
| message_broker_queue_id          | The UUID of the message broker queue. Get this from the Kombit admin page | UUID        |         |
| message_broker_worker_sleep_time | The number of seconds for the message broker worker to idle               | Integer     |         |

### API

| Name                       | description                                            | Type    | Default |
| -------------------------- | ------------------------------------------------------ | ------- | ------- |
| api_jwt_secret             | Secret for signing JWT auth tokens                     | String  |         |
| api_token_lifetime_seconds | The number of seconds for a JWT auth token to be valid | Integer | 3600    |

## Commandline interface (CLI)

OpenPostbud adds a command line executable called `OpenPostbud`.
Use `OpenPostbud -h` to see help information about the CLI.

## Database

OpenPostbud uses SQLite and it creates an SQLite database in the current working directory called `database.db`.

Some sensitive columns in the database are encrypted using AES.

## Authentication

The OpenPostbud web app uses OIDC to authenticate users.

Admins can use the CLI command `OpenPostbud admin_access` to get a single-use login URL.

## Development

### Database migrations

If you need to alter the database schema when developing a new feature you need to add a migration step to the automatic
migration tool. Migration files are located in `src\OpenPostbud\database\migrations\sql`. Please name your new migration
file `XXX_Descriptive_name.sql` where 'XXX' is replaced by the next number in the sequence.
The migration file should only contain valid sql statements. Multiple statements are separated by two blank lines.

Please don't change existing migration files as this will break existing server setups. The migration tool keeps
a checksum of every migration file to avoid database drift.

Migrations are automatically applied when the Docker compose file is run.

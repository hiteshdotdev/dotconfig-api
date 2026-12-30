# dotconfig-api

A small Flask REST API backed by MySQL, deployed to AWS with Terraform from [dotconfig-infra](https://github.com/hiteshdotdev/dotconfig-infra).

- Creates a table, inserts records and lists them as JSON
- Serves a small HTML page at `/` that calls the same API
- Exposes `/health`, which the AWS load balancer uses as its health check
- Reads all settings from environment variables, with `.env` support
- Uses [uv](https://docs.astral.sh/uv/) for packaging, locked dependencies and running the app

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/ui-dark.png">
  <img src="docs/images/ui-light.png" width="560" alt="The page served at /, showing a green health status, a form to insert a name, two records and the list of endpoints">
</picture>

## Request flow

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/request-flow-dark.svg">
  <img src="docs/images/request-flow-light.svg" alt="On AWS, the client resolves the domain through Route 53 and calls a load balancer on port 80 or 443. The load balancer forwards to the Flask app on EC2 port 8080 and checks /health. The create_table, insert_record and data routes query RDS MySQL on port 3306. The UI and health routes do not use the database.">
</picture>

HTTPS ends at the load balancer, which talks to Flask over plain HTTP. Each database route opens its own MySQL connection, runs one statement and closes the connection.

## Setup

Requires uv and a MySQL server with an existing database.

```bash
cp .env.example .env   # then fill in your database details
uv run dotconfig-api
```

uv creates `.venv` and installs the locked dependencies on first run, so there is no virtualenv to create or activate.

With the port from `.env.example`, the app is at <http://localhost:8080>. Open `/create_table` once before you use the other database routes.

### Configuration

Configuration is read from environment variables, loaded from `.env` if present. Variables that are already set take precedence over `.env`.

| Variable | Required | Description |
| --- | --- | --- |
| `DB_HOST` | yes | MySQL / RDS endpoint |
| `DB_PORT` | no | MySQL port (default `3306`) |
| `DB_USER` | yes | Database username |
| `DB_PASSWORD` | yes | Database password |
| `DB_NAME` | yes | Database name |
| `FLASK_DEBUG` | no | `1` to enable debug mode (default off) |
| `APP_PORT` | no | Port the API listens on (default `8000`; `.env.example` sets `8080`) |

The app does not start if a required variable is missing.

## API reference

| Method | Path | Purpose | Request body | Success response |
| --- | --- | --- | --- | --- |
| GET | `/` | HTML page | none | `200`, HTML |
| GET | `/health` | Check that the app is running; does not check MySQL | none | `200`, text `Up & Running` |
| GET | `/create_table` | Create `example_table` if it does not exist | none | `200`, text `Table created successfully` |
| POST | `/insert_record` | Insert one record | JSON `{"name": "..."}` | `200`, text `Record inserted successfully` |
| GET | `/data` | List all records | none | `200`, JSON array of `id` and `name` |

`example_table` has an auto-increment `id` and a required `name` of up to 255 characters.

Errors use Flask's default HTML error pages:

| Status | When |
| --- | --- |
| `400` | `/insert_record` gets malformed JSON |
| `415` | `/insert_record` is called without `Content-Type: application/json` |
| `500` | `name` is missing, null or too long; MySQL cannot be reached; the table does not exist; or `/data` is called while the table is empty |

### Examples

```bash
curl http://localhost:8080/health
# Up & Running

curl http://localhost:8080/create_table
# Table created successfully

curl -X POST http://localhost:8080/insert_record \
  -H 'Content-Type: application/json' \
  -d '{"name": "alice"}'
# Record inserted successfully

curl http://localhost:8080/data
# [{"id":1,"name":"alice"}]
```

## Deployment

The AWS infrastructure is in a separate repository, [dotconfig-infra](https://github.com/hiteshdotdev/dotconfig-infra). A [GitHub Actions workflow](https://github.com/hiteshdotdev/dotconfig-infra/blob/main/.github/workflows/infra-setup.yml), started by hand, runs Terraform to plan, apply or destroy it.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/deployment-dark.svg">
  <img src="docs/images/deployment-light.svg" alt="A manual GitHub Actions run starts Terraform, which creates RDS MySQL and an EC2 instance. On first boot the instance installs uv, clones this repository, writes .env with the database address and credentials, and starts the app in the background.">
</picture>

Terraform defines:

- A VPC with two public and two private subnets across two availability zones
- One `t3.micro` EC2 instance in a public subnet, running this app on port 8080
- An RDS MySQL instance in the private subnets, reachable on port 3306 only from the public subnets
- An Application Load Balancer on ports 80 and 443, with an ACM certificate and a Route 53 alias record

The instance sets itself up with [`ec2_install.sh`](https://github.com/hiteshdotdev/dotconfig-infra/blob/main/template/ec2_install.sh). The database username, password and name come from GitHub Actions secrets, and the address comes from the RDS resource. The script writes them to `.env` with mode `600`.

The script clones `main` on first boot only, so a push to this repository does not update a running instance.

## Design decisions

| Decision | Reason |
| --- | --- |
| Settings come from the environment | The same code runs locally and on EC2; only `.env` differs |
| Required settings are read at startup | A missing variable stops the app immediately instead of failing on the first query |
| `create_app()` factory with a blueprint | Settings load when the app is created, not on import, and routes stay separate from setup |
| `/health` does not query MySQL | A database outage does not make the load balancer mark the instance unhealthy |
| Inserts use a parameterized query | The `name` value is never joined into the SQL string |
| The page adds records with `textContent` | Stored names are shown as text, not run as HTML |
| `uv.lock` is committed | Local and EC2 installs use the same dependency versions |

## Layout

```
src/dotconfig_api/
├── __init__.py   # create_app() factory and the dotconfig-api entry point
├── db.py         # MySQL connection
├── routes.py     # API and UI routes
└── templates/    # UI served at /
docs/images/      # README diagrams and screenshots
```

Dependencies are declared in `pyproject.toml` and pinned in `uv.lock`.

## Current limits

- No automated tests, CI for this repository or container image
- No authentication, so anyone who can reach the API can read and insert records
- Runs on Flask's development server, not a production WSGI server
- `GET /create_table` changes the database, and there are no update or delete routes
- No input validation beyond JSON parsing, no pagination and no connection pooling
- `GET /data` returns `500` while the table is empty, so the page shows a loading error until the first insert
- On EC2, the app is a background process with no service manager, so it does not restart after a crash or reboot

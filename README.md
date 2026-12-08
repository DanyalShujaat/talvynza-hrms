# Talvynza HRMS

A workspace for employee records, recruitment, attendance, leave, payroll, and workplace requests. Administrators manage the organization, managers review their teams, and employees use My Space for their own records and requests.

![Talvynza administrator dashboard showing workforce metrics and pending work](apps/web/shots/admin_home.png)

## Run the demo

Install Python 3.12 and Node.js 22.12 or newer. From the repository root, create the virtual environment and install the web dependencies.

```sh
python -m venv apps/api/.venv
npm --prefix apps/web ci
```

On Windows in PowerShell:

```powershell
apps/api/.venv/Scripts/python.exe -m pip install -e "./apps/api[dev]"
apps/api/.venv/Scripts/python.exe scripts/run_demo.py
```

On macOS or Linux:

```sh
apps/api/.venv/bin/python -m pip install -e './apps/api[dev]'
apps/api/.venv/bin/python scripts/run_demo.py
```

Open <http://localhost:5180>. The demo creates fictional accounts and saves its SQLite database, uploads, and logs in `.local/demo`. Run the same command to reopen it.

For the container-based development stack, copy [.env.example](.env.example) to `.env`, set the local secrets, and run `docker compose up --build`. The web app listens on port 8080.

## Project guide

| Guide | What it covers |
| --- | --- |
| [Product workflows](docs/product/workflows.md) | Onboarding, attendance, requests, payroll, and offboarding |
| [Business rules](docs/product/business-rules.md) | Validation and state changes |
| [Permission matrix](docs/product/permission-matrix.md) | Access by role |
| [System design](docs/architecture/system-design.md) | Application boundaries, data ownership, and production |
| [Security and privacy](docs/architecture/security-privacy.md) | Tenant isolation, authentication, and sensitive data |
| [Database relationships](docs/database/erd.md) | Key records and their relationships |
| [API schema](docs/api/openapi.json) | Request and response contracts |
| [Known limitations](docs/product/known-limitations.md) | Supported workflows and open gaps |
| [Changelog](CHANGELOG.md) | Releases and changes |

The [API](apps/api) uses FastAPI, SQLAlchemy, and Alembic. The [web app](apps/web) uses React, TypeScript, and Vite. Shared API types live in [packages/shared-types](packages/shared-types).

## Verify changes

Run the API tests from `apps/api` with the virtual environment's Python using `python -m pytest -q`. From the repository root, run the web unit tests and build.

```sh
npm --prefix apps/web test
npm --prefix apps/web run build
```

For browser tests, run `npx playwright install chromium` and `npm run e2e` from `apps/web`. See the [testing guide](docs/product/testing.md) for configuration and test coverage.

## Production

Vercel serves the web app and forwards `/api/*` to the API on Railway. The API container applies Alembic migrations before startup. Keep production configuration in the hosting environments. See the [release sequence](docs/architecture/system-design.md#production-and-release).

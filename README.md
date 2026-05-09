# Atlas — Personal Finance (local Docker app)

A self-hosted personal finance app: a static UI (`frontend/index.html`) served by a
small **FastAPI** backend, packaged in a single Docker container. Runs locally
on SQLite, deploys to Azure Container Apps with managed Postgres.

## Run locally

Requires Docker Desktop.

```powershell
# 1. Create a .env from the template and fill in the secrets:
Copy-Item .env.example .env

# 2. Generate a bcrypt hash for your password (paste into ATLAS_PASSWORD_HASH):
docker compose run --rm --entrypoint python atlas hash_password.py

# 3. Generate a session secret (paste into ATLAS_SECRET_KEY):
python -c "import secrets;print(secrets.token_urlsafe(48))"

# 4. Start it:
docker compose up --build -d
```

Then open <http://localhost:8000> and log in with `ATLAS_USER` / your password.
API docs: <http://localhost:8000/docs>.

## Stop / start

```powershell
docker compose down       # stop (data is preserved in the volume)
docker compose up -d      # start in background
```

## Where is my data?

Inside the Docker named volume `atlas-data`, mounted at `/data` in the container
as `atlas.db` (SQLite). Inspect or back it up with:

```powershell
docker run --rm -v atlas-data:/data -v ${PWD}:/backup alpine `
  sh -c "cp /data/atlas.db /backup/atlas.db.backup"
```

To wipe all data:

```powershell
docker compose down -v
```

## Project layout

```
Dockerfile
docker-compose.yml
backend/
  main.py            # FastAPI app + REST routes + static serving
  models.py          # SQLModel tables: Account, Holding, Transaction, Contact
  requirements.txt
frontend/
  index.html         # the UI (your existing design)
  app.js             # bootstrap: loads data from /api, exposes window.AtlasAPI
```

## REST API (CRUD)

For each resource: `accounts`, `holdings`, `transactions`, `contacts`.

| Method | Path                       | Purpose          |
|--------|----------------------------|------------------|
| GET    | `/api/{resource}`          | list             |
| POST   | `/api/{resource}`          | create           |
| GET    | `/api/{resource}/{id}`     | read             |
| PUT    | `/api/{resource}/{id}`     | update           |
| DELETE | `/api/{resource}/{id}`     | delete           |

From the browser devtools console you can also use:

```js
await AtlasAPI.list("accounts")
await AtlasAPI.create("accounts", { name: "Test", balance: 100 })
```

## Development without Docker (optional)

```powershell
cd backend
python -m venv .venv; .\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
$env:ATLAS_DATA_DIR = "$PWD\..\data"
uvicorn main:app --reload --port 8000
```

## Notes

- The app listens only on `localhost:8000`; do **not** expose it to the
  public internet without adding authentication.

## Deploy to Azure Container Apps

The script in [`infra/deploy-azure.ps1`](infra/deploy-azure.ps1) provisions a
complete environment: resource group, Azure Container Registry (the image is
built in the cloud — no local push needed), **Postgres Flexible Server**,
Container Apps environment, and an Atlas Container App with HTTPS ingress and
secrets injected as env vars.

### Prerequisites

- [Azure CLI](https://learn.microsoft.com/cli/azure/install-azure-cli) (`az login` once)
- PowerShell 7+ (`pwsh`)
- Python with `passlib[bcrypt]` installed locally (used by the script to hash
  your password before sending it to Azure):
  ```powershell
  pip install "passlib[bcrypt]"
  ```

### Deploy

```powershell
pwsh ./infra/deploy-azure.ps1
```

The script will:
1. Create resource group `atlas-rg` in `westeurope` (override with `-Location`).
2. Provision a Burstable B1ms Postgres Flexible Server + `atlas` database.
3. Build the Docker image inside Azure Container Registry.
4. Create a Container Apps environment and deploy the app with HTTPS.
5. Prompt you for the Atlas login password and store its bcrypt hash as a secret.
6. Print the public `https://...azurecontainerapps.io` URL.

### Updating after code changes

```powershell
# Re-build and roll out a new revision:
az acr build -r <your-acr-name> -t atlas:latest .
az containerapp update -n atlas -g atlas-rg --image <your-acr-name>.azurecr.io/atlas:latest
```

### Tear it all down

```powershell
az group delete -n atlas-rg --yes --no-wait
```

### Cost note

The defaults (B1ms Postgres + 1 Container App replica) run roughly in the
"few tens of dollars per month" range; verify with the Azure pricing
calculator for your region. Stop the Postgres server when not in use to
reduce cost:

```powershell
az postgres flexible-server stop -g atlas-rg -n <your-pg-server-name>
```

# Install Traccar and Traccar React together

This guide sets up Traccar, PostgreSQL, the Traccar React API, and the React web app on one Ubuntu host using Docker Compose. It was verified on Ubuntu 24.04 under WSL 2. The whole application stack is built and started together with one Compose command.

The example pins Traccar to `6.16.0`, the version used in that test, and uses the .NET 9 runtime required by the current API project. Check the versions used by the release you are installing before changing either pin. .NET 9 support ends on November 10, 2026; plan to move to a supported .NET release before keeping this setup in long-term service. See the [official .NET support policy](https://dotnet.microsoft.com/en-us/platform/support/policy/dotnet-core).

This is a same-host HTTP smoke-test setup. The published web ports bind to loopback, so they are reachable from a browser on that machine (and from Windows through WSL localhost forwarding). The guide does not open tracker protocol ports or configure tracking devices. Before exposing a service to other machines or the internet, configure HTTPS, firewall rules, backups, and the tracker ports required by your devices.

## What the stack contains

```text
Browser -> Nginx web container
             /api/                 -> Traccar :8082
             /traccar-react-api/   -> Traccar React API :5124

PostgreSQL container
  traccar database                 -> Traccar
  traccar_react_api database        -> Traccar React API
```

Both applications use separate databases and database roles in one PostgreSQL container. Docker named volumes preserve the databases and Traccar files when containers are rebuilt or stopped.

## 1. Prepare Ubuntu

Use Ubuntu 24.04 on a Linux host. For WSL 2, install Ubuntu from PowerShell if needed:

```powershell
wsl --install --distribution Ubuntu-24.04
```

Open Ubuntu and confirm systemd is running:

```bash
ps -p 1 -o comm=
```

If the output is not `systemd`, enable it in WSL and restart the distribution:

```bash
sudo tee /etc/wsl.conf >/dev/null <<'EOF'
[boot]
systemd=true
EOF
```

Then run `wsl --shutdown` in PowerShell, reopen Ubuntu, and check again. Skip the WSL-specific steps when installing directly on Linux.

Install Git and the small tools used in the following commands:

```bash
sudo apt update
sudo apt install -y ca-certificates curl git jq openssl python3
```

Install Docker Engine and the Docker Compose plugin by following Docker's current [Ubuntu installation guide](https://docs.docker.com/engine/install/ubuntu/). Start Docker and verify Compose:

```bash
sudo systemctl enable --now docker
sudo docker run --rm hello-world
sudo docker compose version
```

Use a single Docker Engine for the test. If Docker Desktop WSL integration is already connected to this Ubuntu distribution, choose whether to use that engine or the Ubuntu Docker Engine before proceeding; mixing engines makes containers and ports appear to vanish between commands.

## 2. Get the source and create a private environment file

Keep the deployment in the Linux home directory, not under `/mnt/d`:

```bash
mkdir -p ~/docker/vehicle
cd ~/docker/vehicle
git clone --branch master --single-branch https://github.com/Danvanf/Traccar-React.git traccar-react
mkdir -p deploy
cd deploy
```

Generate unique passwords and a 32-byte API credential-encryption key. This example creates a first-admin name in the requested `FirstUser` plus timestamp format. It makes the initial password from three distinct four-letter words in the lead extract of Wikipedia's Solar System article, with periods between them and the first word capitalized. The app's normal user accounts are managed after login; these values only bootstrap the first administrator on a new application database.

```bash
set -euo pipefail
timestamp_ms="$(date +%s%3N)"
app_admin_username="FirstUser${timestamp_ms: -5}"
app_admin_password="$(curl -fsSL --retry 2 --connect-timeout 10 \
  -A 'TraccarReactInstaller/1.0' \
  https://en.wikipedia.org/api/rest_v1/page/summary/Solar_System |
  python3 -c 'import json,re,secrets,sys
data=json.load(sys.stdin)
words=[]
for word in re.findall(r"(?<![A-Za-z])[A-Za-z]{4}(?![A-Za-z])", data.get("extract", "")):
    normalized=word.lower()
    if normalized not in words:
        words.append(normalized)
if len(words) < 3:
    raise SystemExit("The Solar System article did not provide three distinct four-letter words.")
picked=secrets.SystemRandom().sample(words, 3)
print(picked[0].capitalize()+"."+picked[1]+"."+picked[2])')"
traccar_db_password="$(openssl rand -hex 24)"
api_db_password="$(openssl rand -hex 24)"
api_credential_key="$(openssl rand -base64 32 | tr -d '\n')"

cat > .env <<EOF
TRACCAR_VERSION=6.16.0
TRACCAR_DB_PASSWORD=$traccar_db_password
TRACCAR_REACT_API_DB_PASSWORD=$api_db_password
APP_ADMIN_USERNAME=$app_admin_username
APP_ADMIN_PASSWORD=$app_admin_password
TRACCAR_REACT_API_CREDENTIAL_KEY=$api_credential_key
EOF
chmod 600 .env
```

Keep `.env` private and back it up securely. It contains database passwords, the initial application admin password, and the credential-encryption key. The encryption key must remain available with database backups that contain encrypted provider credentials; losing it makes those credentials unreadable. Do not commit `.env` or put it into a Docker image.

## 3. Add the local Docker build files

These files are deployment helpers. They are created in the Linux checkout and are not part of the application source.

From `~/docker/vehicle/traccar-react`, create the API Dockerfile:

```bash
cd ~/docker/vehicle/traccar-react
cat > Dockerfile.first-test-api <<'EOF'
FROM mcr.microsoft.com/dotnet/sdk:9.0 AS build
WORKDIR /src
COPY backend/TraccarReact.Api/TraccarReact.Api.csproj backend/TraccarReact.Api/
RUN dotnet restore backend/TraccarReact.Api/TraccarReact.Api.csproj
COPY backend/TraccarReact.Api/ backend/TraccarReact.Api/
RUN dotnet publish backend/TraccarReact.Api/TraccarReact.Api.csproj \
    -c Release -o /app/publish --no-restore

FROM mcr.microsoft.com/dotnet/aspnet:9.0 AS runtime
WORKDIR /app
ENV ASPNETCORE_URLS=http://+:5124
EXPOSE 5124
COPY --from=build /app/publish .
ENTRYPOINT ["dotnet", "traccar_react_api.dll"]
EOF
```

Create the frontend Dockerfile:

```bash
cat > Dockerfile.first-test-web <<'EOF'
FROM node:22-alpine AS build
WORKDIR /src
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM nginx:alpine
COPY nginx.first-test.conf /etc/nginx/conf.d/default.conf
COPY --from=build /src/dist /usr/share/nginx/html
EXPOSE 80
EOF
```

Create the Nginx same-origin proxy. The browser uses `/api` for Traccar and `/traccar-react-api` for the application API:

```bash
cat > nginx.first-test.conf <<'EOF'
map $http_upgrade $connection_upgrade {
    default upgrade;
    '' close;
}

server {
    listen 80;
    server_name _;
    root /usr/share/nginx/html;
    index index.html;

    location /api/ {
        proxy_pass http://traccar:8082/api/;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection $connection_upgrade;
    }

    location /traccar-react-api/ {
        proxy_pass http://traccar-react-api-api:5124/;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    location / {
        try_files $uri $uri/ /index.html;
    }
}
EOF
```

Exclude local build output and repository metadata from Docker build contexts:

```bash
cat > .dockerignore <<'EOF'
.git
node_modules
dist
.artifacts
backend/**/bin
backend/**/obj
EOF
```

Check that the source checkout contains the API project before continuing:

```bash
test -f backend/TraccarReact.Api/TraccarReact.Api.csproj \
  && echo "API project found" \
  || echo "API project is missing; update the source checkout before building"
```

## 4. Create the complete Compose stack

Create `~/docker/vehicle/deploy/compose.yaml`:

```bash
cd ~/docker/vehicle/deploy
cat > compose.yaml <<'EOF'
services:
  database:
    image: timescale/timescaledb:latest-pg17
    restart: unless-stopped
    environment:
      POSTGRES_DB: traccar
      POSTGRES_USER: traccar
      POSTGRES_PASSWORD: ${TRACCAR_DB_PASSWORD:?Set TRACCAR_DB_PASSWORD in .env}
      TRACCAR_REACT_API_DB_PASSWORD: ${TRACCAR_REACT_API_DB_PASSWORD:?Set TRACCAR_REACT_API_DB_PASSWORD in .env}
      TIMESCALEDB_TELEMETRY: "off"
    volumes:
      - database-data:/var/lib/postgresql/data
      - ../traccar-react/scripts/docker_init_traccar_react_api_db.sh:/docker-entrypoint-initdb.d/10-create-traccar-react-api-db.sh:ro
      - ../traccar-react/scripts:/traccar-react-api-bootstrap:ro
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -h 127.0.0.1 -U traccar -d traccar"]
      interval: 5s
      timeout: 5s
      retries: 20

  traccar:
    image: traccar/traccar:${TRACCAR_VERSION:?Set TRACCAR_VERSION in .env}
    restart: unless-stopped
    depends_on:
      database:
        condition: service_healthy
    environment:
      CONFIG_USE_ENVIRONMENT_VARIABLES: "true"
      DATABASE_DRIVER: org.postgresql.Driver
      DATABASE_URL: jdbc:postgresql://database:5432/traccar
      DATABASE_USER: traccar
      DATABASE_PASSWORD: ${TRACCAR_DB_PASSWORD:?Set TRACCAR_DB_PASSWORD in .env}
    volumes:
      - traccar-data:/opt/traccar/data
      - traccar-logs:/opt/traccar/logs
    ports:
      - "127.0.0.1:8092:8082"
    healthcheck:
      test: ["CMD", "wget", "-q", "--spider", "http://127.0.0.1:8082/api/health"]
      interval: 20s
      timeout: 5s
      start_period: 90s
      retries: 10

  traccar-react-api-api:
    build:
      context: ../traccar-react
      dockerfile: Dockerfile.first-test-api
    restart: unless-stopped
    depends_on:
      database:
        condition: service_healthy
    environment:
      ASPNETCORE_ENVIRONMENT: Production
      ASPNETCORE_URLS: http://+:5124
      ConnectionStrings__TraccarReactApi: "Host=database;Port=5432;Database=traccar_react_api;Username=traccar_react_api;Password=${TRACCAR_REACT_API_DB_PASSWORD}"
      TraccarReactApi__Auth__Username: ${APP_ADMIN_USERNAME:?Set APP_ADMIN_USERNAME in .env}
      TraccarReactApi__Auth__Password: ${APP_ADMIN_PASSWORD:?Set APP_ADMIN_PASSWORD in .env}
      TraccarReactApi__Auth__AllowUnauthenticatedDevelopment: "false"
      TraccarReactApi__CredentialEncryption__ActiveKeyId: first-test
      TraccarReactApi__CredentialEncryption__Keys__first-test: ${TRACCAR_REACT_API_CREDENTIAL_KEY:?Set TRACCAR_REACT_API_CREDENTIAL_KEY in .env}
      Traccar__BaseUrl: http://traccar:8082
      TraccarReactApi__Email__Provider: Disabled
      TraccarReactApi__Sms__Provider: Disabled
    expose:
      - "5124"

  web:
    build:
      context: ../traccar-react
      dockerfile: Dockerfile.first-test-web
    restart: unless-stopped
    depends_on:
      traccar:
        condition: service_healthy
      traccar-react-api-api:
        condition: service_started
    ports:
      - "127.0.0.1:8089:80"

volumes:
  database-data:
  traccar-data:
  traccar-logs:
EOF
```

The database initialization script creates the separate `traccar_react_api` database and least-privilege role, then applies the core application tables and user/access tables. It runs automatically the first time the database volume is initialized. No manual SQL setup is needed for a clean install.

## 5. Build and start both applications

Validate the configuration and start the entire stack from the deploy directory:

```bash
cd ~/docker/vehicle/deploy
sudo docker compose --env-file .env config --quiet
sudo docker compose --env-file .env up -d --build
sudo docker compose --env-file .env ps
```

The initial build downloads the container images, restores the .NET and npm dependencies, builds the API and frontend, initializes the databases, and then starts all four services. It can take several minutes. Follow startup logs with:

```bash
sudo docker compose --env-file .env logs --tail 100 database traccar traccar-react-api-api web
```

Confirm both HTTP health endpoints:

```bash
curl -fsS http://127.0.0.1:8092/api/health
curl -fsS http://127.0.0.1:8089/traccar-react-api/health
```

Open the applications in a browser on the same machine:

- Traccar React: <http://localhost:8089>
- Traccar: <http://localhost:8092>

Register the first Traccar user in Traccar's own first-run screen. Sign in to Traccar React with `APP_ADMIN_USERNAME` and `APP_ADMIN_PASSWORD` from `.env`. These are separate accounts; registering with Traccar does not create a Traccar React account.

The API environment admin values bootstrap the first administrator only when the application database has no user. They do not reset an existing user's password on a restart. After login, manage normal accounts in **Settings > Users and Groups**.

If you need to retrieve the initial Traccar React login later, the username and password are in `~/docker/vehicle/deploy/.env`:

```bash
grep -E '^(APP_ADMIN_USERNAME|APP_ADMIN_PASSWORD)=' ~/docker/vehicle/deploy/.env
```

## 6. Preserve and troubleshoot the installation

Start the stack after a host or WSL restart:

```bash
cd ~/docker/vehicle/deploy
sudo systemctl start docker
sudo docker compose --env-file .env up -d
```

Stop containers while keeping all data:

```bash
sudo docker compose --env-file .env down
```

Do not use `docker compose down -v` unless you intend to permanently delete both databases and Traccar's stored files.

The PostgreSQL image applies its initial password only when creating an empty database volume. If `.env` is changed later, the stored database-role passwords do not change automatically. This guide uses a new volume and matching generated values; for an existing volume, keep the original `.env` or deliberately update both role passwords before restarting the API and Traccar. Never delete a volume just to correct a password mismatch.

If you intentionally changed the values in `.env` and the database is healthy, this updates both database roles in place without deleting data. Run it from `~/docker/vehicle/deploy`:

```bash
sudo docker compose --env-file .env up -d database
sudo docker compose --env-file .env exec -T database \
  sh -c 'psql -U "$POSTGRES_USER" -d "$POSTGRES_DB" -v ON_ERROR_STOP=1' <<'SQL'
\getenv traccar_password POSTGRES_PASSWORD
\getenv api_password TRACCAR_REACT_API_DB_PASSWORD
ALTER ROLE traccar PASSWORD :'traccar_password';
ALTER ROLE traccar_react_api PASSWORD :'api_password';
SQL
sudo docker compose --env-file .env up -d
```

If the API log reports `password authentication failed` for `traccar_react_api`, inspect the database and `.env` configuration. An optional message that `libgssapi_krb5.so.2` is missing can occur in the API container and is separate from a PostgreSQL password rejection; see the [Npgsql security documentation](https://www.npgsql.org/doc/security.html).

For an existing deployment that uses Traccar already, use the [Traccar React API Docker deployment guide](https://github.com/Danvanf/Traccar-React/blob/master/TRACCAR_REACT_API_DOCKER_DEPLOYMENT.md) instead. That guide joins the API to existing Traccar and database services; it does not recreate them.

## References

- [Docker Engine installation on Ubuntu](https://docs.docker.com/engine/install/ubuntu/)
- [Traccar Docker image and configuration](https://www.traccar.org/docker/)
- [Traccar quick start and first login](https://www.traccar.org/quick-start/)
- [Microsoft WSL systemd instructions](https://learn.microsoft.com/en-us/windows/wsl/systemd/)
- [.NET release support policy](https://dotnet.microsoft.com/en-us/platform/support/policy/dotnet-core)

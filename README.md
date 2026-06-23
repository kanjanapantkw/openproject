# OpenProject Deployment

## Requirements

* Docker
* Docker Compose

## Project Structure

```text
openprojectINNODT/
├── docker-compose.yml
├── .env
└── README.md
```

## Initial Setup

Create `.env` file:

```env
HOST_NAME=SERVER_IP:8080
SECRET_KEY_BASE=<secret_key>
```

Generate `SECRET_KEY_BASE`:

```bash
openssl rand -hex 64
```

## Start Service

```bash
docker compose up -d
```

## Stop Service

```bash
docker compose down
```

## View Logs

```bash
docker compose logs -f
```

## Verify Running Containers

```bash
docker compose ps
```

## Access Application

Open the browser and navigate to:

```text
http://SERVER_IP:8080
```

Examples:

```text
http://localhost:8080
http://192.168.1.100:8080
```

## Default Login

Username:

```text
admin
```

Password:

```text
admin
```

(If the password has been changed, use the credentials provided by the system administrator.)

## Restart After Configuration Changes

```bash
docker compose down
docker compose up -d
```

## Troubleshooting

### Check container status

```bash
docker compose ps
```

### View OpenProject logs

```bash
docker compose logs openproject -f
```

### View database logs

```bash
docker compose logs db -f
```

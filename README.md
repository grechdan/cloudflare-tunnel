# Cloudflare Tunnel

A simple Cloudflare Tunnel setup managed with container.

## Files

- `compose.yml` - Compose configuration for the Cloudflare Tunnel service.
- `.env.example` - Example environment variables.
- `.env` - Local environment variables (do not commit).

## Requirements

- Access to the external network `local-apps`

The Cloudflare Tunnel container is configured to join an external network called `local-apps`. This lets the tunnel reach other local containers and services on that shared network without compose creating or owning the network itself.

Create the external network once if it does not already exist:

With Docker:
```bash
docker network create local-apps
```

With Podman:
```bash
podman network create local-apps
```

## Configuration

1. Copy the example environment file:
   ```bash
   cp .env.example .env
   ```
2. Update `.env` with your Cloudflare credentials and tunnel settings.
3. Start the tunnel:
   ```bash
   docker compose -f compose.yml up -d
   # or with Podman:
   podman compose -f compose.yml up -d
   ```
4. Stop the tunnel:
   ```bash
   docker compose -f compose.yml down
   # or with Podman:
   podman compose -f compose.yml down
   ```

## Notes

- Keep secrets out of version control by using `.env` and not committing it.
- Customize `compose.yml` as needed for your Cloudflare Tunnel configuration.

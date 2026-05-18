# Remux Setup Guide

## Prerequisites

Remux is packaged as a Docker container. If you haven't already, [install Docker](https://docs.docker.com/) on your server.

---

## Step 1: Create the Docker Compose File

Create a `docker-compose.yml` file with the following configuration:

```yaml
services:
  remux:
    image: ghcr.io/lostb1t/remux:nightly
    ports:
      - "3000:3000"                    # Change the left port if 3000 is already in use
    environment:
      - PUID=1000                       # Replace with your user ID (run 'id -u' to check)
      - PGID=1000                       # Replace with your group ID (run 'id -g' to check)
    volumes:
      - ./remux/data:/data
    devices:
      - /dev/dri:/dev/dri               # Required for hardware acceleration/transcoding
    group_add:
      - "105"                           # Replace with your render group (run 'getent group render')
    security_opt:
      - seccomp:unconfined
    restart: unless-stopped
```

### Configuration Notes

| Setting | Purpose |
|---------|---------|
| `image: nightly` | Remux is actively developed; use `:latest` for stability instead |
| `PUID / PGID` | Ensures correct file permissions; run `id -u` and `id -g` to get your values |
| `/dev/dri` | Enables GPU hardware acceleration for transcoding |
| `group_add: "105"` | GPU access group; run `getent group render` to verify the correct group ID |

---

## Step 2: Start the Container

Pull the container image and start the service:

```bash
docker compose up -d
```

The Remux dashboard will be accessible at `http://localhost:3000` (or your custom port).

---

## Step 3: Initial Setup Wizard

### 1. Set Your Server Name
Enter a name for your Remux instance. This identifies your server.

### 2. Create Your Admin Account
Set up your admin credentials for dashboard access.

### 3. Click Finish
You'll be redirected to the main dashboard.

---

## Step 4: Connect AIOStreams Addon

### Add the Addon

1. From the left sidebar, click **Addons**
2. Click **New Addon**
3. Select **Stremio Addon** and click **Configure**

### Configure AIOStreams

1. **Name:** Change to `AIOStreams` (or your preferred name)
2. **Manifest URL:** Paste your AIOStreams `manifest.json` URL
   - Example: `https://aiostreams.elfhosted.com/manifest.json`
3. Click **Create**

The addon will now appear in your addons list.

---

## Step 5: Test Playback

1. Click **Jellyfin Web** in the bottom of the left sidebar
   - This launches the bundled web player
2. Click the **search icon** in the top-right corner
3. Search for content (movie, TV show, etc.)
4. Attempt playback

You should see search results from AIOStreams and playback should work.

✅ **Congratulations!** Your Remux setup is complete.

---

## Troubleshooting

### "Can't access the dashboard"
- Verify the container is running: `docker ps | grep remux`
- Check port mappings: `docker port remux`
- Ensure your firewall allows access to port 3000

### "No playback available"
- Verify AIOStreams is properly configured and your Debrid token is valid
- Check Remux logs: `docker logs remux`

### "Hardware acceleration not working"
- Verify your GPU group ID is correct: `getent group render`
- Check that `/dev/dri` is accessible to the container

---

## Next Steps

- Add more Stremio addons as needed
- Configure user accounts and access controls
- Set up remote access with a reverse proxy (nginx, Cloudflare Tunnel, etc.)
- Explore Remux media library features

---

## Useful Commands

```bash
# View logs
docker logs remux

# Restart the container
docker compose restart remux

# Stop the container
docker compose down

# Update to latest version
docker compose pull && docker compose up -d
```

---

## Need Help?

- 📖 **Remux Docs:** Check the official Remux repository
- 🐛 **Report Issues:** GitHub issues page
- 💬 **Community:** Stremio and Remux Discord communities
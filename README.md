# Plex & qBittorrent with ProtonVPN Docker Compose

A unified Docker Compose setup that combines qBittorrent with ProtonVPN and Plex Media Server for a complete media downloading and hosting solution.

## Features

- **qBittorrent**: Torrent client with web interface
- **ProtonVPN**: Secure VPN connection via Gluetun
- **Plex Media Server**: Stream your downloaded content
- **Shared Storage**: Seamless integration between download and media directories
- **Auto-Updates**: Watchtower keeps containers updated
- **Customizable Paths**: Configure storage locations via environment variables
- **Safe Startup**: qBittorrent waits for VPN connection before starting
- **Health Monitoring**: Built-in health checks ensure VPN is connected

## Quick Setup

### 1. Clone or Download

```bash
git clone <this-repo> plex-qbit-stack
cd plex-qbit-stack
```

### 2. Configure Environment

```bash
cp .env.example .env
```

Edit `.env` with your settings:

```bash
# Required: Get from ProtonVPN account
WIREGUARD_PRIVATE_KEY=your_protonvpn_wireguard_private_key_here

# Required: Get from https://plex.tv/claim
PLEX_CLAIM=claim-xxxxxxxxxxxxxxxxxxxx

# Customize storage paths
MEDIA_PATH=/path/to/your/media
DOWNLOADS_PATH=/path/to/your/downloads

# Set your timezone
TZ=America/New_York
```

### 3. Start Services

```bash
docker-compose up -d
```

## Configuration Details

### ProtonVPN Setup

1. Log into your ProtonVPN account
2. Go to Account → OpenVPN/IKEv2 username
3. Generate a WireGuard configuration
4. Copy the private key to `WIREGUARD_PRIVATE_KEY` in your `.env` file
5. Set your preferred `VPN_SERVER_COUNTRIES` and `VPN_SERVER_CITIES`

### Plex Setup

1. Get a claim token from https://plex.tv/claim
2. Add it to `PLEX_CLAIM` in your `.env` file
3. Set `PLEX_ADVERTISE_IP` to your server's IP address
4. Access Plex at `http://your-server-ip:32400/web`

### Storage Configuration

The setup uses shared storage between qBittorrent and Plex:

```
DOWNLOADS_PATH/
├── incomplete/     # Active downloads
├── complete/       # Completed downloads
└── ...

MEDIA_PATH/
├── movies/         # Movie library
├── tv/             # TV show library
├── music/          # Music library
└── ...
```

## Access Points

- **qBittorrent Web UI**: `http://localhost:8080`
  - Default credentials: `admin` / `adminadmin`
- **Plex Web UI**: `http://localhost:32400/web`
- **Gluetun Control**: `http://localhost:8000`

## Directory Structure

```
plex-qbit-stack/
├── docker-compose.yml      # Main configuration
├── .env                    # Environment variables
├── .env.example           # Template
├── README.md              # This file
├── gluetun/               # Gluetun VPN data
├── qbittorrent/
│   └── config/            # qBittorrent configuration
├── plex/
│   ├── config/            # Plex database and settings
│   └── transcode/         # Temporary transcoding files
├── downloads/             # Download directory (customizable)
└── media/                 # Media library (customizable)
```

## Environment Variables

| Variable | Description | Default | Required |
|----------|-------------|---------|----------|
| `WIREGUARD_PRIVATE_KEY` | ProtonVPN WireGuard private key | - | Yes |
| `VPN_SERVER_COUNTRIES` | VPN server country | United States | No |
| `VPN_SERVER_CITIES` | VPN server city | New York | No |
| `PLEX_CLAIM` | Plex claim token | - | Yes |
| `PLEX_ADVERTISE_IP` | Plex server IP | - | Recommended |
| `MEDIA_PATH` | Media library path | ./media | No |
| `DOWNLOADS_PATH` | Downloads path | ./downloads | No |
| `PUID` | User ID | 1000 | No |
| `PGID` | Group ID | 1000 | No |
| `TZ` | Timezone | America/New_York | No |
| `QBITTORRENT_PORT` | qBittorrent web UI port | 8080 | No |

## Recommended Workflow

1. **Download Content**: Use qBittorrent to download torrents to the downloads directory
2. **Organize Content**: Move completed downloads to appropriate media folders:
   - Movies → `MEDIA_PATH/movies/`
   - TV Shows → `MEDIA_PATH/tv/`
   - Music → `MEDIA_PATH/music/`
3. **Stream Content**: Access your media through Plex

## Troubleshooting

### VPN Connection Issues
- Verify your ProtonVPN WireGuard private key
- Check Gluetun logs: `docker-compose logs gluetun`
- Ensure your ProtonVPN account supports WireGuard
- Monitor health status: `docker-compose ps` (should show "healthy")

### qBittorrent Won't Start
- Check if Gluetun is healthy: `docker-compose ps gluetun`
- qBittorrent waits for VPN connection - this is normal behavior
- If Gluetun shows "unhealthy", check VPN credentials and connection

### Plex Not Accessible
- Verify the claim token is valid (tokens expire after 4 minutes)
- Check that `PLEX_ADVERTISE_IP` matches your server's IP
- For remote access, configure port forwarding for port 32400
- Note: Hardware transcoding disabled by default for compatibility

### Permission Issues
- Ensure `PUID` and `PGID` match your user's ID: `id -u` and `id -g`
- Check directory permissions for mounted volumes

### Container Updates
- Watchtower automatically updates containers daily at 4 AM
- Manual update: `docker-compose pull && docker-compose up -d`

## Security Notes

- All torrent traffic is routed through the VPN
- qBittorrent is only accessible through the VPN tunnel
- Use strong passwords for qBittorrent web interface
- Keep your `.env` file secure and never commit it to version control

## Commands

```bash
# Start all services
docker-compose up -d

# Stop all services
docker-compose down

# View logs
docker-compose logs -f [service-name]

# Update containers
docker-compose pull && docker-compose up -d

# Restart a specific service
docker-compose restart [service-name]
```
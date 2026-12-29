# Step S1 - Syncthing for Vault Users (Server + Clients)

Use one Syncthing container per account to sync the same files users see
in Cloud Page. Each container mounts only its own user's data directory.

## Prerequisites

- Headscale/Tailscale already working
- Server tailnet IP known (examples in this runbook use `100.64.0.10`)
- Cloud Page running on this Docker host with a dedicated directory for each user

## 1) Check the existing user folders

Verify the [Cloud Page user root mapping](https://github.com/Vault-Web/deploy/blob/main/README.md#8-cloud-page-user-root-folder-mapping)
for each account. Check the directory names against `users.root_folder_path`
and confirm each user can see their own files in Cloud Page.

| Syncthing service | Example Cloud Page path | Directory setting | Server GUI |
| --- | --- | --- | --- |
| `syncthing-user-a` | `/host-cloud/user-a` | `USER_A_DIR="user-a"` | `100.64.0.10:8100` |
| `syncthing-user-b` | `/host-cloud/user-b` | `USER_B_DIR="user-b"` | `100.64.0.10:8101` |

If migrating, back up the existing configuration and user data. Identify
and stop the old sync service before starting a second writer. Keep its
configuration and container available for rollback until verification.

## 2) Create multi-user Syncthing stack on server

For a new stack, run the following in a root Bash shell on the server.
Set the tailnet IP and both directory names first. The example expects two
different directories directly under the active Cloud Page bind mount.
It saves their absolute paths in Compose. For an existing stack or after
moving storage, compare the mounts before editing the existing file.
Keep each Syncthing configuration paired with its original account.

```bash
(
set -euo pipefail
set -C  # Preserve an existing Compose file.

export TAILNET_IP="100.64.0.10"
export USER_A_DIR="user-a" USER_B_DIR="user-b"
cloud_id=$(docker compose -f /opt/deploy/docker-compose.deploy.yml \
  ps --status running -q cloud-page-backend)
if [[ -z "$cloud_id" || "$cloud_id" == *$'\n'* ]]; then
  echo "Expected one running Cloud Page backend." >&2
  exit 1
fi
cloud_root=$(docker inspect --type container --format \
  '{{range .Mounts}}{{if and (eq .Destination "/host-cloud") (eq .Type "bind")}}{{.Source}}{{end}}{{end}}' "$cloud_id")
if [[ "$cloud_root" != /* || "$cloud_root" == / ]]; then
  echo "Check the Cloud Page bind mount." >&2
  exit 1
fi
for dir in "$USER_A_DIR" "$USER_B_DIR"; do
  if [[ -z "$dir" || "$dir" == */* || "$dir" == . || "$dir" == .. ||
        ! -d "$cloud_root/$dir" || -L "$cloud_root/$dir" ]]; then
    echo "Check the Cloud Page directory '$dir'." >&2
    exit 1
  fi
done
if [[ "$cloud_root/$USER_A_DIR" -ef "$cloud_root/$USER_B_DIR" ]]; then
  echo "Each account needs its own directory." >&2
  exit 1
fi
export cloud_root

mkdir -p /opt/syncthing-multi
mkdir -p /data/syncthing/users/user-a/config
mkdir -p /data/syncthing/users/user-b/config
cd /opt/syncthing-multi

config=$(docker compose -p syncthing-multi -f - config <<'EOF'
services:
  syncthing-user-a:
    image: lscr.io/linuxserver/syncthing:latest
    container_name: syncthing-user-a
    restart: unless-stopped
    environment:
      - PUID=0
      - PGID=0
      - TZ=Europe/Berlin
    volumes:
      - /data/syncthing/users/user-a/config:/config
      - type: bind
        source: "${cloud_root:?}/${USER_A_DIR:?}"
        target: /vault-user
        bind:
          create_host_path: false
    ports:
      - "${TAILNET_IP}:8100:8384/tcp"
      - "${TAILNET_IP}:22100:22000/tcp"
      - "${TAILNET_IP}:22100:22000/udp"
      - "${TAILNET_IP}:21100:21027/udp"

  syncthing-user-b:
    image: lscr.io/linuxserver/syncthing:latest
    container_name: syncthing-user-b
    restart: unless-stopped
    environment:
      - PUID=0
      - PGID=0
      - TZ=Europe/Berlin
    volumes:
      - /data/syncthing/users/user-b/config:/config
      - type: bind
        source: "${cloud_root:?}/${USER_B_DIR:?}"
        target: /vault-user
        bind:
          create_host_path: false
    ports:
      - "${TAILNET_IP}:8101:8384/tcp"
      - "${TAILNET_IP}:22101:22000/tcp"
      - "${TAILNET_IP}:22101:22000/udp"
      - "${TAILNET_IP}:21101:21027/udp"
EOF
)
printf '%s\n' "$config" >docker-compose.yml
docker compose -f docker-compose.yml up -d
docker compose -f docker-compose.yml ps
docker compose -f docker-compose.yml logs --tail=120
)
```

## 3) Secure each server GUI instance

Why:

- default open GUI is a critical security risk
- GUI credentials are mandatory before user onboarding

Open in VPN browser:

- User A: `http://100.64.0.10:8100`
- User B: `http://100.64.0.10:8101`

For each:

1. `Actions -> Settings -> GUI`
2. Set GUI auth user and password
3. Save and restart

## 4) Install and persist Syncthing on Linux client

Why:

- client needs its own local Syncthing node and Device ID
- linger ensures sync service survives reboot/logout

Run on each Linux client:

```bash
sudo apt-get update
sudo apt-get install -y syncthing
systemctl --user enable --now syncthing
loginctl enable-linger "$USER"
systemctl --user status syncthing --no-pager
```

Local client UI:

- `http://127.0.0.1:8384`

## 5) Pair server user-instance with client instance

Why:

- pairing establishes trust and encrypted sync channel
- both sides must explicitly accept to prevent rogue pairing

Per user:

1. On client local UI: `Actions -> Show ID` (copy client Device ID)
2. On server UI (`8100` or `8101`): `Add Remote Device`
3. Paste client Device ID and save
4. On client UI: accept incoming device request

Important:

- Server UI and client local UI are different Syncthing nodes
- Device IDs must be different

## 6) Set the folder path on each device

In each **server** GUI, set the folder path to `/vault-user`. Each
container sees a different host directory at that path. Entering a host
path here can create an empty folder inside the container.

Use a unique folder ID per user. On the matching **client**, accept that
folder into a local directory such as `~/Syncthing/user-a`.

## 7) Recommended VPN-only connection settings

Why:

- disables public internet fallback paths
- keeps synchronization traffic inside tailnet

In each Syncthing instance:

- Disable Global Discovery
- Disable Relaying
- Disable NAT traversal (optional)

Since both peers are inside tailnet, direct VPN connectivity is enough.

## 8) Verification

Why:

- verifies process state, listening ports, and actual file propagation
- catches mount/path issues early

Server:

```bash
docker compose -f /opt/syncthing-multi/docker-compose.yml ps
ss -ltnup | egrep '8100|8101|22100|22101|21100|21101'
docker logs --tail=80 syncthing-user-a
docker logs --tail=80 syncthing-user-b
```

Expected:

- Devices show connected in UI
- Folder status is `Up to Date`
- A distinct test file from each client appears in that user's Cloud Page
  folder. Verify that neither file appears in the other user's folder.

## 9) Troubleshooting

- `A device with that ID is already added`:
  - device already exists; check and reuse existing remote entry

- No remote device visible:
  - verify correct UIs (`8100/8101` on server, `127.0.0.1:8384` on client)

- Folder seems empty but says `Up to Date`:
  - Pause sync and compare the host directory mounted at `/vault-user` with
    the account's Cloud Page mapping before resuming.

- Forgot server GUI password:
  - stop user container, back up and reset `/data/syncthing/users/<user>/config`, start again

- Entered a host path in the container UI:
  - Preserve any files at that path before correcting it to `/vault-user`.

## 10) Reboot persistence

Why:

- ensures services recover automatically after host restart

Server:

- `restart: unless-stopped` for Syncthing containers
- Docker service enabled:

```bash
sudo systemctl enable --now docker
```

Client:

- user service enabled and linger enabled:
  - `systemctl --user enable syncthing`
  - `loginctl enable-linger "$USER"`

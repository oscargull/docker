# docker

**English** · [Español](README.es.md)

The services I run at home, on an 8 GB Raspberry Pi 4 running NixOS, with an NVMe drive on a USB adapter. Four Compose files define 122 containers, databases and caches included, and I only bring each one up when I need it.

The system underneath (Docker, Tailscale, NFS) lives in [nix](https://github.com/oscargull/nix).

![Landing page with the services and their status](docs/homepage.png)

The page is [Homepage](https://gethomepage.dev). Green means the service answers; grey or red means it doesn't, almost always because it's stopped.

## What's in it

| File | Containers | What it runs |
|---|---|---|
| `docker-compose.dashboard.yml` | 7 | Traefik, Homepage, Portainer, Vaultwarden, Gotify, Watchtower |
| `docker-compose.personal.yml` | 54 | Forgejo, Paperless, Vikunja, Radicale, Mealie, Immich, Syncthing, Qdrant, WebDAV for Joplin, Zotero and KOReader |
| `docker-compose.media.yml` | 35 | Navidrome, Jellyfin, Grimmory, Komga, RomM, Ryot, download managers |
| `docker-compose.archival.yml` | 27 | Miniflux, Karakeep, SearXNG, Invidious, Nitter, Redlib, AFFiNE, Audiobookshelf |

## How a request gets in

```mermaid
flowchart LR
    client["Phone or laptop<br/>on the tailnet"]
    caddy["Caddy<br/>another machine, handles HTTPS"]

    subgraph pi["Raspberry Pi"]
        traefik["Traefik :80<br/>routes by hostname"]
        app["Forgejo, Vikunja,<br/>Paperless..."]
        subgraph ns["Network of a gluetun container"]
            gluetun["gluetun"]
            vpnapp["Miniflux, SearXNG,<br/>Invidious..."]
        end
    end

    out["Internet"]

    client -- "https://feed.DOMAIN" --> caddy -- "http" --> traefik
    traefik -- "proxy network" --> app
    traefik -- "proxy network" --> gluetun
    gluetun --- vpnapp
    gluetun -- "WireGuard" --> out
```

The domain only resolves inside the tailnet, so there is nothing to open from outside. Caddy runs on another machine and takes care of the certificates; Traefik gets plain HTTP and picks the container from its labels. Anything without a domain is reached through the Pi's IP and a port.

### What goes out through a VPN

There are three [gluetun](https://github.com/qdm12/gluetun) containers, one per group, and 30 services with no network of their own: they use gluetun's through `network_mode`.

| Container | Provider | Who goes out through it |
|---|---|---|
| `gluetun-archival` | NordVPN/WireGuard | Feeds, search and frontends (19) |
| `gluetun-media` | NordVPN/WireGuard | Download managers (9) |
| `gluetun-general` | NordVPN/WireGuard | Watchtower and rotki |

This has a side effect that is confusing the first time: the ports and Traefik labels for those services sit on gluetun, not on the service. If you look for Miniflux's port in the Miniflux block, it isn't there.

To put another service behind one, the service doesn't get `ports` or `networks` of its own:

```yaml
  myservice:
    network_mode: "service:gluetun-media"
    depends_on:
      - gluetun-media
```

and its port goes in the `ports` of that gluetun.

## Usage

You need Docker with Compose. The bind mounts point to `${HOME_DIR}/docker`, so that is where the repo has to live.

```sh
git clone https://github.com/oscargull/docker ~/docker
cd ~/docker

# create each real file from its .example, without overwriting existing ones
find . -name '*.example' -exec sh -c 'cp -n "$1" "${1%.example}"' _ {} \;

# several files share these two networks and none of them creates them
docker network create proxy
docker network create media
```

Then fill in `.env` and every `changeme`. The minimum:

| Variable | What it is |
|---|---|
| `DOMAIN` | Base domain; each service hangs off it (`git.`, `docs.`, `feed.`...) |
| `HOME_DIR` | The user's home on the server, full path |
| `STORAGE_DRIVE` | Mount point of the big drive |
| `LAN_IP`, `TAILNET_IP` | The machine's IPs on the local network and the tailnet |
| `UID`, `GID` | Owner of the files the containers write |
| `MULLVAD_*`, `NORDVPN_PRIVATE_KEY` | WireGuard keys for gluetun |

```sh
# dashboard goes first: it has Traefik and the gluetun that rotki uses
docker compose -f docker-compose.dashboard.yml up -d

# from the others, only what you want
docker compose -f docker-compose.personal.yml up -d forgejo vikunja
docker compose -f docker-compose.archival.yml up -d miniflux searxng

# check that a file resolves without starting anything
docker compose -f docker-compose.media.yml config --quiet
```

The four files share a folder, and therefore a project name. Compose takes the containers from the other three for orphans; `COMPOSE_IGNORE_ORPHANS=true` in `.env` silences the warning. Don't use `--remove-orphans` here, it will take them all down.

## Configuration and secrets

Each service has its folder, laid out as on the server. Files with nothing sensitive are there as they are. The ones with passwords, tokens or details of my network are `.example` files, and `.gitignore` keeps the real ones out.

Homepage doesn't read `.env`, but it does read variables prefixed with `HOMEPAGE_VAR_`. The compose file passes the domain and the IP that way, and its YAML files use them as `{{HOMEPAGE_VAR_DOMAIN}}`.

Databases, caches and whatever each app generates by itself are not here.

## Troubleshooting

| Symptom | Cause |
|---|---|
| `network proxy declared as external, but could not be found` | The `proxy` and `media` networks haven't been created |
| A service behind the VPN loses its network | Its gluetun was recreated. Recreate the service too: `up -d --force-recreate <service>` |
| `port is already allocated` | Another container already publishes that port on the host. Change one of the two, or bring up only one |
| Homepage shows something as down when it works | It's on the `proxy` network and is being checked through the host IP. From there, use the container name |

## To do

- Pin versions. More than half of the images are on `latest` and Watchtower updates them on its own, which is convenient until the day it isn't.
- Move the secrets to sops, as in the nix repo.
- Clear out the commented services I'm not bringing back.

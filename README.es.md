# docker

[English](README.md) · **Español**

Los servicios que tengo en casa, en una Raspberry Pi 4 de 8 GB con NixOS y un disco NVMe en un adaptador USB. Son cuatro archivos de Compose con 122 contenedores definidos, contando bases de datos y cachés, y cada uno lo levanto solo cuando lo necesito.

El sistema que hay debajo (Docker, Tailscale, NFS) está en [nix](https://github.com/oscargull/nix).

![Página de inicio con los servicios y su estado](docs/homepage.png)

La página es [Homepage](https://gethomepage.dev). Verde es que responde; gris o rojo, que no, casi siempre porque está parado.

## Qué hay

| Archivo | Contenedores | Qué lleva |
|---|---|---|
| `docker-compose.dashboard.yml` | 7 | Traefik, Homepage, Portainer, Vaultwarden, Gotify, Watchtower |
| `docker-compose.personal.yml` | 54 | Forgejo, Paperless, Vikunja, Radicale, Mealie, Immich, Syncthing, Qdrant, WebDAV para Joplin, Zotero y KOReader |
| `docker-compose.media.yml` | 35 | Navidrome, Jellyfin, Grimmory, Komga, RomM, Ryot, gestores de descargas |
| `docker-compose.archival.yml` | 27 | Miniflux, Karakeep, SearXNG, Invidious, Nitter, Redlib, AFFiNE, Audiobookshelf |

## Cómo llega una petición

```mermaid
flowchart LR
    client["Móvil o portátil<br/>en la tailnet"]
    caddy["Caddy<br/>otra máquina, pone el HTTPS"]

    subgraph pi["Raspberry Pi"]
        traefik["Traefik :80<br/>enruta por nombre"]
        app["Forgejo, Vikunja,<br/>Paperless..."]
        subgraph ns["Red de un contenedor gluetun"]
            gluetun["gluetun"]
            vpnapp["Miniflux, SearXNG,<br/>Invidious..."]
        end
    end

    out["Internet"]

    client -- "https://feed.DOMAIN" --> caddy -- "http" --> traefik
    traefik -- "red proxy" --> app
    traefik -- "red proxy" --> gluetun
    gluetun --- vpnapp
    gluetun -- "WireGuard" --> out
```

El dominio solo resuelve dentro de la tailnet, así que desde fuera no hay nada que abrir. Caddy corre en otra máquina y se encarga de los certificados; Traefik recibe HTTP plano y decide a qué contenedor va según las labels. Lo que no tiene dominio se abre con la IP de la Pi y su puerto.

### Lo que sale por VPN

Hay tres contenedores de [gluetun](https://github.com/qdm12/gluetun), uno por grupo, y 30 servicios que no tienen red propia: usan la de gluetun con `network_mode`.

| Contenedor | Proveedor | Quién sale por ahí |
|---|---|---|
| `gluetun-archival` | NordVPN/WireGuard | Feeds, buscador y frontends (19) |
| `gluetun-media` | NordVPN/WireGuard | Gestores de descargas (9) |
| `gluetun-general` | NordVPN/WireGuard | Watchtower y rotki |

Esto tiene una consecuencia que despista la primera vez: los puertos y las labels de Traefik de esos servicios van en gluetun, no en el servicio. Si buscas el puerto de Miniflux en el bloque de Miniflux, no está.

Para meter otro servicio detrás de uno, el servicio no lleva `ports` ni `networks` propios:

```yaml
  miservicio:
    network_mode: "service:gluetun-media"
    depends_on:
      - gluetun-media
```

y su puerto va en los `ports` de ese gluetun.

## Uso

Hace falta Docker con Compose. Los bind mounts apuntan a `${HOME_DIR}/docker`, así que el repo tiene que estar ahí.

```sh
git clone https://github.com/oscargull/docker ~/docker
cd ~/docker

# crear cada archivo real a partir de su .example, sin pisar los que ya existan
find . -name '*.example' -exec sh -c 'cp -n "$1" "${1%.example}"' _ {} \;

# estas dos redes las comparten varios archivos y no las crea ninguno
docker network create proxy
docker network create media
```

Después toca rellenar `.env` y los `changeme`. Lo mínimo:

| Variable | Qué es |
|---|---|
| `DOMAIN` | Dominio base; cada servicio cuelga de él (`git.`, `docs.`, `feed.`...) |
| `HOME_DIR` | Home del usuario en el servidor, ruta completa |
| `STORAGE_DRIVE` | Punto de montaje del disco grande |
| `LAN_IP`, `TAILNET_IP` | IPs de la máquina en la red local y en la tailnet |
| `UID`, `GID` | Dueño de los archivos que escriben los contenedores |
| `MULLVAD_*`, `NORDVPN_PRIVATE_KEY` | Claves de WireGuard para gluetun |

```sh
# el dashboard va primero: trae Traefik y el gluetun que usa rotki
docker compose -f docker-compose.dashboard.yml up -d

# de los demás, solo lo que quieras
docker compose -f docker-compose.personal.yml up -d forgejo vikunja
docker compose -f docker-compose.archival.yml up -d miniflux searxng

# comprobar que un archivo resuelve sin arrancar nada
docker compose -f docker-compose.media.yml config --quiet
```

Los cuatro archivos comparten carpeta, y por tanto nombre de proyecto. Compose toma los contenedores de los otros tres por huérfanos; `COMPOSE_IGNORE_ORPHANS=true` en `.env` quita el aviso. No uses `--remove-orphans` aquí, porque se los lleva por delante.

## Configuración y secretos

Cada servicio tiene su carpeta, con la misma estructura que en el servidor. Los archivos sin nada sensible van tal cual. Los que llevan contraseñas, tokens o datos de mi red están como `.example`, y el `.gitignore` deja fuera los de verdad.

Homepage no lee el `.env`, pero sí variables con el prefijo `HOMEPAGE_VAR_`. El compose le pasa el dominio y la IP así, y en sus YAML aparecen como `{{HOMEPAGE_VAR_DOMAIN}}`.

Las bases de datos, las cachés y lo que cada aplicación genera sola no están aquí.

## Troubleshooting

| Síntoma | Causa |
|---|---|
| `network proxy declared as external, but could not be found` | Falta crear las redes `proxy` y `media` |
| Un servicio detrás de la VPN se queda sin red | Se recreó su gluetun. Hay que recrear también el servicio: `up -d --force-recreate <servicio>` |
| `port is already allocated` | Otro contenedor ya publica ese puerto en el host. Cambia uno de los dos o levanta solo uno |
| Homepage marca como caído algo que funciona | Está en la red `proxy` y se comprueba por la IP del host. Desde ahí hay que usar el nombre del contenedor |

## Pendiente

- Fijar versiones. Más de la mitad de las imágenes van en `latest` y Watchtower las actualiza solo, lo cual es cómodo hasta el día que no lo es.
- Pasar los secretos a sops, como en el repo de nix.
- Limpiar los servicios comentados que ya no voy a recuperar.

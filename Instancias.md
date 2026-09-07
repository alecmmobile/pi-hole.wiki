# Instancias (multi-server)

Hay **un solo `docker-compose.yml`**. Cada instancia se levanta del mismo archivo
cambiando el `--env-file` y el project name (`-p`). Cada una tiene su contenedor,
su carpeta de datos y sus puertos de host propios.

| Instancia | Perfil                          | Contenedor   | Datos       | DNS    | HTTP   | HTTPS  |
|-----------|--------------------------------|--------------|-------------|--------|--------|--------|
| server01  | `.env`                         | `pi-hole`    | `./data`    | `53`   | `8080` | `8443` |
| server02  | `environments/dns-server02.env` | `pi-hole-02` | `./data-02` | `5302` | `8082` | `8445` |
| server03  | `environments/dns-server03.env` | `pi-hole-03` | `./data-03` | `5303` | `8083` | `8446` |

- Todas comparten el **mismo `05-wildcards.conf`** (copiado a su `data-XX/etc-dnsmasq.d/`).
- **server02** sirve como DNS secundario en el router (si server01 cae).
- Ninguna usa `FTLCONF_dns_hosts` — el DNS local vive entero en el `.conf` (ver [[DNS-local]]).

## server01 (por defecto)

```bash
cd /opt/docker/pi-hole

cp .env.example .env
$EDITOR .env                                   # poner FTLCONF_webserver_api_password
cp environments/wildcards.conf.example data/etc-dnsmasq.d/05-wildcards.conf

docker compose up -d
# variante IP dedicada:  docker compose -f docker-compose.macvlan.yml up -d
```

## server02

```bash
cd /opt/docker/pi-hole

cp environments/dns-server02.env.example environments/dns-server02.env
$EDITOR environments/dns-server02.env

mkdir -p data-02/etc-dnsmasq.d
cp environments/wildcards.conf.example data-02/etc-dnsmasq.d/05-wildcards.conf

docker compose -p pihole02 --env-file environments/dns-server02.env up -d
```

## server03

```bash
cd /opt/docker/pi-hole

cp environments/dns-server03.env.example environments/dns-server03.env
$EDITOR environments/dns-server03.env

mkdir -p data-03/etc-dnsmasq.d
cp environments/wildcards.conf.example data-03/etc-dnsmasq.d/05-wildcards.conf

docker compose -p pihole03 --env-file environments/dns-server03.env up -d
```

> `-p <nombre>` distinto por instancia aísla contenedores, red `default` y volúmenes.
> Sin `-p` todas comparten proyecto y chocan.

## Después de levantar

1. Panel web en `http://<IP-host>:<HTTP_PORT>/admin` (`8080`, `8082`, `8083` según instancia).
2. Configurar los dispositivos de la LAN (o el router) para usar esa IP como DNS.
   server02 va como DNS secundario.

## Variables de entorno

| Variable | Descripción |
|---|---|
| `FTLCONF_webserver_api_password` | Password del panel web (v6+, reemplaza al viejo `WEBPASSWORD`) |
| `PIHOLE_CONTAINER_NAME` / `PIHOLE_DATA` | Únicos por instancia |
| `PIHOLE_HOST_IP` | IP del **host** donde se publican los puertos (bridge; macvlan lo ignora) — ver [[Cloud]] |
| `PIHOLE_DNS_PORT` / `PIHOLE_HTTP_PORT` / `PIHOLE_HTTPS_PORT` | Puertos de host, distintos por instancia |
| `FTLCONF_dns_upstreams` | Upstreams separados por `;` (puerto custom con `#`: `1.1.1.1#5335`) |
| `FTLCONF_dns_listeningMode` | Lado interno de FTL: `all` \| `local` \| `single` \| `bind`. `all` para macvlan |
| `FTLCONF_misc_etc_dnsmasq_d` | `true` — carga `data/etc-dnsmasq.d/*.conf` (donde vive el DNS local) |
| `PIHOLE_IP` / `HOST_INTERFACE` | Solo para la variante `macvlan` |

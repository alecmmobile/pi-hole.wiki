# Pi-hole — Homelab

Servidor DNS con bloqueo de anuncios/tracking a nivel de red. Todos los dispositivos
de la LAN que lo usan como DNS resuelven filtrado.

- **Imagen**: `pihole/pihole:2026.07.2` (v6)
- **Repo de código**: `Homelab-Alec/pi-hole` (GitHub) · `Homelab/pi-hole` (Forgejo)
- **DNS local**: wildcards `*.pc.lab` → PC, `*.nas.lab` → NAS

## Instancias

| Instancia | Perfil (`--env-file`)             | Contenedor   | Datos       | DNS    | HTTP   | HTTPS  |
|-----------|----------------------------------|--------------|-------------|--------|--------|--------|
| server01  | `.env` (por defecto)             | `pi-hole`    | `./data`    | `53`   | `8080` | `8443` |
| server02  | `environments/dns-server02.env` | `pi-hole-02` | `./data-02` | `5302` | `8082` | `8445` |
| server03  | `environments/dns-server03.env` | `pi-hole-03` | `./data-03` | `5303` | `8083` | `8446` |

Un solo `docker-compose.yml`; cada instancia = un `--env-file` + un `-p` (project name) distinto.

## Índice

- [[Arquitectura]] — puertos, red, nomenclatura, diagrama
- [[Instancias]] — levantar server01 / 02 / 03, carpeta `environments/`
- [[DNS-local]] — wildcards, `05-wildcards.conf`, excepciones
- [[Comandos]] — cheatsheet de `docker compose`
- [[Operacion]] — bootstrap de gravity, `systemd-resolved`, backup, macvlan
- [[Cloud]] — `PIHOLE_HOST_IP` y open resolver
- [[Dashy]] — widgets `pi-hole-*-v6`

## Quickstart (server01)

```bash
cp .env.example .env
# editar FTLCONF_webserver_api_password en .env
cp environments/wildcards.conf.example data/etc-dnsmasq.d/05-wildcards.conf
docker compose up -d
```

Panel: `http://<IP-host>:8080/admin`

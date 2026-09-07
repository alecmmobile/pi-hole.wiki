<p align="center">
  <img src="https://cdn.jsdelivr.net/gh/homarr-labs/dashboard-icons/svg/pi-hole.svg" alt="Pi-hole" width="120">
</p>

<h1 align="center">Pi-hole — Homelab</h1>

<p align="center">
  DNS con bloqueo de anuncios/tracking a nivel de red.<br>
  Todos los dispositivos de la LAN que lo usan como DNS resuelven filtrado.
</p>

---

- **Imagen**: `pihole/pihole:2026.07.2` (v6)
- **Repo de código**: [`Homelab-Alec/pi-hole`](https://github.com/Homelab-Alec/pi-hole) (GitHub) · `Homelab/pi-hole` (Forgejo)
- **DNS local**: wildcards `*.pc.lab` → PC (`192.168.1.13`), `*.nas.lab` → NAS (`192.168.1.24`)

## Instancias

| Instancia | Perfil (`--env-file`)             | Contenedor   | Datos       | DNS    | HTTP   | HTTPS  |
|-----------|----------------------------------|--------------|-------------|--------|--------|--------|
| server01  | `.env` (por defecto)             | `pi-hole`    | `./data`    | `53`   | `8080` | `8443` |
| server02  | `environments/dns-server02.env` | `pi-hole-02` | `./data-02` | `5302` | `8082` | `8445` |
| server03  | `environments/dns-server03.env` | `pi-hole-03` | `./data-03` | `5303` | `8083` | `8446` |

Un solo `docker-compose.yml`; cada instancia = un `--env-file` + un `-p` (project name) distinto.

## Índice

| Página | Contenido |
|---|---|
| [[Arquitectura]] | Puertos, red, nomenclatura, estructura, diagrama |
| [[Instancias]] | Levantar server01 / 02 / 03, variables de entorno |
| [[DNS-local]] | Wildcards, `05-wildcards.conf`, excepciones |
| [[Comandos]] | Cheatsheet de `docker compose` + diagnóstico |
| [[Operacion]] | Bootstrap de gravity, `systemd-resolved`, backup, macvlan |
| [[Cloud]] | `PIHOLE_HOST_IP` y open resolver |
| [[Dashy]] | Widgets `pi-hole-*-v6`, app password |

## Quickstart (server01)

```bash
cd /opt/docker/pi-hole
cp .env.example .env
# editar FTLCONF_webserver_api_password en .env
cp environments/wildcards.conf.example data/etc-dnsmasq.d/05-wildcards.conf
docker compose up -d
```

Panel: `http://<IP-host>:8080/admin`

<p align="center">
  <img src="https://cdn.jsdelivr.net/gh/homarr-labs/dashboard-icons/svg/pi-hole.svg" width="16">
  <em>Pi-hole® y el logo Vortex son marcas de Pi-hole LLC — uso solo para identificar el servicio.</em>
</p>

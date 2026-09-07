# Arquitectura

- **Imagen**: `pihole/pihole:2026.07.2`
- **Puertos**: `53/tcp` y `53/udp` (DNS, publicados directo — es el servicio en sí),
  `8080/tcp` (panel web HTTP) y `8443/tcp` (panel web HTTPS). El panel también podría
  ir por Traefik, pero acá queda accesible directo por esos puertos.
- **`docker-compose.macvlan.yml`**: variante que le da una IP dedicada en la LAN
  (en vez de compartir la del host) — útil para tener el `:53` estándar sin conflictos.
- **Datos**: `./data/etc-pihole` (listas, config, gravity DB) y `./data/etc-dnsmasq.d`.
  Cada instancia usa su propia carpeta (`./data`, `./data-02`, `./data-03`).
- **Red**: el contenedor se conecta a `default` y a `proxy` (externa, compartida con
  Traefik / Dashy).

## Nomenclatura DNS local

| Sufijo | Máquina | IP |
|---|---|---|
| `*.pc.lab` | esta PC | `192.168.1.13` |
| `*.nas.lab` | NAS | `192.168.1.24` |

Se resuelve por wildcards (ver [[DNS-local]]). El esquema viejo `*.pc.homelab` /
`*.nas.homelab` sigue activo durante la migración.

## Estructura del repo

```text
pi-hole/
├── docker-compose.yml              # compose bridge (default) — instancias vía --env-file
├── docker-compose.macvlan.yml      # variante con IP dedicada en la LAN
├── .env                            # perfil server01 (real, git-ignored)
├── .env.example                    # plantilla del perfil server01
├── environments/                   # perfiles de las instancias extra
│   ├── dns-server02.env.example    # plantilla server02
│   ├── dns-server03.env.example    # plantilla server03
│   └── wildcards.conf.example      # DNS local — copiar a data*/etc-dnsmasq.d/
├── logo/                           # logos para Portainer / WikiJS / Dashy
├── data/                           # datos server01 (git-ignored)
│   └── etc-dnsmasq.d/05-wildcards.conf   # DNS local activo
├── data-02/                        # datos server02 (git-ignored)
└── data-03/                        # datos server03 (git-ignored)
```

`.gitignore`: todo `*.env` está ignorado; solo `*.env.example` / `*.conf.example` se versiona.

## Diagrama

```mermaid
flowchart TB
    router["Router LAN\nDNS primario / secundario"]
    subgraph host["Host Docker (una sola máquina)"]
        direction TB
        s1["pi-hole (server01)\n:53 / :8080 / :8443\n./data\nwildcards 05-wildcards.conf"]
        s2["pi-hole-02 (server02)\n:5302 / :8082 / :8445\n./data-02\nmismos wildcards"]
        s3["pi-hole-03 (server03)\n:5303 / :8083 / :8446\n./data-03"]
        proxy(("red proxy\n(externa)"))
        s1 --- proxy
        s2 --- proxy
        s3 --- proxy
    end
    dashy["Dashy\nwidgets pi-hole-*-v6"]
    up["Upstreams\n8.8.8.8 / 1.1.1.1 / 9.9.9.9"]

    router -->|"clientes LAN"| s1
    router -->|"DNS secundario"| s2
    dashy --- proxy
    dashy -.->|"http://pi-hole (app password)"| s1
    s1 --> up
    s2 --> up
    s3 --> up
```

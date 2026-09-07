# Comandos

Todo se corre desde `/opt/docker/pi-hole/`. Los `.env` reales viven en `environments/`
(git-ignored); el path va relativo al directorio actual.

## server01 (perfil `.env`)

```bash
docker compose up -d
docker compose down
docker compose logs -f pihole
docker compose pull && docker compose up -d          # actualizar imagen
docker compose up -d --force-recreate                # recrear (aplica cambios del .env)

# variante IP dedicada (macvlan)
docker compose -f docker-compose.macvlan.yml up -d
```

## server02

```bash
docker compose -p pihole02 --env-file environments/dns-server02.env up -d
docker compose -p pihole02 --env-file environments/dns-server02.env down
docker compose -p pihole02 --env-file environments/dns-server02.env logs -f
```

## server03

```bash
docker compose -p pihole03 --env-file environments/dns-server03.env up -d

# + lista de dominios en el .conf ya copiado a data-03/etc-dnsmasq.d/
```

## DNS local

```bash
cp environments/wildcards.conf.example data/etc-dnsmasq.d/05-wildcards.conf
$EDITOR data/etc-dnsmasq.d/05-wildcards.conf
docker exec pi-hole pihole reloaddns
```

## macvlan con perfil de environments/

```bash
docker compose -f docker-compose.macvlan.yml \
  -p pihole02 --env-file environments/dns-server02.env up -d
```

## Diagnóstico

```bash
docker compose ps
docker exec pi-hole pihole status
docker exec pi-hole dig +short google.com @127.0.0.1        # upstream
docker exec pi-hole dig +short doubleclick.net @127.0.0.1   # bloqueo -> 0.0.0.0
docker exec pi-hole pihole -g                               # reconstruir blocklist
docker inspect -f '{{.State.Health.Status}}' pi-hole
```

## Regenerar el diagrama

```bash
npx -y @mermaid-js/mermaid-cli -i diagram.mmd -o diagram.mermaid.svg
```

> `-p <nombre>` distinto por instancia aísla contenedores, red `default` y volúmenes.
> Sin `-p` todas comparten proyecto y chocan.

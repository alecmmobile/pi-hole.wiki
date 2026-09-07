# Operación

## Conflicto de puerto 53 (server01)

Si el host ya tiene `systemd-resolved` u otro proceso en el `:53`, Pi-hole no puede
bindear. Liberar el puerto primero:

```bash
sudo systemctl disable --now systemd-resolved
# o reconfigurar systemd-resolved para no escuchar en 53
```

Solo aplica a server01 (puerto `53`); server02/03 usan puertos altos.

## Deadlock de bootstrap de gravity

**Síntoma**: contenedor `unhealthy`, log termina en `DNS resolution is currently
unavailable`, FTL nunca arranca.

**Causa**: con volumen vacío (sin `gravity.db`), Pi-hole corre `pihole -g` para bajar
la blocklist. Para resolver `github.com` usa el resolver del sistema → si
`/etc/resolv.conf` del host apunta a este mismo Pi-hole (que está caído), `getent`
cuelga → FTL nunca arranca → deadlock.

**Fix permanente** (ya en el compose): bloque `dns:` en el servicio.

```yaml
services:
  pihole:
    dns:
      - 8.8.8.8
      - 1.1.1.1
```

Así el contenedor resuelve por 8.8.8.8 directo durante el bootstrap.

**Recuperación manual** si ya pasó:

```bash
docker exec pi-hole pkill -9 -f 'gravity.sh'
docker exec pi-hole pkill -9 -f 'getent hosts'
# FTL arranca; esperar healthy
docker exec pi-hole pihole -g
docker restart pi-hole
```

## No borrar `data/`

- Pi-hole **reconstruye** `gravity.db` y `pihole.toml` con volumen vacío.
- **NO reconstruye** `pihole-FTL.db` (historial de queries y stats) ni los certs TLS.
- `git clean -fdx` borra los ignorados de `data/` — usar `git clean -fd` (sin `-x`)
  o `git clean -fdx -e data -e 'data-0*'`.

## Backup

Panel → **Settings → Teleporter → Export**. El `.zip` trae config, adlists, allow/deny,
grupos, clientes, DHCP. **No** el historial. Guardarlo fuera del repo (lleva el hash
del password). CLI:

```bash
docker exec pi-hole pihole-FTL --teleporter          # genera un .zip en el cwd del contenedor
```

## macvlan

La variante `docker-compose.macvlan.yml` aísla a Pi-hole en su propia IP de LAN:
puerto `53` estándar sin pelear con el host ni con otras instancias, y el tráfico DNS
no pasa por el NAT de Docker.

**Contra — limitación conocida de macvlan en Linux**: el host no puede hablar con la
IP macvlan del contenedor (ni el contenedor con el host) salvo que se configure una
interfaz macvlan adicional en el host.

Por eso el **DNS local se administra por archivo** (`05-wildcards.conf` +
`pihole reloaddns`), sin depender de entrar al panel web por esa IP inalcanzable.

`.env` de macvlan:

```bash
# PC
PIHOLE_IP=192.168.1.13
HOST_INTERFACE=enp10s0
# NAS
PIHOLE_IP=192.168.1.54
HOST_INTERFACE=eth0
```

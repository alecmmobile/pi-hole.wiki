# Cloud — `PIHOLE_HOST_IP` y open resolver

## Qué es `PIHOLE_HOST_IP`

En el compose **bridge** se usa solo en el mapeo de puertos:

```yaml
- "${PIHOLE_HOST_IP:-0.0.0.0}:${PIHOLE_DNS_PORT}:53/udp"
#   ^^^^^^^^^^^^^^^^^^^^^^^^^  IP del HOST donde se escucha el puerto
```

**No** es la IP del contenedor. Es en qué interfaz del host se publica el puerto.

- `0.0.0.0` = **todas** las IPs del host (LAN, VPN, WAN, loopback).
- Una IP específica = solo esa interfaz.

En `docker-compose.macvlan.yml` **no hay `ports:`**, así que `PIHOLE_HOST_IP` se ignora;
el equivalente es qué IP le das al contenedor con `PIHOLE_IP`.

## Cuándo llenarlo

| Escenario | Valor |
|---|---|
| Homelab detrás de NAT | `0.0.0.0` — OK |
| Host multihomed, DNS solo para la LAN | la IP de LAN (`192.168.1.13`) |
| Otro servicio ya usa `:53` en otra IP del host | la IP libre |
| **VPS / cloud (AWS, Hetzner, …)** | **Nunca `0.0.0.0`** |

## Por qué nunca `0.0.0.0` en cloud

Un `:53` abierto a internet = **open resolver**. Lo usan para ataques de
amplificación DDoS (mandan queries con IP de origen falsa, tu servidor responde a la
víctima con paquetes grandes). Resultado: tu proveedor te suspende la cuenta.

En cloud:

```bash
PIHOLE_HOST_IP=10.0.0.5              # IP privada, o la del túnel WireGuard
FTLCONF_dns_listeningMode=local     # FTL solo responde a la misma subred
```

Además, firewall del proveedor cerrando el `53` desde afuera.

## `PIHOLE_HOST_IP` vs `FTLCONF_dns_listeningMode`

| | Lado | Qué controla |
|---|---|---|
| `PIHOLE_HOST_IP` | Docker / host | En qué interfaz del host se publica el puerto |
| `FTLCONF_dns_listeningMode` | interno de FTL | A qué clientes responde FTL: `all` \| `local` (misma subred) \| `single` \| `bind` |

Los dos juntos en cloud: `PIHOLE_HOST_IP=<IP privada>` **y** `listeningMode=local` (o firewall).

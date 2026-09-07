# DNS local — wildcards

Todo el DNS de la LAN vive en **`data/etc-dnsmasq.d/05-wildcards.conf`**
(plantilla: `environments/wildcards.conf.example`). Requiere `FTLCONF_misc_etc_dnsmasq_d=true`
en el `.env` (ya está).

`FTLCONF_dns_hosts` (Local DNS records exactos) existe pero **no se usa** — sirve como
alternativa "todo en el `.env`" si algún día no querés el archivo aparte.

## `05-wildcards.conf`

```conf
# ---- Wildcards ----  (address=/dominio/IP -> dominio y *.dominio, autoritativo)
address=/pc.lab/192.168.1.13
address=/nas.lab/192.168.1.24
address=/pc.homelab/192.168.1.13     # nomenclatura vieja, mientras se migra
address=/nas.homelab/192.168.1.24

# ---- Excepciones ----  (host-record = match exacto, gana sobre el wildcard padre)
host-record=pihole.nas.lab,192.168.1.54
host-record=pihole.nas.homelab,192.168.1.54
host-record=prometheus.nas.lab,192.168.1.13
host-record=prometheus.nas.homelab,192.168.1.13
```

## Cómo funciona

- `address=/dominio/IP` responde **autoritativo** para el dominio y todo lo que
  cuelgue de él; no lo reenvía upstream.
- `host-record=host,IP` es match exacto y **gana** sobre el wildcard del dominio padre.
  Se usa para hosts cuya IP no es la de su máquina.

## Operar

**Servicio nuevo**: no se toca nada — `loquesea.pc.lab` ya resuelve. Solo se edita el
`.conf` si la IP difiere de la de su máquina (agregar un `host-record`).

```bash
$EDITOR data/etc-dnsmasq.d/05-wildcards.conf
docker exec pi-hole pihole reloaddns          # aplica sin recrear
# o:  docker compose up -d --force-recreate
```

**Otras instancias**: las mismas líneas se copian a `data-02/etc-dnsmasq.d/` y
`data-03/etc-dnsmasq.d/`. Recargar con `docker exec pi-hole-02 pihole reloaddns`.

## Verificar

```bash
docker exec pi-hole dig +short foo.pc.lab @127.0.0.1        # -> 192.168.1.13 (wildcard)
docker exec pi-hole dig +short pihole.nas.lab @127.0.0.1    # -> 192.168.1.54 (excepción)
```

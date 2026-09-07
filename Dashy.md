# Dashy — widgets de Pi-hole

Los widgets `pi-hole-*-v6` de Dashy fallan casi siempre por la **credencial**, no por la red.

## Red

Pi-hole ya está en la red `proxy`, la misma que Dashy. Desde el contenedor de Dashy,
`http://pi-hole` (puerto 80 interno) resuelve directo. **No hace falta una red nueva.**

Para otra instancia usá su nombre de contenedor (`http://pi-hole-02`) — conectala
también a `proxy` si no lo está.

## Credencial (v6)

- El `apiKey` **no** es el token hasheado de v5. Generá una *app password* en el panel:
  **Settings → Web interface / API → Configure app password**, y usá ese valor.
- Si tenés 2FA/TOTP activo en el panel, la API de widgets no autentica — desactivalo
  o usá la app password (que lo omite).
- Dejar `useProxy: true` en el widget (usa el proxy interno de Dashy, evita CORS/TLS).

## Config de ejemplo

```yaml
widgets:
  - type: pi-hole-stats-v6
    label: Pi-hole PC — Estadísticas
    options:
      hostname: http://pi-hole
      apiKey: <APP_PASSWORD_DE_PIHOLE_V6>
      useProxy: true
```

Ver `dashy-dashboard/config/conf-pihole.yml.example` en el repo de Dashy.

## Logos

`logo/` del repo de código trae `pi-hole.svg` / `pi-hole.png` / vortex / wordmark
para referenciar en Portainer, WikiJS o Dashy:

```markdown
![Pi-hole](https://raw.githubusercontent.com/Homelab-Alec/pi-hole/main/logo/pi-hole.svg)
```

En Dashy también existe el icono built-in `hl-pi-hole`.

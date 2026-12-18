# DNS y red del homelab

[English](README.md) | [Español](README.es.md)

[![License: AGPL-3.0](https://img.shields.io/badge/License-AGPL--3.0-blue.svg)](LICENSE)
[![Docker](https://img.shields.io/badge/Docker-Compose-2496ED.svg)](https://docker.com)
[![AdGuard Home](https://img.shields.io/badge/AdGuard%20Home-DNS%20filtering-67B279.svg)](https://adguard.com/en/adguard-home/overview.html)
[![Tailscale](https://img.shields.io/badge/Tailscale-Mesh%20VPN-242424.svg)](https://tailscale.com)
[![Cloudflare Tunnel](https://img.shields.io/badge/Cloudflare-Tunnel-F38020.svg)](https://www.cloudflare.com/products/tunnel/)

**Cómo un homelab autoalojado resuelve nombres, filtra anuncios y rastreadores, y alcanza sus servicios sin abrir puertos de entrada.** Este repositorio documenta la configuración y las decisiones que la sustentan. No contiene código de los proyectos upstream.

---

## ¿Qué es?

La capa de red de un homelab de un solo servidor (Ubuntu 24.04, Docker Compose):

- **AdGuard Home** es el resolutor DNS de la LAN: filtrado, reglas propias, reescrituras para nombres internos, DNSSEC y upstreams cifrados.
- **Cloudflare Tunnel (`cloudflared`)** publica servicios web elegidos con conexiones salientes. Sin redirección de puertos.
- **Tailscale** da acceso remoto al host por una malla WireGuard. El host actúa como exit node y acepta Tailscale SSH.
- **docker-socket-proxy** da a otros contenedores una vista de solo lectura de la API de Docker, en lugar del socket en bruto.
- **Reglas de ufw y DOCKER-USER** definen quién puede llegar a qué, incluido qué redes Docker no pueden llegar a la LAN.

Por qué: un solo sitio donde ver y cambiar la política de DNS y de acceso, reproducible con Compose, y sin exponer hacia dentro la red de casa.

---

## Arquitectura

### Flujo DNS (LAN)

```mermaid
flowchart LR
    LAN["Clientes LAN"] -->|"UDP/TCP 53"| AG["AdGuard Home"]
    AG --> RULES{"Reglas y filtros<br/>6 listas<br/>16 reglas propias"}
    RULES -->|"bloqueado"| BLK["Respuesta de bloqueo"]
    RULES -->|"reescritura"| LOC["Nombres internos<br/>split-DNS"]
    RULES -->|"permitido"| CACHE["Caché 16 MB<br/>validación DNSSEC"]
    CACHE -->|"DoH, balanceado"| UP1["dns.google"]
    CACHE -->|"DoH, balanceado"| UP2["dns.cloudflare.com"]
```

### Flujo de acceso (LAN, Tailscale, Internet)

```mermaid
flowchart TB
    subgraph Internet
        USER["Usuario remoto"] -->|"HTTPS"| EDGE["Cloudflare edge"]
    end

    subgraph Host["Host Ubuntu"]
        FW["ufw<br/>entrada denegada por defecto"]
        CFD["cloudflared<br/>solo túnel saliente"]
        TS["tailscaled<br/>exit node + Tailscale SSH"]
        AGUI["AdGuard admin + DNS"]
        SVC["Servicios web<br/>redes Docker"]
        CHAIN["Cadena DOCKER-USER<br/>política de salida"]
    end

    EDGE -. "túnel abierto por el host" .- CFD
    CFD --> SVC
    TAILNET["Dispositivo de la tailnet"] -->|"WireGuard"| TS
    LANDEV["Dispositivo LAN"] -->|"solo subred permitida"| FW --> AGUI
    SVC --> CHAIN
    CHAIN -->|"LAN, Tailscale y rangos privados: descartado"| X["✗"]
```

Nota: el envío de DNS de Tailscale (CorpDNS) está desactivado, así que los dispositivos de la tailnet mantienen su propio resolutor salvo que se configure a mano.

---

## Stack

| Componente | Imagen | Función |
|------------|--------|---------|
| AdGuard Home | `adguard/adguardhome` | Filtrado DNS, reescrituras, upstreams DoH, registro de consultas (30 días) |
| cloudflared | `cloudflare/cloudflared` | Túnel saliente a Cloudflare, entrada a servicios internos |
| Tailscale | `tailscale/tailscale` | VPN en malla, exit node, Tailscale SSH |
| docker-socket-proxy | `tecnativa/docker-socket-proxy` | API de Docker filtrada y de solo lectura para los consumidores |
| ufw / iptables | host | Política de entrada y cadena de salida `DOCKER-USER` |

---

## Funcionalidades

- **Filtrado:** seis listas de bloqueo de HaGeZi y de la comunidad (inteligencia de amenazas, anuncios y rastreadores, TLD abusados, bypass de DNS cifrado/VPN/Tor/proxy, contenido adulto). Filtro parental activado.
- **Split-DNS:** las reescrituras asignan nombres de servicios internos a direcciones de la LAN, así que se resuelven localmente sin publicarse.
- **Upstream cifrado:** dos upstreams DNS-over-HTTPS en modo balanceado, resolutores bootstrap definidos, validación DNSSEC activa.
- **Límites y caché:** 50 consultas/s por cliente, caché de 16 MB.
- **Publicación por túnel:** los servicios web son accesibles a través de Cloudflare sin puerto redirigido en el router.
- **Acceso remoto:** Tailscale para administración y SSH; exit node anunciado para dispositivos de confianza.
- **Docker API con mínimo privilegio:** el socket se monta en solo lectura detrás de un proxy que solo permite llamadas de inspección (contenedores, imágenes, redes, eventos, estadísticas, info). Escrituras, exec, arranque, parada y reinicios están denegados.

---

## Decisiones de seguridad

| Área | Decisión | Por qué |
|------|----------|---------|
| Puertos de entrada | Ninguno abierto en el router. El acceso web público pasa por `cloudflared`. | El túnel es solo saliente; no hay IP expuesta que escanear. |
| Firewall del host | `ufw` deniega la entrada por defecto. Listas de permitidos por subred LAN para DNS y puertos de administración. HTTPS de entrada solo desde los rangos IP publicados por Cloudflare. | Las interfaces de administración solo son alcanzables desde la LAN. |
| Salida de Docker | `DOCKER-USER` descarta el tráfico de las subredes Docker de agentes hacia la LAN, Tailscale (CGNAT) y rangos privados. | Un contenedor de agente comprometido no puede saltar a la red de casa. |
| API de Docker | Proxy del socket con lista blanca de solo lectura, alcanzable solo en su red Docker y no publicado en el host. | Limita lo que un consumidor comprometido puede hacer con la API de Docker. |
| Administración de AdGuard | Dos usuarios administradores, 5 intentos fallidos y luego bloqueo de 15 minutos. Interfaz de administración solo en LAN. | Protección contra fuerza bruta en la única interfaz de escritura. |
| Exposición DNS | DNS servido a la LAN. Ningún resolutor publicado en Internet. | Evita un resolutor abierto. |
| DNS cifrado | Las consultas upstream son DoH. El listener local DoT/DoH no está activado. | Privacidad hacia el upstream sin operar un endpoint TLS público. |
| Tailscale | ShieldsUp desactivado, Tailscale SSH activo, CorpDNS desactivado. | Ruta de administración remota sin cambiar el DNS de todos los dispositivos de la tailnet. |
| Credenciales del túnel | En directorios de ejecución montados, excluidos de git. | Los secretos nunca entran en el repositorio. |

### Limitaciones conocidas

- El listener de DNS cifrado (DoT en 853) está definido en la configuración, pero TLS no está activado; los clientes no pueden usar este resolutor por DoT/DoH.
- La interfaz de administración de AdGuard se sirve por HTTP en la LAN; la sección TLS de su configuración está desactivada.
- Los consumidores del proxy del socket y la lista de nombres publicados no se documentan aquí.

---

## Docker Compose

- [`docker-compose.example.yml`](docker-compose.example.yml) es una versión sanitizada de los servicios anteriores.
- [`.env.example`](.env.example) lista las variables, solo con placeholders.

```bash
cp .env.example .env        # rellena valores reales, nunca subas .env
docker compose -f docker-compose.example.yml --env-file .env up -d
```

---

## Capturas

Página de inicio de sesión de AdGuard Home (la interfaz de administración es solo LAN):

![Página de inicio de sesión de AdGuard Home](docs/screenshots/adguard-login.png)

Las capturas del panel, los filtros y las reescrituras están pendientes.

---

## Origen / configuración en este servidor

- Contenedor de AdGuard Home creado: **2026-10-20** (`docker inspect`, campo `Created`).
- Contenedores de cloudflared y Tailscale creados: **2026-10-22**.
- El estado vive en directorios montados por servicio; todos los contenedores usan `restart: unless-stopped`.

---

## Aviso sobre la documentación

Este repositorio documenta configuración y decisiones. No incluye código upstream.

Los proyectos upstream conservan sus licencias: AdGuard Home (GPL-3.0), cloudflared (Apache-2.0), cliente de Tailscale (BSD-3-Clause), docker-socket-proxy (MIT). Las listas de bloqueo las mantienen sus autores. Esta documentación se distribuye bajo AGPL-3.0 (ver [LICENSE](LICENSE)).

Todas las IPs, dominios, nombres de host, puertos, cuentas y credenciales se sustituyen por placeholders como `example.com`, `<SERVER_IP>` o `<TOKEN>`.

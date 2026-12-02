# Despliegue de La Veinte Digital en Hostinger

> Documento para el agente encargado de La 20. Última actualización: 2026-12-01.
> **No contiene contraseñas.** La clave root del VPS se entrega por canal aparte.

## Contexto y reglas del servidor

VPS de Hostinger **compartido** con otro proyecto que administra otro agente.

- IP: `2.25.120.165` — usuario `root` (contraseña por canal seguro, rotar si se filtró).
- SO: Ubuntu 26.04 LTS · 7.7 GB RAM · 96 GB disco · Docker + Caddy.

### Reglas obligatorias

1. Todo el proyecto vive en `/opt/lvd`. No usar `/opt` para otra cosa.
2. Proyecto Docker `lvd` (contenedores `lvd-*`).
3. Puertos permitidos, solo en `127.0.0.1`: `18000` (API Supabase/Kong), `13001` (web), `16543` (pooler).
   **Nunca** usar 80, 443, 5432, 8000 ni 3000.
4. No modificar `/etc/caddy/Caddyfile` salvo la línea `import /etc/caddy/lvd-sites.caddy` ya existente.
   Los sitios de La 20 van solo en `/etc/caddy/lvd-sites.caddy`.
5. No reiniciar, borrar ni hacer `docker prune` global. No tocar contenedores ajenos a `lvd-*`.
6. Tras tocar Caddy: `caddy validate --config /etc/caddy/Caddyfile --adapter caddyfile` y, si es válido, `systemctl reload caddy`.

## Arquitectura desplegada

### A) Supabase self-hosted

- Directorio: `/opt/lvd/supabase`
- Compose (siempre con estas 3 capas):

```bash
cd /opt/lvd/supabase
COMPOSE="docker compose -p lvd -f docker-compose.yml -f docker-compose.override.yml -f docker-compose.lvd.yml"
$COMPOSE ps
```

- Contenedores: `lvd-db`, `lvd-api-gw` (Kong, 18000), `lvd-auth`, `lvd-rest`, `lvd-storage`,
  `lvd-realtime`, `lvd-meta`, `lvd-studio`, `lvd-imgproxy`, `lvd-auth-templates`, `lvd-pooler`.
- `.env`: `/opt/lvd/supabase/.env` (`POSTGRES_PASSWORD`, `JWT_SECRET`, `ANON_KEY`,
  `SERVICE_ROLE_KEY`, claves S3, `GOOGLE_SECRET`, etc.). **No subir a git.**
- Base de datos: Postgres 17 dentro de `lvd-db`, base `postgres`.
- Storage: `/opt/lvd/supabase/volumes/storage/stub/stub/union-private`
- Verificación:

```bash
curl -s -o /dev/null -w "%{http_code}\n" -H "apikey: $ANON" \
  "http://127.0.0.1:18000/rest/v1/union_workers?select=id&limit=1"
```

### B) Web La 20 (Next.js)

- Directorio: `/opt/lvd/laveinte-app`
- Imagen: `lvd-web:local`
- Contenedor: `lvd-web` → `127.0.0.1:13001:3000`
- `.env`: `/opt/lvd/laveinte-app/.env` (origen: `/root/lvd/laveinte.env`)
- Dockerfile usado: `Dockerfile.src` (multi-stage, Node 22).
- Verificación:

```bash
curl -s -o /dev/null -w "%{http_code}\n" -H "Host: la20.com.mx" http://127.0.0.1:13001/api/health
```

### C) Caddy y DNS

`/etc/caddy/lvd-sites.caddy`:

```caddy
la20.com.mx, www.la20.com.mx {
    encode zstd gzip
    reverse_proxy 127.0.0.1:13001
}

supabase.la20.com.mx {
    encode zstd gzip
    reverse_proxy 127.0.0.1:18000
}
```

DNS en Neubox (`ns30*.cloud-mx-ns.net`), tipo A → `2.25.120.165`:
`la20.com.mx`, `www.la20.com.mx` (CNAME a `la20.com.mx`), `supabase.la20.com.mx`.

### D) Artefactos en `/root/lvd`

`db_20261128.dump`, `storage_20261128.tar.gz`, `supabase-app.tar.gz`, `laveinte-app.tar.gz`,
`lvd-src.tar.gz`, `supabase.env`, `laveinte.env` y scripts de despliegue. **No borrar.**

## Código fuente

- Repo: `https://github.com/ChronosBVRX/La-Veinte-Digital.git` — rama `main`.
- Copia local del dueño: `C:\Users\Axel Rosete\Desktop\La Veinte Digital`.

## Desplegar una nueva versión de la web

1. Actualizar código en `/opt/lvd/laveinte-app` (git pull o copiar, conservando `.env`).
   La app espera el **código fuente** (`src/`, `scripts/`, `package*.json`, `next.config.ts`,
   `tsconfig.json`, `postcss.config.mjs`, `public/`).
2. Rebuild:

```bash
cd /opt/lvd/laveinte-app
docker build -f Dockerfile.src -t lvd-web:local .
```

3. Reemplazar contenedor:

```bash
docker rm -f lvd-web
docker run -d --name lvd-web --restart unless-stopped \
  -p 127.0.0.1:13001:3000 --env-file .env lvd-web:local
```

4. Verificar `docker logs --tail 30 lvd-web` y `/api/health`.
5. Si el build falla por memoria: `Dockerfile.src` ya incluye
   `ENV NODE_OPTIONS=--max-old-space-size=4096`. No quitarlo.

## Cambiar configuración de Supabase

1. Editar `/opt/lvd/supabase/.env` (UTF-8 sin BOM; si viene de Windows, quitar CRLF).
2. `cd /opt/lvd/supabase && $COMPOSE up -d --force-recreate --no-deps <servicio>`
3. No recrear `lvd-db` sin necesidad: los datos viven en el volumen Docker de ese contenedor.

## Migraciones y restauraciones (crítico)

Los servicios Supabase ejecutan migraciones al arrancar. Si la BD ya está restaurada, deben
encontrar las tablas de migraciones de cada esquema.

- **No** usar `--no-privileges` al restaurar un dump de Supabase (rompe los GRANT de
  `anon`, `authenticated` y `service_role`).
- Restaurar como `supabase_admin` en la base `postgres`.
- Si un servicio falla por permisos, revisar:
  - contraseñas de roles (`authenticator`, `supabase_auth_admin`, `supabase_storage_admin`,
    `supabase_realtime_admin`, `supabase_admin`, `postgres`) = `POSTGRES_PASSWORD`;
  - `search_path` de cada rol (`auth`, `storage`, `realtime`);
  - ownership de tablas/esquemas a su rol de servicio;
  - `GRANT ALL` en `public` a `anon`, `authenticated`, `service_role`.
- Errores ya resueltos:
  - `must be owner of table users` → `ALTER TABLE auth.<tabla> OWNER TO supabase_auth_admin;`
  - `new row violates row-level security policy for table migrations` → ownership de
    `storage` a `supabase_storage_admin`.
- Kong necesita los archivos de `/opt/lvd/supabase/volumes/api/envoy`
  (`docker-entrypoint.sh`, `envoy.yaml`, etc.). Si faltan, `api-gw` no arranca.

## Respaldos (mantener)

Cron diario a las 03:00:

```bash
mkdir -p /opt/lvd/backups
docker exec lvd-db pg_dump -U supabase_admin -d postgres -Fc -f /tmp/db.dump
docker cp lvd-db:/tmp/db.dump /opt/lvd/backups/db_$(date +%Y%m%d).dump
docker exec lvd-db rm -f /tmp/db.dump
tar -czf /opt/lvd/backups/storage_$(date +%Y%m%d).tar.gz \
  -C /opt/lvd/supabase/volumes/storage/stub/stub union-private
```

Retención sugerida: 14 días. Verificar que el dump pese >100 MB.

## Verificación final

```bash
curl -s -o /dev/null -w "web:%{http_code}\n"  https://la20.com.mx/api/health
curl -s -o /dev/null -w "api:%{http_code}\n"  https://supabase.la20.com.mx/rest/v1/
docker ps --format "{{.Names}} {{.Status}}" | grep lvd
```

Esperado: web `200`, api `401` sin apikey (normal), contenedores `healthy`.

## Datos esperados

| Tabla | Filas |
|---|---|
| `public.union_workers` | 2,572 |
| `public.union_worker_import_rows` | 14,827 |
| `public.union_parking_records` | 2,656 |
| `storage.objects` | 443 |

## No hacer

- No cambiar la IP ni el DNS.
- No mover La 20 de vuelta a Oracle.
- No exponer Postgres (5432) a Internet.
- No tocar `sistema.tsclogisticmx.com` ni contenedores ajenos a `lvd-*`.

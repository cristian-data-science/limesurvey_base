# LimeSurvey Base (Docker Compose)

Despliegue mínimo de LimeSurvey con MariaDB usando Docker Compose. Incluye persistencia y variables para configurar credenciales y URL pública sin exponer datos sensibles.

## Requisitos
- Docker y Docker Compose instalados

## Estructura
- `docker-compose.yml`: define los servicios `db` (MariaDB) y `limesurvey` (Apache)
- Volúmenes: `db_data`, `limesurvey_upload`

## Puesta en marcha rápida
1. Ajusta variables en `docker-compose.yml` o usa un archivo `.env` (recomendado).
2. Inicia los contenedores:
   - Fondo: `docker compose up -d`
   - Primer plano (logs): `docker compose up`
3. Accede a la app: `http://localhost:8080` (o tu dominio/IP pública)

## Variables clave
- Base de datos (servicio `db`):
  - `MYSQL_ROOT_PASSWORD`
  - `MYSQL_DATABASE` (por defecto: `limesurvey`)
  - `MYSQL_USER` (por defecto: `limesurvey`)
  - `MYSQL_PASSWORD`
- Aplicación (servicio `limesurvey`):
  - `DB_TYPE` (mysql)
  - `DB_HOST` (db)
  - `DB_PORT` (3306)
  - `DB_NAME`, `DB_USERNAME`, `DB_PASSWORD`
  - `ADMIN_USER`, `ADMIN_PASSWORD`, `ADMIN_EMAIL`
  - `BASE_URL` (URL pública exacta, sin `/` final)
  - `TZ` (zona horaria)

### Ejemplo `.env` (recomendado; no lo subas a GitHub)
```
MYSQL_ROOT_PASSWORD=strong_root_password
MYSQL_DATABASE=limesurvey
MYSQL_USER=limesurvey
MYSQL_PASSWORD=strong_db_password

ADMIN_USER=admin
ADMIN_PASSWORD=strong_admin_password
ADMIN_EMAIL=admin@example.com

# Usa tu dominio o IP pública (sin slash final)
BASE_URL=https://tu-dominio.ejemplo
TZ=America/Santiago
```
Luego referencia estas variables en `docker-compose.yml` como `${VARIABLE}`.

## Persistencia
- `db_data` -> `/var/lib/mysql`
- `limesurvey_upload` -> `/var/www/html/upload`

## Notas de seguridad
- Cambia todas las contraseñas por valores robustos.
- Evita commitear `.env`, backups o datos sensibles.
- No publiques tu IP/dominio real en el repositorio: usa placeholders (p. ej., `https://tu-dominio.ejemplo`).

## Solución de problemas
- CSS/JS no cargan o assets apuntan a `http://localhost:8080`:
  - Verifica que `BASE_URL` coincida con la URL pública real (incluye esquema http/https).
  - Si usas proxy inverso (Nginx/Traefik), asegúrate de pasar `X-Forwarded-Proto` y `X-Forwarded-Host` a la app.
  - Reinicia contenedores tras cambiar `BASE_URL`.
- Errores de conexión a BD: confirma credenciales y que `DB_HOST=db` es resoluble desde el contenedor `limesurvey`.

## Comandos útiles
- Ver logs: `docker compose logs -f limesurvey`
- Reiniciar solo la app: `docker compose restart limesurvey`
- Apagar: `docker compose down` (agrega `-v` si quieres borrar volúmenes)

---
Este README evita exponer IP/dominio. Sustituye placeholders localmente y usa `.env` para credenciales.

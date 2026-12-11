# Odoo 19 - CicloVivo

Odoo 19 y PostgreSQL 18 desplegados con Docker.

## Arranque

```bash
docker compose up -d
```

Abrir http://localhost:8069 y crear la base de datos `odoo`.

## Parada

```bash
docker compose down
```

## Contenido

- `docker-compose.yml`
- `config/odoo.conf`
- `secrets/postgres_password.txt`

## Servicios y datos

- **Odoo (`web`)** ofrece la aplicación en `http://localhost:8069`. El puerto está enlazado a `127.0.0.1`, por lo que solo es accesible desde el propio equipo.
- **PostgreSQL (`db`)** almacena la base de datos y debe estar disponible antes de que arranque Odoo.
- Los datos persistentes se guardan en `volumesOdoo/`: `dataPostgreSQL/` para PostgreSQL y `odoo/` para los datos de Odoo. La configuración monta también `volumesOdoo/addons/` para módulos adicionales.

## Desarrollo

Para iniciar Odoo con las opciones de desarrollo definidas en `compose.dev.yml` e inicializar la base de datos `odoo`:

```bash
docker compose -f docker-compose.yml -f compose.dev.yml up -d
```

Para consultar los registros durante la puesta en marcha:

```bash
docker compose logs -f web db
```

## Antes de una demo

Revisa `config/odoo.conf` y cambia `admin_passwd` por una clave maestra propia antes de utilizar el entorno en una demo compartida. Mantén también protegidos los secretos de PostgreSQL y no publiques sus valores. El acceso a `localhost` limita la exposición de la interfaz, pero no sustituye estas medidas.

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
- `ENTREGA.md`

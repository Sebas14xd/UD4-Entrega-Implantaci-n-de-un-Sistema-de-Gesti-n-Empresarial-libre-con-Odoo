# Odoo 19 para CicloVivo

## Proyecto

CicloVivo es un taller urbano de bicicletas eléctricas con alquiler por horas, mantenimiento preventivo y recuperación de componentes. El proyecto organiza en un único ERP las consultas, presupuestos y ventas, las reparaciones, el inventario de repuestos y la facturación. La propuesta responde a problemas concretos: trabajos que se pierden entre mensajes, repuestos sin trazabilidad y clientes que no saben cuándo estará lista su bicicleta.

## Qué contiene el repositorio

- `docker-compose.yml`: servicios Odoo 19 y PostgreSQL 18, red privada, comprobación de salud, secreto de base de datos y almacenamiento persistente.
- `config/odoo.conf`: configuración de Odoo y contraseña maestra local para crear/gestionar la base de datos.
- `secrets/postgres_password.txt`: contraseña de PostgreSQL usada por ambos contenedores.
- `volumesOdoo/`: datos persistentes locales; no se suben al repositorio.
- `capturas/`: destino de las evidencias reales de la práctica.
- `ENTREGA.md`: guía paso a paso, configuración funcional, recorrido de demostración y lista de evidencias.

## Inicio rápido

Requiere Docker Desktop con el motor Linux iniciado. En PowerShell, desde esta carpeta:

```powershell
docker compose config
docker compose up -d
docker compose ps
```

Espera a que `db` figure como `healthy` y `web` como `running`. Abre <http://localhost:8069>. La clave maestra inicial local está en `config/odoo.conf`; cámbiala antes de compartir el repositorio. Crea una base de datos llamada `odoo`, selecciona el idioma español y configura la empresa siguiendo `ENTREGA.md`.

Para detener sin borrar datos: `docker compose down`. Para volver a iniciar: `docker compose up -d`. No uses `docker compose down -v` ni borres `volumesOdoo` si quieres conservar la base de datos y el filestore.

## Seguridad y publicación

Las contraseñas incluidas son de laboratorio y deben cambiarse antes de exponer el servicio o subir el repositorio a un remoto público. El puerto web se publica solo en `127.0.0.1`; PostgreSQL no publica ningún puerto. No publiques los directorios persistentes, secretos ni capturas que muestren datos personales. El `.gitignore` excluye los datos locales de Odoo y PostgreSQL.

## Estado de las evidencias

Las imágenes deben tomarse del Odoo levantado y configurado en el equipo. No se incluyen capturas simuladas. El archivo `capturas/README.md` especifica las capturas necesarias para acreditar despliegue, persistencia, configuración y flujo empresarial.

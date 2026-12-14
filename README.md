# Convenia

Comparador de precios de supermercado en Colombia: D1, Éxito, Carulla, Jumbo y Olímpica. Nació durante un intercambio en Bucaramanga, donde no tenía forma de saber si algo era caro o barato.

La app permite buscar un producto, ver su historial de precios y armar una lista para saber dónde conviene comprarla.

```
Scrapers  →  ETL y homologación  →  PostgreSQL (con historial)  →  API FastAPI  →  App Flutter
```

| Carpeta | Contenido |
|---|---|
| [`scraper/`](scraper/README.md) | Recolección de productos y precios. D1 se lee desde el HTML; las otras cuatro cadenas usan VTEX. |
| [`etl/`](etl/README.md) | Limpieza, ciclo de vida de cada producto y [homologación](etl/homologacion/README.md) entre tiendas. |
| `database/` | Migraciones SQL. |
| [`backend/`](backend/README.md) | API REST en FastAPI. |
| [`mobile/`](mobile/README.md) | App Android en Flutter. |
| `docs/` | Requisitos y documentación. |
| `deploy/` | Tareas programadas y auditorías de datos. |

## Ejecutar

1. Copia `.env.example` como `.env` y completa la conexión a PostgreSQL.
2. Aplica las migraciones: `python database/run_migrations.py`.
3. Levanta la API y la app siguiendo los README de `backend/` y `mobile/`.

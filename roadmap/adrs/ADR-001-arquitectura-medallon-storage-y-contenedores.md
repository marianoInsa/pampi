# ADR-001: Arquitectura de Datos Medallón Híbrida Ligera, Contenedores GHCR y Despliegue Público Austero

| Campo | Valor |
| --- | --- |
| **ID** | `ADR-001` |
| **Fecha** | `2026-12-30` |
| **Estado** | `Aprobado` |
| **Spike origen** | `SPIKE-01` (`KB-001`) |
| **Aprobado por** | `Propietario Humano (HITL)` |

---

## 1. Contexto y Requisitos

PAMPI requiere almacenar y procesar series hidrométricas, alertas y grillas meteorológicas/satelitales de múltiples fuentes (`DP-002`) preservando linaje completo desde datos crudos hasta productos cartográficos y predictivos (`RF-03`, `RF-04`, `RF-05`, `RNF-10`), previniendo fuga temporal (`RNF-11`) y operando bajo austeridad estricta (`RNF-03`, `1 dev + agentes`, sin clústeres pesados ni lock-in propietario `RNF-16`).

Adicionalmente, `DP-007` exige soporte unificado para `EPSG:4326 + POSGAR 2007 / UTM 21S + EGM2008/IGN` con tabla de equivalencias de ceros de puerto; `DP-012` exige Capa Bronce histórica completa en `Parquet/Zstd` particionada por fuente/mes y Plata compactada mensualmente; y `DP-004` exige arquitectura 100% en contenedores publicados en `ghcr.io`, ejecutable localmente vía `docker compose` y desplegable públicamente dentro de los límites reales de **Azure for Students** (`$100 USD/año`), contemplando **Dagster** desde el día 1.

## 2. Decisión Tomada

1. **Almacenamiento y Procesamiento Medallón (Alternativa C — Híbrida Ligera)**:
   - **Capa Bronce, Plata y Oro analítica**: Archivos inmutables y columnares **`Parquet/Zstd`** y **`GeoParquet`** (series, estaciones, vectores) junto con **`COG / Zarr`** (grillas de lluvia/pronóstico) sobre almacenamiento compatible S3 (**Cloudflare R2** en público / **MinIO** o volumen local en `docker compose`).
   - **Motores de procesamiento**: **`DuckDB` (`spatial`, `httpfs`) + `Polars`** en proceso (núcleos C++/Rust, cero servidor analítico permanente). En la PoC de `SPIKE-01` (`876,000` registros horarios), `DuckDB` resolvió consultas *point-in-time* + bounding box en `11.5 ms` (vs `117.1 ms` en SQLite) y `Polars` calculó ventanas móviles 24h/72h/30d en `41.1 ms` con idempotencia verificada.
   - **Estado transaccional mínimo**: **`SQLite`** (con interfaz portable hacia PostgreSQL ligero) exclusivamente para estado interno de **Dagster**, estado de conectores, tabla de equivalencias verticales (`DP-007`) y caché local de fallback (`DP-009`).
2. **Empaquetado y Topología de Contenedores (`DP-004`)**:
   - Todas las piezas se empaquetan en contenedores Docker multi-stage (usuario no-root, sin secretos embebidos) publicados en **GitHub Container Registry (`ghcr.io`)**.
   - **Despliegue local / self-hosted**: `docker compose` completo (`Caddy` con TLS y rate-limit, `pampi-api`, `pampi-web`, `dagster-webserver` + `dagster-daemon`, `Valkey`, `MinIO`).
   - **Despliegue público austero (`~$0–$5/mes`)**: Frontend estático en **Cloudflare Pages** + capas `PMTiles`/`GeoParquet`/`COG` en **Cloudflare R2** (0 USD egress) + API bajo demanda (`pampi-api`) en **Azure Container Apps (Consumption)** con *scale-to-zero* + ingesta **Dagster** ejecutada como trabajos programados efímeros (**Azure Container Apps Jobs** o **GitHub Actions**), evitando el costo de una VM `B2s` 24/7 (`~$30.37/mes`) o fallos OOM en `B1s` (`1 GiB RAM`).
   - **Hardening y Rate-Limiting**: WAF/Rate-Limiting en borde (Cloudflare / Caddy), `slowapi` en FastAPI resolviendo cliente únicamente desde cabeceras de proxy confiable (sin persistir IPs crudas ciudadanas en logs, `RNF-18`), cabeceras de seguridad HTTP (`HSTS`, `CSP`) y cero secretos embebidos en imágenes.

## 3. Alternativas Descartadas

| Alternativa | Motivo principal de descarte |
| --- | --- |
| **Alt. A: Lakehouse sin servidor puro (sin DB transaccional)** | Dificulta gestionar concurrencia y atomicidad en metadatos mutables pequeños (estado de Dagster, conectores y equivalencias verticales) sin introducir locks manuales. |
| **Alt. B: PostgreSQL + PostGIS + TimescaleDB centralizado** | Exige servidor relacional persistente 24/7 con mayor RAM base en reposo (`>1–2 GiB`), backups pesados para grillas históricas y rompe el presupuesto gratuito de Azure for Students. |
| **VM única Azure `B1s` o `B2s` 24/7 para todo el stack** | `B1s` (`1 GiB`) sufre OOM con Dagster + DuckDB; `B2s` (`~$30.37/mes`) agota el crédito anual de `$100` en ~3 meses. |

## 4. Consecuencias

- **Austeridad operativa, latencia y concurrencia (`RNF-01..03`, `RNF-06`)**: Cero consumo de cómputo analítico en reposo; lectura por rango HTTP desde R2/S3; el caché por unidad hidrológica y *scale-to-zero* mantienen el despliegue público dentro del tier gratuito o mínimo.
- **Trazabilidad, rigor científico y anti-fuga (`RNF-10..12`)**: El particionado físico `fuente/año-mes` en Bronce `Parquet/Zstd`, la separación estricta de `event_time`/`issue_time`/`target_time` y el linaje nativo de activos de Dagster garantizan reprocesamiento idempotente y consultas *point-in-time*.
- **Licencias, portabilidad OSS y privacidad (`RNF-16`, `RNF-18`)**: 100% formatos y motores OSS (`Parquet`, `COG`, `Zarr`, `DuckDB`, `Polars`, `SQLite`, `Dagster`, `Caddy`); migración trivial entre R2, Azure Blob, MinIO o disco local vía protocolo S3/fsspec sin lock-in.
- **Mantenibilidad comunitaria y para 1 dev + agentes (`RD-04`, `RNF-04..05`)**: Un único `docker compose` reproduce el entorno completo en minutos; separación limpia entre capa de datos (archivos) y estado operativo (SQLite).

## 5. Plan de Reversión o Evolución

1. **Escalamiento de estado transaccional**: Si múltiples workers concurrentes de Dagster generan contención en SQLite, activar el adaptador PostgreSQL ligero mediante variables de entorno (`DAGSTER_PG_*`) sin cambiar los activos Medallón.
2. **Cambio de proveedor de almacenamiento o cómputo**: Si se supera el tier gratuito de Cloudflare R2 (`10 GB`) o cambia la disponibilidad de Azure for Students, cambiar únicamente las credenciales/endpoint S3 (`fsspec`/`httpfs`) hacia MinIO en un VPS dedicado o Azure Blob Storage sin modificar código de negocio ni formatos de datos.

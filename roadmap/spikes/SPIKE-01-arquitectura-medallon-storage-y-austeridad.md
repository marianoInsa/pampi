# SPIKE-01: Arquitectura Medallón, Almacenamiento y Austeridad Operativa

| Campo | Valor |
| --- | --- |
| **ID** | `SPIKE-01` |
| **Tarjeta Kanban** | `KB-001` |
| **Título** | Arquitectura de datos Medallón, motores de procesamiento y austeridad operativa |
| **Time-box** | `2–3 días` |
| **Estado** | `Cerrado` |
| **ADRs que desbloquea** | `ADR-001` |

---

## 1. Pregunta de Decisión

> ¿Qué arquitectura de almacenamiento y procesamiento para las capas Bronce, Plata y Oro ofrece mejor equilibrio entre linaje auditable, velocidad de consulta espacial/temporal, portabilidad open-source y bajo consumo de RAM/CPU para un despliegue austero (`1 dev + agentes`)?

## 2. Requisitos Vinculados

- **Dominio (`RD`)**: `RD-04`
- **Funcionales (`RF`)**: `RF-03`, `RF-04`, `RF-05`
- **No Funcionales (`RNF`)**: `RNF-03`, `RNF-09`, `RNF-10`, `RNF-16`
- **Decisiones Pendientes (`DP`)**: `DP-004`, `DP-007`, `DP-012`

## 3. Restricciones No Negociables

1. Principio rector **KEEP IT SIMPLE**, priorizando velocidad y ligereza, **sin negociar calidad**.
2. Operar sin clústeres pesados (evitar explícitamente Apache Spark) ni dependencias propietarias (`RNF-03`, `RNF-16`).
3. Preservar Capa Bronce histórica completa en formato comprimido (`Parquet/Zstd` particionado por fuente/mes, `DP-012`) con linaje y reprocesamiento idempotente (`RF-03`, `RF-04`, `RNF-10`), usando `EPSG:4326 + POSGAR 2007/UTM 21S + EGM2008/IGN` (`DP-007`).
4. Arquitectura **100% en contenedores** con imágenes en **GitHub Container Registry (`ghcr.io`)**, apta para ejecución local (`docker compose`) y **despliegue público** con rate-limiting y hardening de seguridad (`DP-004`). Investigar en este Spike los límites reales de **Azure for Students** para definir el target público.

## 4. Alternativas a Evaluar

### Alternativa A: Lakehouse sin servidor (*Cloud-Native*): GeoParquet + COG/Zarr + DuckDB Spatial + Polars (sobre R2/S3/MinIO o disco)
- **Descripción**: Candidato de referencia en [docs/STACK_EXPLORATORIO.md](../../docs/STACK_EXPLORATORIO.md). Tablas vectoriales y series en Parquet/GeoParquet particionado, grillas en COG/Zarr y procesamiento vectorizado en memoria con DuckDB Spatial y Polars.
- **Ventajas**: Cero servidor de base de datos permanente, compresión alta, lectura por rango, paralelismo nativo en CPU.
- **Desventajas / Riesgos**: Concurrencia de escritura simultánea requiere disciplina de particionamiento atómico; menor soporte transaccional tradicional para catálogos mutables pequeños.

### Alternativa B: Base Relacional Geoespacial Centralizada (PostgreSQL + PostGIS + TimescaleDB)
- **Descripción**: Almacenar series hidrométricas en hypertables de TimescaleDB, geometrías en PostGIS y metadatos de linaje en el mismo motor relacional, reservando archivos objeto solo para rasters crudos.
- **Ventajas**: ACID nativo, concurrencia multi-escritor madura, ecosistema SQL estándar y fácil integración con herramientas GIS.
- **Desventajas / Riesgos**: Mayor consumo base de RAM en reposo, respaldo más pesado para grandes volúmenes históricos de grillas y necesidad de administrar un servidor persistente.

### Alternativa C: Arquitectura Híbrida Ligera (Archivos Bronce/Rasters en S3/Disco + DuckDB Analítico + SQLite/PostGIS Mínimo para Estado)
- **Descripción**: Mantener Bronce y series masivas en Parquet/COG/Zarr consultados por DuckDB/Polars, usando una base transaccional mínima (SQLite o PostgreSQL ligero) exclusivamente para estado de conectores, tabla de equivalencias verticales y caché de metadatos.
- **Ventajas**: Combina inmutabilidad y compresión columnar con transacciones simples para metadatos operativos.
- **Desventajas / Riesgos**: Introduce dos motores de persistencia distintos que mantener sincronizados.

## 5. Criterios Ponderados de Evaluación

| Criterio | Peso (%) | Cómo se mide | Alt. A (Lakehouse puro) | Alt. B (PostGIS + TimescaleDB) | Alt. C (Híbrida Ligera) |
| --- | ---: | --- | ---: | ---: | ---: |
| Calidad y Trazabilidad de Datos | 25% | Inmutabilidad Bronce, reprocesamiento e idempotencia | 8.5 | 8.0 | 9.5 |
| Austeridad Operativa y Velocidad | 25% | RAM pico, CPU reposo, latencia de agregación espacial | 9.5 | 5.5 | 9.0 |
| Rigor Científico / Anti-Fuga | 20% | Facilidad de particionado y consultas *point-in-time* | 9.0 | 8.5 | 9.5 |
| Extensibilidad y Portabilidad OSS | 15% | Despliegue local/self-hosted sin lock-in | 9.5 | 8.0 | 9.0 |
| Simplicidad (1 Dev + Agentes) | 15% | Complejidad operativa, backups y tests | 8.5 | 7.0 | 8.5 |
| **Total Ponderado** | **100%** | | **9.00** | **7.33** | **9.15** |

## 6. Prueba de Concepto (PoC) Mínima Verificable

- **Alcance de la PoC**:
  1. Benchmark efímero en `/tmp` con `uv` (`duckdb`, `polars`, `pyarrow` vs `sqlite3`) sobre `876,000` registros (`100` estaciones × `1 año` horario): compresión `Parquet/Zstd`, cálculo lazy de ventanas móviles (24h/72h/30d), consulta *point-in-time* + bounding box espacial y verificación de idempotencia.
  2. Investigación de límites reales de **Azure for Students** y topología de contenedores `ghcr.io` contemplando **Dagster** desde el día 1.
- **Criterio de éxito de la PoC**: Medir tamaño en disco, RAM pico, latencia de consulta, idempotencia `True` y viabilidad dentro del crédito anual de `$100 USD` de Azure for Students.
- **Evidencia adjunta / notas**:
  - **Métricas observadas de PoC (`876,000` filas sintéticas)**:
    - Tamaño: `CSV = 36.06 MB`, `SQLite = 37.01 MB`, `Parquet/Zstd = 0.05 MB` (`749.80x` sobre serie sintética repetitiva).
    - Escritura: `Parquet/Zstd = 12.2 ms` vs `SQLite = 987.8 ms`.
    - Consultas: `Polars` lazy rolling 24h/72h/30d + bbox (`36` estaciones) = `41.1 ms` (`0.01 MB` en heap Python; ejecución en Rust); `DuckDB` *point-in-time* + bbox (`18` estaciones) = `11.5 ms` vs `SQLite = 117.1 ms`.
    - Idempotencia de reprocesamiento: `True` (igualdad exacta byte/esquema entre pasadas).
  - **Límites verificados de Azure for Students (`DP-004`)**:
    - Crédito `$100 USD/año`; `Standard_B1s` (`1 GiB RAM`, gratis 12m) sufre OOM con `Dagster + DuckDB`; `Standard_B2s` (`4 GiB RAM`) cuesta `~$30.37/mes` en East US (`~$49.06/mes` Brazil South) y agotaría el crédito en ~3 meses.
    - **Azure Container Apps (Consumption)** ofrece grant gratuito mensual permanente (`180k vCPU-s`, `360k GiB-s`, `2M` HTTP reqs) con *scale-to-zero*, complementado por **Cloudflare R2** (`10 GB`, egress `$0` para Range Requests de `PMTiles`/`GeoParquet`/`COG`) y **Cloudflare Pages** (SPA estática gratis).

## 7. Hallazgos y Recomendación

- **Alternativa recomendada**: **Alternativa C — Arquitectura Híbrida Ligera** (`Parquet/Zstd` + `GeoParquet` + `COG/Zarr` procesados con `DuckDB Spatial + Polars`, más `SQLite` — con adaptador opcional PostgreSQL — para estado de Dagster, conectores y equivalencias verticales) + **Topología híbrida austera en contenedores (`ghcr.io`)**.
- **Justificación**: Combina la velocidad y cero servidor analítico de la Alt. A con atomicidad transaccional para metadatos mutables, mantiene *Keep It Simple* sin negociar calidad, permite despliegue local completo vía `docker compose` (`Caddy` + `MinIO` + `Valkey` + `Dagster` + `pampi-api` + `pampi-web`) y despliegue público dentro del tier gratuito (`~$0–$5/mes` con Azure Container Apps *scale-to-zero* + Jobs efímeros de Dagster + Cloudflare R2/Pages).
- **Riesgos residuales y mitigación**:
  1. *Cold start* en `scale-to-zero`: capas estáticas y `PMTiles` se sirven directo desde R2/Pages sin esperar a la API.
  2. Contención en `SQLite` si escalan workers Dagster: activar `WAL mode` en nodo único y mantener variable de entorno para conmutar a PostgreSQL ligero (`DAGSTER_PG_*`).
  3. Límite de `10 GB` gratis en R2: aplicar compactación `Zstd` (`DP-012`) y monitoreo de cuota.

## 8. Checklist de Cierre (DoD del Spike)

- [x] Al menos 3 alternativas evaluadas con evidencia o mediciones reales.
- [x] Tabla ponderada completada.
- [x] PoC mínima ejecutada y resultados registrados.
- [x] Borrador de `ADR-001` redactado usando la [plantilla de ADR](../plantillas/plantilla-adr.md): [ADR-001](../adrs/ADR-001-arquitectura-medallon-storage-y-contenedores.md).
- [x] Revisión y aprobación humana registrada antes de mover a `Hecho`.

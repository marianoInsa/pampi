# ADR-003: Grafo Hidrológico Maestro en Memoria (`rustworkx`) Serializado en Capa Oro y Motor Mecánico Determinista

| Campo | Valor |
| --- | --- |
| **ID** | `ADR-003` |
| **Fecha** | `2026-12-30` |
| **Estado** | `Aprobado` |
| **Spike origen** | `SPIKE-03` (`KB-003`) |
| **Aprobado por** | `Propietario Humano (HITL) — 2026-12-31` |

> **Aprobado por el propietario humano el 2026-12-31.** No habilita código de producción hasta superar el Gate Arquitectónico completo (`ADR-001..008`). QA emitió `APROBADO` y `security-governance-auditor` emitió `NO BLOQUEA` con mejoras documentadas; el reemplazo de `HydroRIVERS v10` por una fuente compatible sigue condicionado antes de Fase 2.

---

## 1. Contexto y Requisitos

PAMPI necesita resolver la conectividad hidrológica real de cualquier localidad para acotar los cómputos predictivos sin reglas manuales por ciudad: aportes aguas arriba, drenaje local y efectos de remanso aguas abajo (`RD-01`, `RF-10`, `RF-11`), además de calcular indicadores mecánicos y alinear series mediante tiempos de tránsito deterministas según longitud y pendiente (`RF-12`, `RF-13`). Todo debe operar bajo austeridad operativa y sin servidores pesados (`RNF-03`), permitiendo incorporar nuevas cuencas cargando topología sin rediseñar el núcleo (`RNF-04`), respetando `DP-001` (cuenca piloto Confluencia Paraguay–Paraná: Resistencia / La Leonesa / Las Palmas / Depto. Bermejo), `DP-011` (nodos explícitos de confluencia y estación aguas abajo, con nivel y pendiente hidráulica aguas abajo como features del modelo 1D) y `DP-003`/`RNF-18` (licencias y atribución; Capa Oro abierta bajo `CC-BY-4.0`).

El contexto de almacenamiento está definido por `ADR-001`: Capa Oro en `Parquet/Zstd` y `GeoParquet` sobre almacenamiento S3/compatible, sin servidor analítico permanente, y despliegue público austero con *scale-to-zero* en Azure Container Apps.

**Corrección de licencia del insumo**: la PoC de `SPIKE-03` usó `HydroRIVERS v10 / HydroSHEDS v1` solo como validación técnica descartable. Esa licencia **no es CC-BY-4.0**: prohíbe distribuir "Licensed Materials" como producto *stand-alone*, exige EULA restrictivo a usuarios finales y reclama propiedad sobre mejoras (Exhibit B de la documentación HydroSHEDS). Por tanto **no es apta para Capa Oro ni exportaciones abiertas** y queda separada de la decisión de arquitectura.

## 2. Decisión Tomada

1. **Decisión de arquitectura (independiente del dataset de entrada)**:
   - **Representación y persistencia**: Grafo Hidrológico Maestro como grafo dirigido (`PyDiGraph` de `rustworkx`, Apache-2.0), versionado en **Capa Oro** como `nodes.parquet` + `edges.parquet` (`Parquet/Zstd`) y `reaches.geoparquet` (`GeoParquet`), con relaciones tipadas `FLOWS_TO` y `BACKWATER_AFFECTS`.
   - **Nodos explícitos (`DP-011`)**: todo tramo con ≥2 hijos se tipa `confluence`; las estaciones de control aguas abajo se modelan como nodos `backwater_station` insertados en el camino de flujo (`S:PARANA-RESISTENCIA` en la PoC). El remanso se registra como relaciones `BACKWATER_AFFECTS` con **distancia fluvial y pendiente media** y umbrales configurables (`≤100 km`, pendiente media `≤2e-3` en la PoC). **La PoC no modela nivel hidráulico ni calibración**; nivel y calibración hidráulica quedan diferidos al modelo 1D bajo demanda de Fase 4 (`DP-011`).
   - **Resolución de consultas**: punto→tramo con índice espacial en memoria (`STRtree` sobre `GeoParquet`; alternativa `DuckDB Spatial` offline). La unidad hidrológica se determina sin reglas por ciudad: se recorre aguas abajo hasta la primera confluencia cuyo área aportante supera `LOCAL_JUMP_FACTOR ×` el máximo acumulado (`50` en la PoC); sus ancestros menos el drenaje local (ancestros del hijo local) definen los aportes aguas arriba; la estación alcanzada aguas abajo y las confluencias del camino con `BACKWATER_AFFECTS` definen el remanso.
   - **Motor mecánico determinista**: pendiente por tramo derivada de DEM abierto (PoC: ajuste lineal de 5 muestras bilineales de `Terrarium z10`, recorte `[1e-5, 5e-3] m/m`); velocidad `v = clip((1/n)·R^(2/3)·sqrt(S), v_min, v_max)` (`n=0.035`, `R=3.0 m`, `v ∈ [0.15, 2.5] m/s`); `lag_h = L_m/v/3600`; acumulación `lag_to_sink_h` y `lag(u→t) = lag_to_sink(u) - lag_to_sink(t)`, **válida solo si `t` está aguas abajo de `u`** en el DAG de salida única. Para un punto dentro de `r0` se interpola la fracción `φ` proyectada: distancia y lag aguas abajo usan `(1-φ)` de `r0`; los lags de aportes a la confluencia/local quedan a nivel de nodo de tramo (aproximación documentada).
   - **Versionado**: topología, parámetros físicos y DEM se identifican con `graph_version` (hash) incorporado a la clave de caché por unidad hidrológica (`DP-009`).
   - **Extensión (`RNF-04`)**: incorporar una cuenca consiste en publicar su partición de Capa Oro y recargar el grafo; el núcleo no cambia.

2. **Condición bloqueante del insumo de datos (licencia, `DP-003`/`RNF-18`)**: Esta decisión **no autoriza** el uso de `HydroRIVERS v10 / HydroSHEDS v1` en Capa Oro, productos derivados ni exportaciones (términos Exhibit B incompatibles con `CC-BY-4.0`; usado solo para validación técnica descartable de la PoC). La fuente de red hidrográfica de producción debe ser **compatible con redistribución abierta y atribución**. Candidato evaluado: **HydroSHEDS v2 Core (Américas, 1s, RIV, `CC-BY-4.0`)**, que requiere descarga/procesamiento local, definición de umbral/generalización (tiene `9,432,146` tramos en Sudamérica a 30 m/1 km², GDB `1,431 MB`) y **reejecutar la PoC/benchmark con ese dataset** antes de Fase 2/producción. Si no resulta viable, elegir otra red con licencia compatible. La atribución obligatoria (HydroSHEDS v2: Lehner et al. 2022, doi:10.1029/2022EO220167; DEM Mapzen Terrain Tiles/USGS/NOAA según `attribution.md`) se registra en `docs/FUENTES_DE_DATOS.md`, en exportaciones y en la interfaz (atribución persistente, `ADR-007`/`RF-26`).

## 3. Alternativas Descartadas

| Alternativa | Motivo principal de descarte |
| --- | --- |
| **PostgreSQL + PostGIS + `pgRouting` / CTEs recursivas** | Mismo trabajo (delimitación+lags) ~`11.3×/10.9×` más lento en p50/p95 que A en corrida inicial (`40.81/53.92 ms` vs `3.624/4.944 ms`; rerun QA `45.71/61.92 ms`); servidor persistente (pico muestreado `56.9 MiB`; `26–27 MB` base) y mayor operación/backups/migraciones; no ofrece ventaja frente a `<5 ms` de delimitación. |
| **Base de grafos dedicada (`Neo4j` / `Memgraph`)** | Mismo trabajo ~`12.1×/12.1×` más lento en p50/p95 que A inicial (`43.79/59.78 ms`; rerun QA `51.72/73.22 ms`; primera consulta fría `316–1437 ms`); pico de RAM `690.2 MiB` muestreado (`87–690 MiB` por GC); carga `9.18–10.47 s`; requiere índice espacial externo/plugin y agrega lock-in/peso operativo. |
| **Reglas manuales por ciudad o radios en km** | Contradice `RD-01`, `RF-11` y `CE-02`; no modela conectividad ni remanso; no escala (`RNF-04`). |
| **`HydroRIVERS v10 / HydroSHEDS v1` como insumo de Capa Oro** | Licencia Exhibit B no compatible con `CC-BY-4.0`/`DP-003`: prohíbe distribución *stand-alone* de Licensed Materials, exige EULA restrictivo a usuarios finales y reclama propiedad sobre mejoras. Prohibido en Capa Oro/exportaciones; solo validación técnica descartable. |

## 4. Consecuencias

- **Austeridad operativa, latencia y concurrencia (`RNF-01..03`, `RNF-06`)**: PoC con dataset descartable (18,650 nodos / 18,649 aristas de flujo): **delimitación sin lags** `p50 1.355–1.397 ms`, `p95 1.875–1.943 ms`, `máx 2.547–3.877 ms` (rerun QA `p95 1.660–1.943 ms`, `máx 3.103 ms`), cumple el SLO del spike (`p95 <5 ms`). **Delimitación + lags completos**: `p50 3.460–3.646 ms`, `p95 4.640–5.213 ms`, `p99 5.004–7.962 ms`, `máx 5.938–15.869 ms`; deterministas pero **sin margen garantizado `<5 ms`** en p95/p99/máx bajo carga; requieren precomputación/caché por estación o acotar objetivos antes de Fase 2. Capa Oro `3,447,770 B` = `3.45 MB` (`3.29 MiB`); carga `0.18–0.29 s` tablas + `1.04–1.35 s` grafo/índice; RSS Δ `+51.1–51.3 MiB` sobre tablas cargadas (base `193–258 MiB`); sin servidor en reposo. Benchmarks no homogéneos (`n=1000/50/20`) y sin prueba de concurrencia: repetir con arnés único antes de Fase 2.
- **Trazabilidad, rigor científico y anti-fuga (`RNF-10..12`)**: Topología y parámetros versionados con `graph_version`; lags repetibles (hash idéntico entre corridas); resultados de conteos/lags de aportes coinciden entre A/B/C (consultas aisladas). El grafo es independiente del tiempo de evento (sin fuga temporal). El remanso es estructural (distancia + pendiente media), sin nivel hidráulico; su calibración y el nivel aguas abajo (`DP-011`) quedan diferidos al modelo 1D bajo demanda de Fase 4. `B`/`C` no interpolan `φ` en distancia aguas abajo; A sí.
- **Licencias, portabilidad OSS y privacidad (`RNF-16`, `RNF-18`)**: Formato `Parquet`/`GeoParquet` y `rustworkx` Apache-2.0 sin lock-in de servidor. **Insumo de datos sujeto a reemplazo obligatorio**: HydroRIVERS v10/HydroSHEDS v1 rechazado para Capa Oro/exportaciones; candidato HydroSHEDS v2 `CC-BY-4.0` con atribución (Lehner et al. 2022) pendiente de integración/reejecución; DEM Mapzen Terrain Tiles requiere atribución `tilezen/joerd` (USGS SRTM/GMTED2010, NOAA ETOPO1), preferir Copernicus DEM/IGN en `SPIKE-04`. Sin PII.
- **Mantenibilidad comunitaria y para 1 dev + agentes (`RD-04`, `RNF-04..05`)**: Un proceso Python sin daemon adicional; pruebas de invariantes topológicas y reproducibilidad pendientes de automatizar. Limitaciones de la PoC: bbox trunca 74 tramos de borde (64 destinos distintos); DEM z10 con `24.4%` de tramos en pendiente mínima y `4.2%` en máxima (incluye confluencias clave); `369` teselas requeridas vs `384` en caché; parámetros Manning/remanso sin calibrar; sin datos hidrométricos reales; sin `pgRouting`; scratch nunca versionado.

## 5. Plan de Reversión o Evolución

1. **Sustitución de insumo (prioridad inmediata)**: procesar `HydroSHEDS v2` CC-BY-4.0 (Américas, RIV 1s) con umbral/generalización adecuado para la escala de PAMPI (o evaluar otra red con licencia compatible), regenerar Capa Oro, registrar atribución y reejecutar PoC/benchmark antes de Fase 2; no publicar derivados de HydroRIVERS v10.
2. **Migración a PostGIS + pgRouting**: si aparece concurrencia relacional multi-escritor o edición transaccional distribuida, adaptar el mismo esquema `nodes/edges/reaches` detrás de la interfaz de repositorio; la API de delimitación y el contrato de resultados se mantienen.
3. **Escalamiento de memoria**: particionar Capa Oro por subcuenca/unidad hidrológica si una cuenca completa no entra en RAM; conservar `SINK` explícito de borde.
4. **Evolución del remanso y lags**: reemplazar umbral estructural por features hidráulicas calibradas (`DP-011`) en el modelo 1D de Fase 4; precomputar/cachear lags por estación y optimizar/medir con arnés homogéneo y concurrencia antes de Fase 2.
5. **Cambio de librería de grafo**: el formato Parquet/GeoParquet es agnóstico; permite sustituir `rustworkx` por `NetworkX`/`igraph` detrás de la misma fachada si cambia el soporte de versiones.
6. **Versionado**: todo cambio de topología, DEM o parámetros incrementa `graph_version` e invalida caché por unidad hidrológica (`DP-009`).

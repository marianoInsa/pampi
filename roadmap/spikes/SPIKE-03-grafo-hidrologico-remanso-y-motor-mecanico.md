# SPIKE-03: Grafo Hidrológico Maestro, Remanso y Motor Mecánico

| Campo | Valor |
| --- | --- |
| **ID** | `SPIKE-03` |
| **Tarjeta Kanban** | `KB-003` |
| **Título** | Modelado del Grafo Hidrológico Maestro, efecto remanso y preprocesamiento mecánico |
| **Time-box** | `2 días` |
| **Estado** | `En Revisión / QA` (QA aprobado; auditoría `NO BLOQUEA` con mejoras; pendiente aprobación HITL) |
| **ADRs que desbloquea** | `ADR-003` |

---

## 1. Pregunta de Decisión

> ¿Cómo representar y consultar el Grafo Hidrológico Maestro —incluyendo aportes aguas arriba, drenaje local, tiempos de tránsito y efectos de remanso aguas abajo— para resolver delimitaciones en milisegundos sin reglas manuales por ciudad?

## 2. Requisitos Vinculados

- **Dominio (`RD`)**: `RD-01`
- **Funcionales (`RF`)**: `RF-10`, `RF-11`, `RF-12`, `RF-13`
- **No Funcionales (`RNF`)**: `RNF-03`, `RNF-04`, `RNF-18`
- **Decisiones Pendientes (`DP`)**: `DP-001`, `DP-003`, `DP-011`

## 3. Restricciones No Negociables

1. El riesgo no se determina por radio en kilómetros sino por conectividad hidrográfica real contemplando remanso (`RD-01`).
2. La incorporación de nuevas cuencas debe lograrse cargando su topología en el grafo sin rediseñar el núcleo (`RNF-04`).
3. Los tiempos de tránsito y los indicadores mecánicos deben resolverse determinísticamente antes de cualquier inferencia (`RF-12`, `RF-13`).
4. Operar con austeridad operativa, sin servidores pesados ni simulación hidráulica global continua (`RNF-03`).
5. Capa Oro y exportaciones abiertas bajo `DP-003` / `CC-BY-4.0` exigen insumos con licencia compatible y atribución trazable (`RNF-18`). **HydroRIVERS v10 / HydroSHEDS v1 no cumple esta condición.**

## 4. Alternativas a Evaluar

> Evaluación de motores con un subgrafo de 18,648 tramos **HydroRIVERS v10** usado **solo como validación técnica descartable** (ver sección 6: su licencia impide incorporarlo a Capa Oro abierta). El grafo de prueba resultante tiene 18,650 nodos y 18,649 aristas de flujo, más 113 relaciones `BACKWATER_AFFECTS`. La decisión de arquitectura de motor/almacenamiento es independiente del dataset de entrada.

### Alternativa A: Grafo en Memoria Serializado en Capa Oro (`rustworkx`) sobre red hidrográfica abierta compatible
- **Descripción**: Candidato de referencia en [docs/STACK_EXPLORATORIO.md](../../docs/STACK_EXPLORATORIO.md). Red dirigida `PyDiGraph` con atributos físicos (longitud, pendiente, área aportante, orden de Strahler, tipo de nodo) serializada en Capa Oro como `nodes.parquet` + `edges.parquet` (`Parquet/Zstd`) y `reaches.geoparquet` (`GeoParquet`), más índice espacial `STRtree` en memoria para resolver punto→tramo. El esquema es agnóstico al proveedor de la red.
- **Ventajas**: Delimitación sin lags `p50/p95` de `1.36–1.40 / 1.87–1.94 ms` (n=1000); sin servidor ni latencia de red; `lag_to_sink_h` precalculado permite lags deterministas en O(1) por nodo; Capa Oro de la región piloto `3,447,770 B` = `3.45 MB` (`3.29 MiB`); carga `0.18–0.29 s` tablas + `1.04–1.35 s` grafo/índice; Apache-2.0; nuevas cuencas se incorporan como particiones de Capa Oro.
- **Desventajas / Riesgos**: Requiere recarga/versionado de Capa Oro cuando cambia la topología; necesita índice espacial complementario (`STRtree`); pendiente DEM ruidosa; **el dataset debe reemplazarse antes de producción** (HydroRIVERS v10 no es utilizable; HydroSHEDS v2 CC-BY 4.0 es candidato pendiente de evaluar/reejecutar). Los lags completos no tienen margen garantizado bajo `<5 ms` en p95/p99 (ver sección 6).

### Alternativa B: Grafo Relacional con `PostgreSQL + PostGIS + pgRouting` (CTEs Recursivas)
- **Descripción**: Persistir nodos/aristas hidrográficas en PostGIS y resolver recorridos mediante `WITH RECURSIVE` junto con búsqueda espacial KNN (`<->` con índice GiST). Se probó `PostgreSQL 16.4 + PostGIS 3.4` en contenedor; la imagen no trae `pgRouting`, por lo que se midió la variante de CTEs recursivas.
- **Ventajas**: Unifica consulta espacial y topológica en SQL transaccional; mismo trabajo (delimitación+lags) con conteos y lags de aportes idénticos a la Alternativa A; ecosistema maduro.
- **Desventajas / Riesgos**: Latencia del mismo trabajo ~`11.3×/10.9×` en p50/p95 frente a A en corrida inicial (`40.81/53.92 ms`, n=50) y `45.71/61.92 ms` en rerun QA; pico de RAM muestreado `56.9 MiB` en rerun propio (post-bench inicial `36.2 MiB`, QA rerun `83.6 MiB`); persistencia `26–27 MB` de base (`~8.0 MB` tabla); carga `2.19–2.78 s` + `0.48–0.50 s` índices; exige servidor permanente, backups y migraciones para `1 dev + agentes`.

### Alternativa C: Base de Datos de Grafos Dedicada (`Neo4j` / `Memgraph`)
- **Descripción**: Modelar relaciones `FLOWS_TO` y `BACKWATER_AFFECTS` en `Neo4j 5.26.35 Community` con Cypher y resolver ancestros/descendientes y lags mediante consultas de longitud variable.
- **Ventajas**: Lenguaje de consulta expresivo; conteos y lags de aportes reproducen exactamente la Alternativa A.
- **Desventajas / Riesgos**: Mismo trabajo ~`12.1×/12.1×` en p50/p95 frente a A en corrida inicial (`43.79/59.78 ms`, n=20) y `51.72/73.22 ms` en rerun QA; primera consulta fría `316 ms` inicial / `1330–1437 ms` en reruns; pico muestreado `690.2 MiB` en rerun propio (muestreo 0.2 s; oscila `87–690 MiB` por GC; post-bench inicial `589.1 MiB`; QA rerun `522 MiB`); carga `9.18–10.47 s`; requiere índice espacial externo/plugin; agrega servidor JVM pesado, lock-in de modelo/licencia y más operación.

## 5. Criterios Ponderados de Evaluación

| Criterio | Peso (%) | Cómo se mide | Alt. A (`rustworkx` + Capa Oro) | Alt. B (PostGIS + CTE recursivas) | Alt. C (Neo4j) |
| --- | ---: | --- | ---: | ---: | ---: |
| Calidad y Trazabilidad de Datos | 25% | Fidelidad topológica en confluencias y remansos, linaje de versión del grafo | 9.0 | 8.5 | 8.0 |
| Austeridad Operativa y Velocidad | 25% | RAM ocupada, latencia de delimitación y tamaño de persistencia | 9.5 | 5.0 | 4.0 |
| Rigor Científico / Anti-Fuga | 20% | Determinismo en tiempos de tránsito e indicadores, reproducibilidad | 9.5 | 8.5 | 7.5 |
| Extensibilidad y Portabilidad OSS | 15% | Facilidad para cargar nuevas cuencas desde datos abiertos y cero lock-in | 9.0 | 8.5 | 6.5 |
| Simplicidad (1 Dev + Agentes) | 15% | Complejidad de despliegue, operación y pruebas unitarias | 9.0 | 6.0 | 4.5 |
| **Total Ponderado** | **100%** | | **9.23** | **7.25** | **6.15** |

> Los puntajes comparan motores/arquitectura sobre el mismo insumo de prueba; la licencia del dataset afecta por igual a las tres alternativas y se trata como **condición bloqueante separada** (sección 6 y `ADR-003`). El ranking de motores no autoriza el uso de HydroRIVERS v10.

## 6. Prueba de Concepto (PoC) Mínima Verificable

- **Alcance y trazabilidad de la PoC**:
  - PoC aislada y descartable en `/tmp/opencode/spike-03`; **scratch nunca se versiona**. Scripts corregidos: `dem_fetch.py` limita tamaño de tesela (`≤2 MB`), valida PNG, reintenta con backoff y usa `max_workers=8`; `load_pg.py`/`bench_b.py` leen contraseña efímera de variable de entorno (`SPIKE03_PG_PASSWORD`), sin literales en scripts; contenedores eliminados al terminar.
  - **Insumo usado (solo validación técnica descartable)**: `HydroRIVERS v10` Sudamérica (`WWF/HydroSHEDS`, 1,620,963 tramos; zip 95,257,204 B), filtrado con bbox literal `(-61.2, -30.8, -56.2, -24.0)` → **18,648 tramos**. Envolvente resultante `(-61.4854, -30.8979, -56.0708, -23.7979)` (re-filtrar por la envolvente daría 21,137; no fue el filtro usado).
  - **Licencia crítica**: `HydroRIVERS v10 / HydroSHEDS v1` **NO es CC-BY-4.0**. Su licencia propia (Exhibit B de la documentación HydroSHEDS) prohíbe distribuir "Licensed Materials" como producto *stand-alone*, exige EULA restrictivo a usuarios finales y reclama propiedad sobre mejoras; es incompatible con Capa Oro abierta bajo `CC-BY-4.0` (`DP-003`, `RNF-18`). **No puede usarse para Capa Oro, productos derivados ni exportaciones abiertas; solo sirvió para validar el motor en entorno descartable.**
  - **Sustitución evaluada**: `HydroSHEDS v2` core (Américas, 1 arc-segundo, **CC-BY-4.0**) capa `RIV` (`south_america_RIV_STREAMS_1s_v2r0`) tiene `9,432,146` tramos en Sudamérica (vs 1,620,963 v1), zip GDB `1,431 MB`, umbral de red `1 km²` a 30 m y campos `STRM_ID/STRM_DN/LENGTH_KM/UPLAND_SKM/ORD_STRAH/MAIN_BAS/...` (sin caudal medio). Lectura remota por `/vsizip//vsicurl/` del bbox piloto `(-59.6,-27.9,-57.6,-26.2)` agotó timeout de `180 s`; `/tmp` libre `~1.9 GB` resultó insuficiente para zip+extracción. **No se reejecutó la PoC con v2 en este follow-up**; requiere descarga/procesamiento local, umbral/generalización de red y nuevo benchmark antes de Fase 2. Evidencia en `/tmp/opencode/spike-03/evidence_hs2.json`.
  - **DEM**: `Terrarium z10` (Mapzen/SRTM, AWS Open Data). `dem_meta.json`: **369 teselas requeridas**, `failed: []`; se cachearon **384 PNG = 369 usadas + 15 extra** para completar la grilla 16×24 del bbox (no usadas en el cálculo; corregido).
  - Subgrafo: **18,650 nodos** (18,648 tramos + estación `S:PARANA-RESISTENCIA` + `SINK:BOUNDARY`), **18,649 aristas `FLOWS_TO`**, **113 relaciones `BACKWATER_AFFECTS`**; **74 tramos de borde** drenan a `SINK:BOUNDARY` (`64` IDs destino distintos fuera del bbox).
  - **Nodos explícitos (`DP-011`)**: todo tramo con ≥2 hijos se tipa `confluence`; confluencias clave: Bermejo–Paraguay (`R:61407596`), Paraguay–Paraná (`R:61414782`), drenaje local–Paraguay (`R:61411197`) y drenaje local–Paraná (`R:61417206`). Estación/nodo de remanso `S:PARANA-RESISTENCIA` sobre `R:61418542`.
  - **Reglas deterministas sin reglas por ciudad**: drenaje local = ancestros del hijo local aguas arriba de la primera confluencia cuyo área aportante supera `50×` (`LOCAL_JUMP_FACTOR=50`) el máximo acumulado desde el punto; aportes aguas arriba = ancestros de esa confluencia menos drenaje local y confluencia; remanso = relaciones `BACKWATER_AFFECTS` desde estación aguas abajo hacia confluencias con distancia fluvial ≤`100 km` y pendiente media ponderada ≤`2e-3`. **La PoC guarda solo `downstream_km` y `mean_slope`; no modela nivel hidráulico ni calibración** (nivel y calibración hidráulica diferidos a Fase 4 / `DP-011`).
  - **Lags deterministas**: pendiente DEM (ajuste lineal de 5 muestras bilineales, recorte `[1e-5, 5e-3] m/m`); `v = clip((1/n)·R^(2/3)·sqrt(S), 0.15, 2.5) m/s` con `n=0.035`, `R=3.0 m`; `lag_h = L_m/v/3600`; acumulación `lag_to_sink_h`; `lag(u→t) = lag_to_sink(u) - lag_to_sink(t)` **válida solo si `t` está aguas abajo de `u`** (DAG de salida única). Para el punto dentro del tramo `r0` se interpola la fracción `φ` proyectada: distancia/lag aguas abajo usan `(1-φ)` de `r0` (corregido); lags de aportes a la confluencia y lags locales quedan a nivel de nodo de tramo (aproximación documentada).
  - **Resolución de localidades** (coordenadas OSM/Nominatim): Resistencia, La Leonesa, Las Palmas y Departamento Bermejo (centroide).
- **Criterio de éxito y SLO**: El criterio del spike se interpreta como **delimitación (sin lags) con `p95 < 5 ms`** y **cálculo de lags determinista** (no como SLO de lags completos `<5 ms`). **Cumple delimitación** (`p95 1.875–1.943 ms`, `máx 2.547–3.877 ms`; rerun QA `p95 1.660–1.943`, `máx 3.103 ms`). **Lags completos no tienen margen garantizado**: `p95 4.640–5.213 ms`, `p99 5.004–7.962 ms`, `máx 5.938–15.869 ms` según corrida/carga; si se requiere `<5 ms` para lags completos hay que precomputar/cachear por estación o acotar el conjunto antes de Fase 2.
- **Evidencia adjunta / notas**:
  - **Resultados por localidad** (repetibilidad determinista por hash = `true` en las 4; distancia/lag aguas abajo con fracción `φ` interpolada):
    | Localidad | Tramo más cercano (`φ`) | Drenaje local | Confluencia objetivo | Aportes aguas arriba | Remanso aguas abajo | Distancia / lag hasta estación |
    | --- | --- | ---: | --- | ---: | --- | --- |
    | Resistencia | `R:61416454` (`0.5133`) | 591 | `R:61417206` (local–Paraná) | 7,021 (incluye `R:61414782` y `R:61416691`) | `S:PARANA-RESISTENCIA` + 6 nodos afectados | `27.97 km / 14.011 h` |
    | La Leonesa | `R:61410142` (`0.5236`) | 9 | `R:61411197` (local–Paraguay) | 6,080 (incluye `R:61407596` y `R:61407177`) | `S:PARANA-RESISTENCIA` + 19 nodos afectados | `93.85 km / 59.913 h` |
    | Las Palmas | `R:61410713` (`0.4057`) | 9 | `R:61411197` (local–Paraguay) | 6,080 (misma unidad que La Leonesa) | `S:PARANA-RESISTENCIA` + 18 nodos afectados | `79.35 km / 55.093 h` |
    | Depto. Bermejo | `R:61409798` (`0.7525`) | 9 | `R:61411197` (local–Paraguay) | 6,080 (misma unidad que La Leonesa) | `S:PARANA-RESISTENCIA` + 19 nodos afectados | `93.20 km / 59.763 h` |
  - **Lags de referencia verificados**: La Leonesa/Las Palmas/Depto. → `R:61407596` = `62.349 h`, `R:61407177` = `64.015 h`, `R:61407178` = `62.812 h`; Resistencia → `R:61414782` = `22.990 h`, `R:61416691` = `1.727 h`. Reproducibles entre corridas.
  - **Latencia Alternativa A** (4 localidades en rotación, sin caché de resultados, n=1000; se reporta corrida inicial, rerun QA y rerun post-corrección de fracción `φ`):
    | Operación | Corrida | p50 | p95 | p99 | Máx |
    | --- | --- | ---: | ---: | ---: | ---: |
    | Delimitación sin lags | inicial | `1.397 ms` | `1.943 ms` | `2.104 ms` | `2.547 ms` |
    | Delimitación sin lags | rerun QA | — | `1.660–1.943 ms` | — | `3.103 ms` |
    | Delimitación sin lags | post-fix `φ` | `1.355 ms` | `1.875 ms` | `2.986 ms` | `3.877 ms` |
    | Delimitación + lags completos | inicial | `3.624 ms` | `4.944 ms` | `5.778 ms` | `8.575 ms` |
    | Delimitación + lags completos | rerun QA | `3.646 ms` | `5.213 ms` | `7.962 ms` | `15.869 ms` |
    | Delimitación + lags completos | post-fix `φ` | `3.460 ms` | `4.640 ms` | `5.004 ms` | `5.938 ms` |
  - **Carga y huella A**: tablas `0.18–0.29 s`; grafo+índice `1.04–1.35 s`; RSS `193.1→244.4 MiB` (inicial) / `257.6→308.7 MiB` (rerun post-fix), delta `+51.1–51.3 MiB` sobre tablas cargadas (grafo, índices y `STRtree`); Capa Oro `3,447,770 B` = **`3.45 MB` (`3.29 MiB`)**: `edges.parquet` `292,694 B`, `nodes.parquet` `1,228,899 B`, `reaches.geoparquet` `1,926,177 B`; sin servidor en reposo.
  - **Comparativa homogénea de motor** (mismo trabajo: delimitación + lags completos; mismas 4 localidades; resultados de conteos/lags de aportes idénticos; A interpola `φ`, B/C usan tramo completo en distancia aguas abajo):
    | Alternativa | Inicial p50/p95 (n) | Rerun QA p50/p95 | Rerun propio p50/p95 (n) | RAM evidenciada | Carga | Persistencia |
    | --- | --- | --- | --- | --- | --- | --- |
    | A `rustworkx` | `3.624/4.944 ms` (1000) | `3.646/5.213 ms` | `3.460/4.640 ms` (1000) | `+51.1–51.3 MiB` RSS Δ (base `193–258 MiB`) | `1.22–1.64 s` | `3.45 MB` (`3.29 MiB`) |
    | B PostGIS CTE | `40.81/53.92 ms` (50) | `45.71/61.92 ms` | `42.90/57.63 ms` (50) | pico `56.9 MiB` (propio); `36.2` post-bench inicial; `83.6` QA | `2.67–3.26 s` | `26–27 MB` DB (`8.0 MB` tabla) |
    | C Neo4j | `43.79/59.78 ms` (20) | `51.72/73.22 ms` | `52.48/77.50 ms` (20) | pico `690.2 MiB` (propio, muestreo 0.2 s; `87–690` por GC); `589.1` inicial; `522` QA | `9.18–10.47 s` | servidor Neo4j |
  - **Ratios de velocidad (mismo trabajo)**: inicial B vs A `11.3×/10.9×` y C vs A `12.1×/12.1×`; rerun QA B `12.5×/11.9×`, C `14.2×/14.0×` vs rerun QA de A; primera consulta C `~316 ms` inicial vs `1437 ms` QA rerun. **Limitación de comparación**: arnés y `n` no son homogéneos (A función Python in-memory n=1000; B una consulta SQL n=50; C 4 roundtrips Cypher n=20); repetir con arnés único antes de Fase 2.
  - **Fichas de fuentes y plantilla de atribución** (integradas en [docs/FUENTES_DE_DATOS.md](../../docs/FUENTES_DE_DATOS.md)):
    | Fuente | Licencia / términos | Cita obligatoria | Estado / uso |
    | --- | --- | --- | --- |
    | `HydroSHEDS v1 / HydroRIVERS v10` (WWF/HydroSHEDS; https://www.hydrosheds.org/products/hydrorivers) | Licencia propia HydroSHEDS (Exhibit B): **no CC-BY-4.0**; uso científico/educativo/comercial permitido pero prohíbe distribuir "Licensed Materials" como producto *stand-alone*, exige EULA restrictivo a usuarios finales y reclama propiedad sobre mejoras | Lehner & Grill (2013), *Hydrol. Process.* 27:2171–2186, doi:10.1002/hyp.9740; Lehner, Verdin & Jarvis (2008), *Eos* 89(10):93–94, doi:10.1029/2008EO100001 | **Rechazado para Capa Oro/exportaciones**; solo validación técnica descartable de la PoC. No redistribuir. Registrar Exhibit B. |
    | `HydroSHEDS v2 Core (RIV 1s, Américas)` (https://www.hydrosheds.org/products/hydrosheds-v2) | **CC-BY-4.0** (indicar cambios; atribución y link a licencia) | Lehner et al. (2022), *Eos* 103, doi:10.1029/2022EO220167; cita de Terrain Tiles/otros según corresponda | **Candidato de reemplazo**; pendiente de descarga/procesamiento/umbral y re-benchmark PoC antes de Fase 2. |
    | `Mapzen Terrain Tiles / Terrarium z10` (AWS Open Data; https://registry.opendata.aws/terrain-tiles/) | Términos por fuente en tilezen/joerd `attribution.md`: atribución obligatoria; SRTM/GMTED2010 crédito USGS; ETOPO1 NOAA; sin licencia única | `Terrain Tiles accessed 2026-12-30 from https://registry.opendata.aws/terrain-tiles (Mapzen, Linux Foundation)` + créditos USGS/NOAA aplicables | Usado solo en PoC para pendiente proxy; preferir Copernicus DEM/IGN en `SPIKE-04`; verificar créditos aplicables por región. |
    - **Plantilla de atribución sugerida para PAMPI (cuando se use el reemplazo CC-BY 4.0)**:
      ```
      Datos hidrográficos: HydroSHEDS v2 © WWF/HydroSHEDS (Lehner et al., 2022; doi:10.1029/2022EO220167),
      licencia CC-BY-4.0 (https://creativecommons.org/licenses/by/4.0/); recortado, filtrado y reclasificado por PAMPI.
      Modelo de elevación: Mapzen Terrain Tiles (AWS Open Data, accedido 2026-12-30);
      SRTM/GMTED2010 cortesía de U.S. Geological Survey; términos: https://github.com/tilezen/joerd/blob/master/docs/attribution.md
      ```
      No incluir HydroRIVERS v10 en textos de exportación como fuente de datos PAMPI; si se cita internamente: "HydroRIVERS v10 (Lehner & Grill, 2013) — validación técnica descartable; no distribuible bajo CC-BY-4.0".
  - **Entorno**: Linux, 8 vCPU, 6.9 GiB RAM, Python 3.12.13, `rustworkx 0.18.1` (Apache-2.0), `geopandas 1.2.1`, `shapely 2.2.0`; `PostgreSQL 16.4 / PostGIS 3.4`; `Neo4j 5.26.35 Community` (heap 256 MB, pagecache 128 MB; configs y muestras de memoria persistidas en `evidence_b.json`/`evidence_c.json`). Evidencia temporal en `/tmp/opencode/spike-03/evidence_a.json`, `evidence_b.json`, `evidence_c.json`, `evidence_hs2.json`, `dem_meta.json`.
  - **Limitaciones honestas**: (1) licencia del insumo v1 incompatible: arquitectura validada solo con dataset descartable, reemplazo v2 no reejecutado; (2) bbox regional trunca `74` tramos de borde (`64` destinos distintos) y los conteos de aportes son del subgrafo regional; (3) DEM z10 (~150 m/px) ruidoso: `4,554/18,648` (`24.4%`) al mínimo `1e-5` y `780` (`4.2%`) al máximo `5e-3`, incluyendo confluencias clave `R:61407596` y `R:61411197` en el mínimo; (4) `369` teselas requeridas vs `384` en caché (`15` extra sin uso); (5) parámetros `n=0.035`, `R=3 m`, `LOCAL_JUMP_FACTOR=50`, umbrales de remanso sin calibrar; remanso solo estructural (distancia + pendiente media), sin nivel ni hidráulica; (6) lags completos sin margen `<5 ms` en p95/p99/máx; (7) benchmarks no homogéneos en `n`/arnés y sin prueba de concurrencia; (8) `pgRouting` no disponible en la imagen PostGIS; (9) PoC sin datos hidrométricos reales; (10) scratch nunca versionado.

## 7. Hallazgos y Recomendación

- **Alternativa recomendada (decisión de arquitectura)**: **Alternativa A — Grafo en memoria `rustworkx` + Capa Oro `Parquet/Zstd` + `GeoParquet` + índice espacial `STRtree`/DuckDB Spatial + motor mecánico determinista con nodos explícitos de confluencia/estación de remanso**. Esta recomendación evalúa el motor y el formato, es **independiente del dataset** y queda **condicionada** a que la red hidrográfica de entrada tenga licencia compatible con `DP-003`/`RNF-18`.
- **Condición bloqueante de datos (no de arquitectura)**: **HydroRIVERS v10/HydroSHEDS v1 no puede usarse en Capa Oro ni exportaciones** (licencia Exhibit B incompatible con CC-BY-4.0). La PoC con ese insumo es solo evidencia técnica descartable de rendimiento/determinismo. Antes de Fase 2/producción debe sustituirse por una fuente compatible (candidato: **HydroSHEDS v2 CC-BY-4.0**, pendiente de procesar con umbral/generalización y reejecutar la PoC; alternativa a evaluar si no es viable). Dejar registrada la atribución/citas de la sección 6.
- **Justificación de motor**: Delimitación sin lags cumple `p95 <5 ms` (`1.66–1.94 ms`; `máx 2.55–3.88 ms`). Lags completos son deterministas y rápidos en p50 (`3.46–3.65 ms`) pero **sin margen** en p95 (`4.64–5.21 ms`) y superan `5 ms` en p99/máx según carga; requieren precomputación/caché por estación o acotamiento previo, no afirmarse como `<5 ms` garantizado. Frente a PostGIS/Neo4j, mismo trabajo es ~`11–12×` más lento en A inicial (y `12–14×` en reruns), con mayor RAM/operación; `rustworkx` además usa `3.45 MB` (`3.29 MiB`) de Capa Oro y no requiere servidor.
- **Riesgos residuales y mitigación**:
  1. **Licencia/insumo**: reemplazar dataset por HydroSHEDS v2 CC-BY-4.0 u otro compatible, generar Capa Oro solo con fuente aprobada, registrar atribución y reejecutar PoC/benchmark con ese insumo antes de Fase 2; prohibido publicar derivados de HydroRIVERS v10.
  2. **Lags completos sin margen `<5 ms`**: precalcular lags solo para estaciones/objetivos requeridos o cachear por unidad (`DP-009`); medir con arnés homogéneo y bajo concurrencia antes de Fase 2.
  3. **Benchmark no homogéneo**: unificar `n`, método, percentiles y medición de picos de memoria; prueba de concurrencia multi-request pendiente.
  4. **Pendiente DEM y recortes**: `24.4%` al mínimo y `4.2%` al máximo; calibrar con DEM/HAND y datos hidrométricos en `SPIKE-04`/Fase 2; validar efecto en lags.
  5. **Truncamiento de bbox**: 74 tramos de borde; cargar cuenca completa o marcar particiones incompletas en metadatos.
  6. **Remanso estructural sin nivel**: la PoC guarda distancia y pendiente media; nivel y calibración hidráulica (`DP-011`) se incorporan al modelo 1D bajo demanda en Fase 4, sin simulación global (`RNF-03`).
  7. **Escala y versionado**: particionar por cuenca si crece la memoria; `graph_version` (topología+parámetros+DEM) en clave de caché; migrar a PostGIS+pgRouting detrás de repositorio si aparece concurrencia multi-escritor.
  8. **Atribución**: registrar `HydroSHEDS v2` (CC-BY-4.0, Lehner et al. 2022), `HydroRIVERS v10/HydroSHEDS v1` (Lehner & Grill 2013; Lehner et al. 2008; Exhibit B, no usar) y `Mapzen Terrain Tiles` (USGS/NOAA, attribution.md) en `FUENTES_DE_DATOS`.

## 8. Checklist de Cierre (DoD del Spike)

- [x] Al menos 3 alternativas evaluadas con evidencia o mediciones reales.
- [x] Tabla ponderada completada.
- [x] PoC mínima ejecutada y resultados registrados (con limitación de licencia del insumo y reemplazo pendiente).
- [x] Borrador de `ADR-003` redactado usando la [plantilla de ADR](../plantillas/plantilla-adr.md): [ADR-003](../adrs/ADR-003-grafo-hidrologico-en-memoria-motor-mecanico-y-remanso.md).
- [ ] Revisión y aprobación humana registrada antes de mover a `Hecho`. *(QA `APROBADO`; auditoría `NO BLOQUEA` con mejoras; pendiente HITL; ADR en `Borrador`; no mover la tarjeta a `Hecho`.)*

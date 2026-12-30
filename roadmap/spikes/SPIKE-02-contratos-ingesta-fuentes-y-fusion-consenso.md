# SPIKE-02: Contratos Declarativos, Fuentes Reales, Orquestación y Fusión

| Campo | Valor |
| --- | --- |
| **ID** | `SPIKE-02` |
| **Tarjeta Kanban** | `KB-002` |
| **Título** | Contratos declarativos de ingesta, validación de fuentes reales y fusión multi-fuente |
| **Time-box** | `2–3 días` |
| **Estado** | `En Revisión / QA` (QA aprobado; auditoría `NO BLOQUEA` con riesgos residuales; pendiente aprobación HITL) |
| **ADRs que desbloquea** | `ADR-002` |

---

## 1. Pregunta de Decisión

> ¿Qué mecanismo de contratos declarativos, orquestación por cadencia y algoritmo de fusión por consenso permite incorporar conectores *plug-and-play* con aislamiento de fallas, control de calidad físico y trazabilidad completa de licencias?

## 2. Requisitos Vinculados

- **Dominio (`RD`)**: `RD-02`, `RD-04`
- **Funcionales (`RF`)**: `RF-01` a `RF-09`
- **No Funcionales (`RNF`)**: `RNF-07`, `RNF-08`, `RNF-09`, `RNF-10`, `RNF-11`, `RNF-18`
- **Decisiones Pendientes (`DP`)**: `DP-002`, `DP-003`, `DP-008`, `DP-012`

## 3. Restricciones No Negociables

1. Ninguna fuente externa dicta el esquema interno; toda integración traduce a las 5 entidades canónicas (`RF-01`) cubriendo el set mínimo acordado en `DP-002` (`INA SIyAH`, `PNA`, `SMN`, `Open-Meteo Flood`, `NASA GPM/CHIRPS`, `Copernicus DEM/Sentinel-1`) sobre la cuenca piloto **Resistencia / La Leonesa / Las Palmas / Depto. Bermejo** (`DP-001`).
2. **Dagster desde el día 1** como orquestador de activos Medallón (linaje nativo y backfills), validando su perfil liviano en contenedores bajo principio **KEEP IT SIMPLE**. Evitar Apache Airflow.
3. La caída o cambio de formato de una fuente se aísla en su conector sin detener al resto (`RNF-07`), aplicando **media ponderada dinámica** e índice `Alta`/`Media`/`Baja` (`DP-008`).
4. Licencia **Apache-2.0** (código) + **CC-BY-4.0** (datos derivados), aislando fuentes no comerciales o sin licencia confirmada para reemplazo modular (`DP-003`, `RNF-18`).

## 4. Alternativas a Evaluar

> Evaluación con puntajes `1–10` (mayor = mejor) y ponderación indicada en la sección 5. Evidencia de PoC en la sección 6.

### Alternativa A: Python (`uv`) + Pydantic v2 + Pandera + `dlt` + Dagster
- **Descripción**: Candidato de referencia en [docs/STACK_EXPLORATORIO.md](../../docs/STACK_EXPLORATORIO.md). Contratos tipados en Pydantic v2, reglas físicas declarativas con Pandera, conectores incrementales con `dlt` (opcional donde aporte valor; conectores HTML/TXT pueden ser adaptadores Python explícitos) y linaje de activos Medallón con Dagster.
- **Ventajas**: Validación veloz en Rust (Pydantic v2: `7.34 µs/registro` medido), linaje nativo por activo, fácil reprocesamiento histórico y buena DX para colaboradores en Python. `dlt` simplifica REST incrementales, pero no es obligatorio para fuentes HTML/ancho fijo.
- **Desventajas / Riesgos**: Dagster agrega servicios daemon/webserver que hay que dimensionar dentro del presupuesto austero (`DP-004`). Medición local: `dagster-webserver` + `dagster-daemon` + code servers ≈ `531 MB` RSS sumados en reposo; un job CLI simple pico `111.5 MB` y `6.7 s` de arranque. Por eso se propone Dagster en modo **jobs efímeros** en público y servicios completos solo en local.

### Alternativa B: Python (`uv`) + Pydantic v2 + Pandera + Orquestador Ligero (Prefect o `systemd`/cron + manifiesto YAML)
- **Descripción**: Mismos contratos Pydantic/Pandera, pero reemplazando Dagster por flujos ligeros en Prefect o tareas programadas declarativas por cadencia con registro propio de estado.
- **Ventajas**: Menor huella de memoria en reposo y menor curva de despliegue en un único nodo. Runner Python + Pydantic medido en `30.4 MB` RSS y `0.21 s` de arranque.
- **Desventajas / Riesgos**: Pierde grafo nativo de activos y UI de backfill/linaje sin construir herramientas propias (estado de ejecuciones, reintentos, particiones, trazabilidad de reprocesos); además `DP-004`/`ADR-001` fijan Dagster desde el día 1.

### Alternativa C: Conectores en Lenguaje Compilado (Rust/Go) + Validación JSON Schema + Cola Ligera
- **Descripción**: Escribir los recolectores HTTP/GIS y validadores de contrato en binarios compilados desacoplados que escriben Bronce, dejando el procesamiento científico posterior en Python.
- **Ventajas**: Consumo mínimo de RAM y arranque instantáneo en recolección de alta cadencia.
- **Desventajas / Riesgos**: Fragmenta el stack entre dos lenguajes para colaboradores externos que quieran sumar una fuente regional (`RD-04`); obliga a mantener dos toolchains, pruebas de contrato y despliegues para un volumen de ingesta que no lo justifica.

## 5. Criterios Ponderados de Evaluación

| Criterio | Peso (%) | Cómo se mide | Alt. A | Alt. B | Alt. C |
| --- | ---: | --- | ---: | ---: | ---: |
| Calidad y Trazabilidad de Datos | 25% | Validación física, linaje, cuarentena e idempotencia | 9.5 | 8.0 | 7.5 |
| Austeridad Operativa y Velocidad | 25% | RAM base del orquestador, arranque por ejecución y latencia | 7.5 | 9.0 | 9.5 |
| Rigor Científico / Anti-Fuga | 20% | Separación ocurrencia/emisión/objetivo y consultas *as-of* | 9.0 | 8.5 | 7.5 |
| Extensibilidad y Portabilidad OSS | 15% | Esfuerzo para que un tercero sume un conector y licencias abiertas | 9.0 | 9.0 | 6.5 |
| Simplicidad (1 Dev + Agentes) | 15% | Facilidad de debugging, backfill y pruebas | 8.0 | 8.5 | 6.0 |
| **Total Ponderado** | **100%** | | **8.60** | **8.58** | **7.63** |

**Justificación de puntajes**:
- **Calidad/Trazabilidad**: A obtiene linaje nativo por activo Medallón, particiones y backfill de Dagster + contratos estrictos; B conserva contratos pero debe construir su propio registro de linaje/estado; C depende de esquemas JSON y herramientas propias.
- **Austeridad/Velocidad**: C y B arrancan en decenas de MB; A paga `~531 MB` si se dejan webserver+daemon+code servers siempre activos (por eso no debe usarse así en público). Un job efímero de Dagster tiene pico `111.5 MB`, aceptable dentro de jobs de contenedor.
- **Rigor/Anti-Fuga**: A y B permiten el mismo contrato temporal y validadores; A suma particiones por fecha y linaje que facilitan reprocesos *point-in-time*; C requiere replicar validaciones en dos lenguajes.
- **Extensibilidad**: A/B son Python + manifiesto declarativo; un colaborador regional agrega conector sin tocar el núcleo (`RD-04`). C duplica esfuerzo de contribución.
- **Simplicidad**: B es más simple de operar, pero pierde backfill/linaje listos para usar; A tiene más conceptos (assets/partitions) pero reduce código propio y es amigable para agentes.

## 6. Prueba de Concepto (PoC) Mínima Verificable

- **Alcance de la PoC**:
  1. Inspeccionar acceso, formato, frecuencia, licencia y latencia reales de las fuentes activas del set mínimo (`INA SIyAH`, `Open-Meteo Flood API`, `SMN`) y validar PNA sobre snapshot cacheado de inspección previa opt-in, con collector que omite `enabled=false`.
  2. Prototipar en scratch (`/tmp/opencode/spike-02`, descartable): 5 entidades con Pydantic v2, licencia estructurada y propagación, gate de licencias, `issue_time_source` en `BaseRecord`, QC físico, idempotencia/historial append-only, vista canónica *as-of*, fusión sin fuentes no verificadas, `sin_consenso` sin valor, aislamiento/hardening y parser SMN con header estricto.
  3. Medir huella de Dagster 1.13.35 en local y línea base de runner Python+Pydantic.
- **Criterio de éxito de la PoC**: Ficha de licencia/latencia documentada en [docs/FUENTES_DE_DATOS.md](../../docs/FUENTES_DE_DATOS.md), aislamiento ante timeout/dato corrupto, gate de licencias consistente, anti-fuga *as-of* en consulta y fusión, y evidencia reproducible registrada.
- **Evidencia adjunta / notas** (corrida final `2026-12-30T22:22:38Z`, hora Argentina `UTC-3`; salidas crudas solo en `/tmp/opencode/spike-02/evidence.json`, no versionadas):

### 6.1 Acceso real a fuentes

| Fuente | Endpoint / acceso verificado | Formato | Cadencia | Licencia verificada | Latencia / tamaño observados (2 corridas) | Muestra real |
| --- | --- | --- | --- | --- | --- | --- |
| **INA SIyAH** | REST JSON sin auth `https://alerta.ina.gob.ar/pub/datos/...` (`capabilities`, `estaciones`, `series`, `datos`, `seriesProno`) | JSON REST; GeoServer WMS/WFS disponible | Diaria/horaria según estación; pronóstico actualizado cada 3–6 h | `CC-BY-4.0` visible en sitio Argentina.gob.ar/INA; `license_verified=false`, `license_status=pending_legal_review`, `include_in_fusion=false`, `include_in_exports=false` (términos específicos del portal sin confirmar) | Serie Corrientes `1.37–1.39 s` (mediana `1.38 s`) / `1,913 B`; `application/json` | Corrientes `altura`: `8.36 m` (ocurrencia `2026-12-30 00:00 ART`, `timeupdate` `11:47 ART`); 8 días consultados |
| **Open-Meteo Flood API** | `GET https://flood-api.open-meteo.com/v1/flood?latitude=-27.45&longitude=-58.98&daily=river_discharge&past_days=3&forecast_days=3` sin API key | JSON REST | Diaria (GloFAS) | `CC-BY-4.0`; `license_verified=true`, `verified_with_restrictions`; `use_restrictions=["uso_no_comercial","limites_10k_dia_5k_h_600_min","atribucion_obligatoria"]` | `1.13–1.14 s` (mediana `1.14 s`) / `391 B`; `application/json` | Resistencia: caudal `848.18` (30/12), `858.01` (31/12), `876.0 m³/s` (01/01) |
| **PNA** | `https://contenidosweb.prefecturanaval.gob.ar/alturas/` y `?page=historico&tiempo=7&id=130` (Web HTML) | HTML parseado con `html.parser`; **sin API JSON documentada** | Registros cada 2–6 h; actualización web diaria/varias veces al día | **Sin licencia explícita en el portal** → `license_status=pending`, `license_verified=false`, conector **desactivado por defecto**, excluido de fusión/exportaciones | No medida en corrida final: collector omite PNA por `enabled=false`; snapshot cacheado de inspección previa opt-in (`113,812 B` actual / `477,551 B` histórico, `1,207` filas) | Corrientes `8.37 m` (`30/DEC/26 - 1400`), estado `EVACUACION CRECE`, umbrales `alerta=6.50 m`, `evacuación=7.00 m` |
| **SMN** | `https://ssl.smn.gob.ar/dpd/descarga_opendata.php?file=observaciones/datohorario20261229.txt` y `...pron5d/pron20261230.txt` (User-Agent identificable) | TXT ancho fijo `latin-1`; parser con header estricto y cuarentena; ZIP disponible | Observación horaria; pronóstico 5 días en pasos de 3 h (archivo diario) | `ODbL v1.0` según catálogo `monitoreo.datos.gob.ar/catalog/smn/data.json`; `license_verified=false`, `pending_legal_review`; sin exportación/fusión hasta confirmar `PAD_legales.pdf` | Horario `0.23–0.24 s` (mediana `0.23 s`) / `190,128 B`; pronóstico `0.21–0.27 s` (mediana `0.24 s`) / `341,866 B`; `text/plain` | Corrientes Aero `29/12 23h ART` (`30/12 02:00Z`): `24.6 °C`, `98 % HR`; pronóstico `30/DIC 18:00 ART` (`21:00Z`): `22.4 mm` |

- **Notas de acceso**: SMN funciona con User-Agent identificable sin credenciales; el conector SAT no se incluye porque `ws1` exige JWT de web y se prohíbe automatizarlo/almacenarlo. PNA histórico devolvió `~1 año` de filas (`1207`) pese a `tiempo=7`; no expone emisión (`issue_time=None`, `issue_time_source=unknown`). INA `seriesProno` para Corrientes devolvió vacío en la ventana probada. Solo se citan métricas presentes en `evidence.json`.

### 6.2 Contratos, licencias, QC, fusión y anti-fuga

- **Contratos canónicos (`v1`)**: Pydantic v2 (`extra="forbid"`, `frozen=True`) validó las **5 entidades** (`7` registros de ejemplo): `medicion_puntual`, `campo_espacial_precipitacion`, `pronostico_externo`, `alerta_institucional`, `evidencia_espacial_inundacion`. `campo_espacial_precipitacion` y `evidencia_espacial_inundacion` son *fixtures* `CONTRACT_FIXTURE` (no observaciones reales).
  - **Licencia estructurada** en `SourceMeta`/manifiesto: `source_id`, `license_id`, `license_url`, `attribution_text`, `license_verified`, `license_status`, `use_restrictions`, `contract_version`, `raw_ref`; validador rechaza `verified` sin `license_verified=true` y `license_verified=true` con estado no verificado. `validate_manifest_consistency` pasó sin errores y detectó un manifiesto inválido de prueba.
  - **Gate de licencias**: `source_allowed_for_fusion/export` exige `license_verified is True` para estados `verified`/`verified_with_restrictions`. Resultado: fusión/exportación permitidas solo para `OPEN_METEO` (fuente de pronóstico); `INA`, `PNA` y `SMN` quedan pendientes y excluidas; `TEST_SOURCE_*` solo aplica a pruebas sintéticas de fusión, nunca exportación.
  - **INA sin contradicción**: `license_verified=false` con `license_status=pending_legal_review` y `use_restrictions` que incluye `confirmar_terminos_portal_datos` y `no_redistribuir_hasta_confirmar`; no se confirma compatibilidad ni se usa en derivados/fusión todavía.
  - **Tiempo (`BaseRecord`)**: `issue_time` nullable + `issue_time_source` validado para las 5 entidades (`exact`/`estimated_ingest` ⇒ no nulo; `unknown` ⇒ nulo). Pruebas en `campo_espacial_precipitacion`, `alerta_institucional` y `evidencia_espacial_inundacion`: los 3 casos inválidos (exact sin issue, estimated sin issue, unknown con issue) rechazados; originales válidos. Pronóstico con `issue_time_source=unknown` rechazado. Conteo de fuentes: `exact=8`, `unknown=1209`, `estimated_ingest=6`. `ingested_at` separado.
  - **PNA alerta**: `level=EVACUACION` derivado de `"EVACUACION" in estado`; `valid_from` desde fila PNA (`30/DEC/26 - 1400 ART` → `17:00Z`); `valid_to=null`, `validity_source=unknown` (PNA no expone vigencia); `threshold_alert_m=6.5` y `threshold_evacuation_m=7.0` tomados directamente de columnas `Alerta` y `Evacuación`; `valid_to < valid_from` rechazado.
  - **Collector y probe**: `collect_sources` omite `enabled=false`: en la corrida final `PNA_HIST`/`PNA_NOW` quedaron `skipped_disabled` sin descarga (`pna_downloaded_this_run=false`), y el test con fetcher instrumentado registró `0` llamadas a PNA; el probe aislado también marcó PNA `skipped_disabled` (`pna_never_invoked_in_probe=true`). El parseo técnico/alerta PNA usa snapshot cacheado de inspección previa opt-in (`network_fetched_this_run=false`).
  - Rendimiento: `10,000` validaciones Pydantic v2 en `73.4 ms` (`7.34 µs/registro`).
- **Vista canónica *as-of* e historial append-only**:
  - `consulta_as_of` filtra `issue_time is not None and issue_time <= as_of` (y `event_time <= as_of` cuando existe) y devuelve **una versión canónica por clave** (orden determinístico `(issue_time, ingested_at)`), integrando la selección de `materialize_versions`; el historial append-only se devuelve separado.
  - Revisión tardía sobre evento `2026-12-29T03:00Z`: original `8.31 m`, revisión `8.99 m` emitida `2026-12-30T18:00Z`. A `as_of=15:00Z`: canónica `[8.31]`, historial `[8.31]`; a `as_of=19:00Z`: canónica `[8.99]` (1 versión), historial `[8.31, 8.99]` (2 versiones). Se conservan 2 versiones y el original en el historial.
  - Pronósticos Open-Meteo (`estimated_ingest`): `0/3` visibles antes de emisión y `3/3` después (canónica e historial). INA exacto: `7` visibles a `2026-12-30T12:00Z` vs `8` a `15:00Z`.
  - **Fusión anti-fuga** (con fuente sintética `TEST_SOURCE_A` porque INA está pendiente de licencia): a `as_of=15:00Z` la revisión `8.99` se excluye con motivo `issue_time>as_of` y la fusión devuelve `8.31`; a `as_of=19:00Z` incluye la revisión y devuelve `8.99`.
- **QC físico e idempotencia**:
  - Entrada `1,217` registros (`8` INA + `1,207` PNA + `1` corrupción inyectada `+6.64 m/h` → `15.0 m` + `1` duplicado exacto con distinto `ingested_at`): `1,215` válidos, `1` en cuarentena con `SALTO_FISICO_IMPOSIBLE`, `1` duplicado exacto colapsado en ambas pasadas.
  - Hash canónico excluye `ingested_at` y `quality_flags`; dos pasadas con `ingested_at` distinto y orden invertido produjeron hash igual (`idempotente=true`).
  - Actualizaciones tardías: append-only; duplicados de contenido idéntico se colapsan, contenido revisado se conserva como nueva versión y la vista canónica elige la más reciente `(issue_time, ingested_at)`.
- **Fusión consenso `DP-008` bajo gate de licencias**:
  - **Fusión real**: `valid_1` solo contiene INA/PNA para altura y ambos están bloqueados por licencia (`INA pending_legal_review`, `PNA pending/disabled`): `status=sin_consenso`, `fused_value=null`, `n_sources=0`, confianza `0.0`, aviso de sin fuentes elegibles. No hay evidencia real de fusión multi-fuente ni `Alta` validada.
  - **Prueba sintética de fuente única** (`TEST_SOURCE_A`, `test_only`, no exportable): `8.36 m`, `status=consolidado_degradado`, confianza **`52.5` → `Media`**, `calibration_status=preliminary_no_backtest`, aviso de fuente única. Parámetros preliminares (`single_source_agreement=0.85`, penalización `0.65`, tolerancia `0.30 m`, umbrales `Alta≥75/Media≥45/Baja<45`) no validados hasta `KB-015`.
  - **Divergencia sintética** (`TEST_SOURCE_A`/`B`, `8.36` vs `9.83`, `spread=1.47 m`): `agreement=0`, confianza `0.0`, `status=sin_consenso`, **`fused_value=null`**; solo contribuyentes, dispersión y aviso.
  - **Contribuyentes**: los 3 contribuyentes sintéticos/inspeccionados propagan `license_id`, `license_url`, `attribution_text`, `license_verified`, `license_status`, `use_restrictions` (test `true`).
- **Exportaciones**: solo `OPEN_METEO` resultó exportable (`1` registro); todos los registros exportados incluyen bloque `attribution` completo con los 7 campos requeridos (`all_export_records_have_full_license_fields=true`). Muestra Open-Meteo conserva `uso_no_comercial`, límites y atribución; `INA`, `PNA`, `SMN` y fixtures quedaron excluidos.
- **Aislamiento y hardening (`RNF-07`)**:
  - Timeout local (`801.7 ms`, `TimeoutError`), JSON truncado (`3.1 ms`, `JSONDecodeError`), `Content-Type` inválido (`1.7 ms`, `ContentTypeError`) y payload sobredimensionado (`1.6 ms`, `PayloadTooLargeError`) aislados; INA (`1467.9 ms`) y Open-Meteo (`1155.7 ms`) completaron `ok`.
  - `fetch` con límite `1,000,000 B`, validación de `Content-Type`, codificación explícita y User-Agent identificable `PAMPI-SPIKE-02-PoC/0.1 (research; non-commercial)`; sin credenciales ni JWT.
  - Parseo HTML con `html.parser`: fila malformada → `1,207` filas válidas y `1` error en cuarentena. SMN pronóstico con **header estricto validado** (`FECHA`+`TEMPERATURA`+`VIENTO`+`PRECIPITACION` + `DIR`/`KM/H`): header válido aceptado (`40` filas); header alterado rechazado (`header_valid=false`, `0` filas, `1` error en cuarentena). SMN horario ancho fijo con **header estricto validado**: header válido aceptado (`24` filas); header alterado rechazado (`header_valid=false`, `0` filas, `1` error en cuarentena).

### 6.3 Huella de Dagster y runner ligero

| Medición (local Linux, scratch `/tmp/opencode/spike-02`) | Resultado observado |
| --- | --- |
| `dagster` / Python | `1.13.35` / `3.12.13`; venv con Dagster `185 MB` en disco |
| Import `dagster` | `782 ms`; RSS pico `63.7 MB` |
| `dagster asset materialize` (2 activos simples, CLI efímero) | `6.69 s` reloj; RSS pico `111.5 MB` |
| `dagster-webserver` + `dagster-daemon` + code servers (local) | `153.3 MB` + `128.3 MB` + `~249.4 MB` (2 hijos) ≈ **`531 MB` RSS sumados**; `/server_info` listo en `~5.8 s` |
| Runner Python 3.12 + Pydantic v2 (import + validación) | `0.21 s`; RSS pico `30.4 MB` |
| Pydantic v2 validación de contratos | `7.34 µs/registro` (`10k` en `73.4 ms`) |

- **No medido / limitaciones**: no se probó Dagster dentro de contenedor con límite de memoria (`Azure Container Apps`), ni crecimiento de SQLite/almacén de runs; `Pandera` y `dlt` no se instalaron ni benchmarkearon (solo Pydantic v2 y Dagster). Latencias de red variables; solo se citan las registradas en `evidence.json` de la corrida final. La PoC es descartable, sin credenciales, JWT ni PII, y no crea código de producción.

## 7. Hallazgos y Recomendación

- **Alternativa recomendada**: **Alternativa A — Python (`uv`) + Pydantic v2 + Pandera + `dlt` (opcional para REST incrementales) + Dagster**, con **Dagster en modo jobs efímeros** en despliegue público (`DP-004`) y servicios completos solo en local. Mantener el interruptor de reversión hacia la Alternativa B (`systemd`/cron + manifiesto YAML) sin tocar contratos ni conectores.
- **Justificación**: A obtiene el mayor puntaje (`8.60` vs `8.58` B y `7.63` C) porque el linaje por activo, las particiones y el backfill de Dagster cubren `RF-01..04`, `RNF-10` y `DP-012` con menos código propio, respetando `DP-004`/`ADR-001`; su costo medido (`~531 MB` en servicios locales) es evitable en público usando jobs efímeros (`111.5 MB`, `6.7 s`). La brecha con B es estrecha y la arquitectura de contratos/conectores manifiesto permite migrar de orquestador si el presupuesto operativo se vuelve restrictivo. La PoC ajustada demostró contratos con licencias estructuradas y gate, `issue_time_source` centralizado, vista canónica *as-of* con historial append-only, anti-fuga en consulta y fusión, `sin_consenso` sin valor, hardening y skip de conectores deshabilitados; con las licencias actuales no hay fuentes reales verificadas para fusión de altura.
- **Riesgos residuales y mitigación**:
  1. **Licencias bloqueantes**: `PNA` (`pending`, desactivado), `SMN` (`pending_legal_review`, sin exportación/fusión) e `INA` (`pending_legal_review`, términos del portal sin confirmar, sin exportación/fusión). Solo `Open-Meteo` queda verificado con restricciones no comerciales y reemplazo GloFAS. Requiere auditoría legal y confirmación de términos antes de derivados `CC-BY-4.0`.
  2. **Fusión real no disponible**: sin fuentes verificadas de altura, la fusión real es `sin_consenso` (`fused_value=null`); la mecánica de fuente única/divergencia se probó solo con fuentes sintéticas `test_only`. Parámetros preliminares sin backtesting (`KB-015`); no presentar `Alta` como validada.
  3. **Huella Dagster local/observabilidad**: no dejar webserver/daemon permanentes en público; usar jobs efímeros; monitorear RSS/pico; si supera presupuesto, activar runner de manifiesto (Alt. B).
  4. **Formatos y red variables**: PNA HTML y SMN ancho fijo requieren snapshots, validación estricta y cuarentena por registro; SMN pronóstico ya valida header estricto. Timeouts por conector y ejecución programada fuera del ciclo de usuario.
  5. **Cobertura pendiente**: `NASA GPM/CHIRPS` y `Copernicus DEM/Sentinel-1` no se validaron (fuera del mínimo); `campo_espacial_precipitacion` y `evidencia_espacial_inundacion` solo tienen fixture; alertas SAT SMN no integradas (política sin JWT).

## 8. Checklist de Cierre (DoD del Spike)

- [x] Al menos 3 alternativas evaluadas con evidencia o mediciones reales.
- [x] Tabla ponderada completada.
- [x] PoC mínima ejecutada y resultados registrados (ajustes finales de riesgos; evidencia en `/tmp/opencode/spike-02/evidence.json`).
- [x] Borrador de `ADR-002` redactado usando la [plantilla de ADR](../plantillas/plantilla-adr.md): [ADR-002](../adrs/ADR-002-contratos-ingesta-orquestacion-y-fusion.md).
- [ ] Revisión de `security-governance-auditor` y aprobación humana registrada. **(Auditoría completada: `NO BLOQUEA` con riesgos residuales; QA `APROBADO`; pendiente aprobación HITL del `ADR-002`. No mover a `Hecho`.)**

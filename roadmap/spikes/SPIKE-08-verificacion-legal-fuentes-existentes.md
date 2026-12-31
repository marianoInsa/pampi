# SPIKE-08: Verificación Legal y Lista Blanca de Fuentes Existentes

| Campo | Valor |
| --- | --- |
| **ID** | `SPIKE-08` |
| **Tarjeta Kanban** | `KB-043` |
| **Título** | Verificación legal, acceso público y clasificación de fuentes existentes |
| **Time-box** | `2 días` |
| **Estado** | `En Revisión / QA` (QA aprobado; auditoría `NO BLOQUEA`; pendiente aprobación HITL) |
| **ADRs / salidas** | No genera ADR; entrega listas blanca/negra, evidencia y actualiza `KB-009`/`DP-002` para HITL |

---

## 1. Pregunta de Decisión

> ¿Qué fuentes ya consideradas por PAMPI son de acceso público, bajo qué licencia, términos y condiciones pueden usarse y redistribuirse, qué medio público existe para solicitar acceso cuando corresponda, y cuáles deben integrar la lista blanca, quedar pendientes de solicitud o pasar a la lista negra?

## 2. Requisitos Vinculados

- **Dominio (`RD`)**: `RD-02`, `RD-04`
- **Funcionales (`RF`)**: `RF-01`, `RF-02`, `RF-03`, `RF-04`, `RF-09`
- **No Funcionales (`RNF`)**: `RNF-07`, `RNF-10`, `RNF-16`, `RNF-18`
- **Decisiones Pendientes (`DP`)**: `DP-001`, `DP-002`, `DP-003`, `DP-015`

## 3. Restricciones No Negociables

1. Solo cuentan acceso público anónimo o registro/solicitud mediante canal público documentado. Sin acceso público ni canal público de solicitud: **lista negra**.
2. Prohibido usar credenciales, tokens, JWT, crear cuentas o enviar solicitudes de acceso sin autorización del propietario; prohibido evadir CAPTCHA, Cloudflare, rate limits o términos de uso.
3. Toda clasificación exige evidencia verificable: URL oficial, fecha/hora UTC, HTTP, extracto breve y hash si aplica. No inventar licencias, URLs ni respuestas institucionales.
4. Clasificación documental de licencias y términos; no constituye dictamen legal externo. Dudas ambiguas quedan condicionales/pendientes y escalan a HITL.
5. Sin código de producción ni dependencias en el repo; evidencia cruda y scripts temporales solo bajo `/tmp/opencode/spike-08`.
6. No guardar copias completas de documentos de terceros ni PII en el repo; solo resúmenes, citas breves, URL, fecha y hash.

## 4. Fuentes a Verificar

- INA SIyAH y GeoServer.
- Prefectura Naval Argentina (alturas).
- SMN Datos Abiertos, SAT y SINARAME.
- Open-Meteo Flood API.
- GloFAS / Copernicus EMS (acceso directo).
- NASA GPM/IMERG y CHIRPS.
- Copernicus DEM, Sentinel-1 y Sentinel-2.
- DFO (Dartmouth Flood Observatory).
- HydroSHEDS v2, HydroRIVERS v10/HydroSHEDS v1 y Mapzen Terrain Tiles/Terrarium.
- SNIH, CONAE/SAOCOM, Google Flood Hub, OSM/defensas y visores provinciales/AIC si figuran en `docs/FUENTES_DE_DATOS.md`.
- Google Earth Engine como plataforma, no como fuente de datos.

## 5. Metodología

1. Inventariar todas las fuentes existentes sin duplicados.
2. Leer sitio oficial, términos/licencia, catálogo de datos, documentación de API y avisos legales.
3. Probar acceso público (anónimo o registro gratuito) y registrar HTTP, content-type, formato y muestra mínima.
4. Buscar medio público de solicitud: API key, alta en portal, formulario, email institucional, portal de transparencia/acceso a la información pública.
5. Evaluar compatibilidad con `Apache-2.0` + `CC-BY-4.0` y documentar restricciones (no comercial, share-alike, atribución, redistribución).
6. Clasificar y volcar a `docs/FUENTES_LISTA_BLANCA.md` / `docs/FUENTES_LISTA_NEGRA.md`; actualizar `docs/FUENTES_DE_DATOS.md`.
7. Registrar evidencia cruda en `/tmp/opencode/spike-08` y resumen verificable en los documentos.

## 6. Criterios de Clasificación

| Estado | Criterio |
| --- | --- |
| **Lista blanca activa** | Acceso público real y licencia/términos compatibles con PAMPI. |
| **Lista blanca condicional** | Acceso público con restricciones o dudas que requieren control técnico/legal. |
| **Pendiente de solicitud** | Sin acceso directo, pero con canal público de solicitud/registro documentado. |
| **Lista negra** | Sin acceso público, sin canal público de solicitud, acceso pago cerrado o licencia explícitamente incompatible. |

## 7. Entregables y Evidencia

- `docs/FUENTES_LISTA_BLANCA.md` y `docs/FUENTES_LISTA_NEGRA.md` completos para fuentes existentes.
- `docs/FUENTES_DE_DATOS.md` actualizado con estado legal, evidencia y medio de solicitud.
- Resumen ejecutivo con bloqueantes y próximos pasos para HITL.
- Evidencia cruda en `/tmp/opencode/spike-08` (no versionada).
- Auditoría obligatoria de `security-governance-auditor` y aprobación HITL antes de cerrar.

## 8. Hallazgos y Clasificación

Inventario consolidado sin duplicados (25 fuentes + 1 plataforma): `INA SIyAH/GeoServer`, `PNA Alturas`, `SMN Datos Abiertos`, `SMN SAT/CAP`, `SMN/SINARAME`, `SNIH`, `CONAE/SAOCOM`, `AIC`, `APA Chaco`, `IGN`, `Open-Meteo Flood API`, `GloFAS/CEMS-Flood`, `Copernicus EMS`, `Copernicus DEM GLO-30`, `Sentinel-1`, `Sentinel-2`, `NASA GPM/IMERG`, `CHIRPS`, `DFO Global Flood Records`, `DFO Flood Event Maps`, `HydroSHEDS v2`, `HydroRIVERS v10/HydroSHEDS v1`, `Mapzen Terrain Tiles`, `OpenStreetMap/Overpass`, `Google Flood Forecasting API`; y `Google Earth Engine` como plataforma separada (no fuente).

| Clasificación | Cantidad | Fuentes |
| --- | ---: | --- |
| **Lista blanca activa** | 5 | `SNIH`, `Copernicus DEM GLO-30`, `CHIRPS`, `DFO Global Flood Records`, `HydroSHEDS v2` |
| **Lista blanca condicional** | 12 | `INA SIyAH`, `PNA`, `SMN Datos Abiertos`, `SMN/SINARAME`, `AIC`, `APA Chaco`, `IGN`, `Open-Meteo Flood` (habilitada con restricciones `SPIKE-02`), `GloFAS`, `Copernicus EMS`, `Mapzen Terrain Tiles`, `OpenStreetMap` (`include_in_exports=false`) |
| **Pendiente de solicitud** | 6 | `SMN SAT/CAP`, `CONAE/SAOCOM`, `Sentinel-1`, `Sentinel-2`, `NASA GPM/IMERG`, `Google Flood Forecasting API` |
| **Lista negra** | 2 | `HydroRIVERS v10/HydroSHEDS v1`, `DFO Flood Event Maps` |
| **Plataforma (no fuente)** | 1 | `Google Earth Engine` — pendiente de registro si se evalúa |

### 8.1 Hallazgos clave

- **Bloqueantes de licencia vigentes**: `INA` (CC-BY-4.0 visible en Argentina.gob.ar/INA, pero `alerta.ina.gob.ar` no declara licencia propia), `PNA` (sin licencia explícita), `SMN Datos Abiertos` (contradicción CC-BY-2.5-AR de la Disposición 25/2022 vs `ODbL v1.0` del catálogo DCAT vs CC-BY-4.0 del RSS CAP), `CONAE/SAOCOM` (licencia específica no pública en la URL probada), `AIC` y `APA Chaco` (sin autorización de derivados). Ninguna de estas fuentes debe habilitarse para fusión/exportación sin aclaración y aprobación HITL.
- **Acceso real verificado**: `INA` API JSON y GeoServer WMS 200; `PNA` HTML actual e histórico 200; `SMN` descargas TXT 200; `SNIH` web 200; `APA Chaco` visor 200; `AIC` web 200; `IGN` WMS/WFS 200; `Open-Meteo` API 200; `GloFAS` WMS público 200; `Copernicus EMS` portal/portal de datos 200 y API pública 200 (sin producto descargado → condicional); `Copernicus DEM` bucket AWS 200 y tesela 206; `CHIRPS` directorio 200 y archivo parcial 206; `DFO FloodRecords` wiki/Zenodo 200; `HydroSHEDS v2` índice JSON 200; `Mapzen` tesela PNG 200; `OSM` Overpass 200.
- **Bloqueos de acceso**: `www.smn.gob.ar` y `www.smn.gob.ar/radar` devuelven 403 a cliente automatizado (Cloudflare); `www3.smn.gob.ar/dpd/PAD_legales.pdf` 403; `SMN` RSS CAP 200 pero con `lastBuildDate 2026-09-29` y vínculos CAP 404 (SAT quedó pendiente); `SMN` API JSON usa JWT de web (no se automatiza); `CONAE` catálogo permite búsqueda anónima pero descarga requiere registro y licencia online; `Sentinel-1/2` metadatos anónimos pero descarga exige cuenta CDSE; `NASA` metadatos CMR anónimos pero datos exigen Earthdata Login; `Google Flood` API requiere lista de espera/aprobación, solo Flood Hub web es público.
- **Hallazgo decisivo en `DFO`**: en la wiki revisada (`Main_Page`, `FloodRecords`, `DischargeFromSpace`) no se localizó página pública de mapas de eventos (AllPages lista 332 páginas, mayormente países; no se crawleó exhaustivamente); las rutas `/Events/`, `/Archives/`, `/Archives/index.html`, `/Events/4964/2020USA4964.html` y `/Events/2017Vietnam4518/2017Vietnam4518.html` devolvieron 404 (`2026-12-31 UTC`, sondas individuales en `evidence_qa.json`/`evidence_probes*.json`). Existe contacto público (`Kettner@Colorado.edu`), pero no otorga licencia compatible ni acceso actual; los mapas históricos (CC-BY-NC-SA-4.0, no verificable en vivo) quedan en lista negra (`BL-DFO-FLOODMAPS`). `DP-015` debe apoyarse en Sentinel-1/SAOCOM (pendientes de registro) y no asumir disponibilidad de manchas DFO.
- **Hallazgo decisivo en hidrografía**: `HydroSHEDS v2` confirma CC-BY-4.0 y ofrece índice de descarga anónimo; `HydroRIVERS v10/HydroSHEDS v1` mantiene License Agreement v1 incompatible con CC-BY-4.0 (prohibición *stand-alone* y EULA) → lista negra. El reemplazo v2 queda habilitado legalmente, pendiente de procesamiento/benchmark.
- **Otras fuentes verificadas**: `Copernicus DEM` (AWS Open Data + licencia Free & Open con avisos DLR/Airbus), `CHIRPS` (dominio público/CC0; v3 CC-BY-4.0, v2 cesa dic-2026), `DFO Global Flood Records` (CC0), `HydroSHEDS v2` (CC-BY-4.0) y `SNIH` (términos permisivos con atribución) resultan activas; `GloFAS` tiene WMS público y descarga EWDS con registro gratuito; `CEMS On-Demand Mapping` es libre/pleno/abierto pero queda condicional al no verificarse descarga de un producto público; `IGN` y `Open-Meteo` tienen términos compatibles con condiciones (Open-Meteo habilitada no comercial `SPIKE-02`); `Mapzen` exige atribución por fuente; `OSM` es ODbL con share-alike y queda `include_in_exports=false`; `Google Earth Engine` es plataforma con términos no comerciales/gobierno y no se incorpora como fuente.

## 9. Evidencia, Metodología y Limitaciones

- **Método:** inventario de fuentes existentes; lectura de sitios/términos/licencias; sondas HTTP anónimas con `User-Agent: PAMPI-SPIKE-08-research/0.1`, `--max-time 25–30 s` y límite de tamaño; búsqueda de medio público de solicitud; evaluación de compatibilidad `Apache-2.0` + `CC-BY-4.0`.
- **Evidencia:** JSON crudo y archivos de respuesta en `/tmp/opencode/spike-08/` (`evidence_probes.json` a `evidence_probes7.json` + `evidence_qa.json`, no versionados). Cada ficha en lista blanca/negra incluye URL oficial, fecha/hora UTC, HTTP, SHA-256 de la evidencia principal y cita breve. Sondas registradas en JSON entre `2026-12-31T00:40:31Z` y `00:58:10Z`; respuestas crudas hasta `00:58:11Z` (hora Argentina `2026-12-30 21:40:31–21:58:11 ART`). `evidence_qa.json` agrega las re-sondas de CEMS API (`00:57:45Z`), DFO `/Events/`, `/Archives/`, evento 4964 (`00:57:46–47Z`) y HydroSHEDS TechDoc v1.4 (`00:58:10Z`).
- **Límites:** verificación documental, no dictamen legal externo; no se usaron credenciales/tokens/JWT, no se crearon cuentas, no se enviaron formularios ni se evadió CAPTCHA/Cloudflare/rate limits; bloqueos 403/404 se registraron como restricción. No se descargaron datasets completos (p. ej. HydroSHEDS v2) ni productos individuales CEMS/Sentinel; se verificó disponibilidad de endpoints/índices y metadatos. El texto de licencia SAOCOM no se obtuvo (404 en PDF enlazado fechado `00:43:31Z`). Las páginas históricas de DFO no están disponibles en vivo (404); la referencia a CC-BY-NC-SA-4.0 proviene de páginas indexadas y se marca como no verificada en vivo. La cadencia de telemetría AIC y el mecanismo de JWT de radar SMN no se declararon como hechos verificados: se atenuaron a lo efectivamente observado.
- **No se guardó PII ni copias completas de documentos de terceros en el repo**; solo resúmenes, citas breves, URL, fechas y hashes.

## 10. Recomendación para Auditoría y HITL

1. Aprobar la clasificación propuesta (5 activas, 12 condicionales, 6 pendientes, 2 negras) y publicar lista blanca/negra tras revisión de `security-governance-auditor`.
2. Priorizar solicitudes/aclaraciones: **SMN** (`smn@smn.gob.ar`: licencia única + feed CAP vigente/API sin JWT), **INA** (`alerta@ina.gob.ar`: CC-BY-4.0 sobre `alerta.ina.gob.ar`), **PNA** (`info@prefecturanaval.gob.ar`: autorización escrita), **IGN** (`contacto@ign.gob.ar`: `tyc` aplicable), **APA Chaco** (`apa@chaco.gob.ar`: capas y autorización), **AIC** (formulario), **CONAE** (`atencion.usuario@conae.gov.ar`: licencia SAOCOM).
3. Registrar en HITL las cuentas/registros pendientes (CDSE, NASA Earthdata, CONAE, Google Flood) sin crearlas en el spike; invertir primero en CDSE por `DP-015`.
4. Mantener el gate de licencias: solo lista blanca activa habilitada; `INA`, `PNA`, `SMN`, `AIC`, `APA`, `IGN`, `Copernicus EMS` y `OSM` no habilitan fusión/exportación por defecto (`include_in_exports=false`) hasta condiciones/aprobación HITL (`OSM` requiere diseño legal ODbL/base separada). **Excepción acordada**: `Open-Meteo` sigue habilitada para uso/exportación **no comercial** con atribución, restricciones propagadas y límites (`SPIKE-02`, `DP-003`); su estado "condicional" refleja esas restricciones, no un bloqueo nuevo; si deviene comercial, migrar a GloFAS directo. `HydroSHEDS v2`, `Copernicus DEM`, `CHIRPS` y `DFO Global Flood Records` quedan disponibles para `SPIKE-03`/`SPIKE-04`; `HydroRIVERS v10` y `DFO Flood Event Maps` prohibidos en Capa Oro/exportaciones.
5. Actualizar `DP-002`/`DP-015` en HITL (no editados en este spike): `DP-002` mantiene set multi-fuente pero con estados condicionales/pendientes; `DP-015` no puede asumir DFO mapas; usar Sentinel-1/SAOCOM (sujetos a registro/licencia) y etiqueta de falta de calibración cuando corresponda.

## 11. Checklist de Cierre (DoD del Spike)

- [x] Todas las fuentes existentes inventariadas y clasificadas.
- [x] Cada fuente tiene ficha completa con evidencia, licencia, acceso y medio de solicitud.
- [x] Fuentes sin acceso/canal/licencia justificadas en lista negra con condición de reevaluación.
- [x] `docs/FUENTES_DE_DATOS.md`, lista blanca y lista negra actualizados.
- [x] Revisión de `security-governance-auditor` y QA completados (`NO BLOQUEA` / `APROBADO`, sin hallazgos 🔴).
- [ ] Aprobación HITL de las listas canónicas registrada.

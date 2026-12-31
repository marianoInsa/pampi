# Fuentes Candidatas — `SPIKE-09`

> **Estado:** consolidado en `docs/FUENTES_LISTA_BLANCA.md` y `docs/FUENTES_LISTA_NEGRA.md` al `2026-12-31 UTC`; se conserva como anexo de evidencia de `SPIKE-09` (`KB-044`). QA `APROBADO` y `security-governance-auditor` `NO BLOQUEA`; pendiente aprobación HITL de las listas canónicas.
>
> **Alcance:** descubrimiento de fuentes adicionales para PAMPI (`RD-01`, `RD-02`, `RD-04`; `RF-01..04`, `RF-09`; `RNF-07`, `RNF-10`, `RNF-16`, `RNF-18`; `DP-001`, `DP-002`, `DP-003`, `DP-015`). Evaluación documental y HTTP anónima; **no es dictamen legal externo**. Las dudas de licencia o términos quedan condicionales/pendientes.
>
> **Ventana de verificación:** `2026-12-31T00:41:14Z` a `2026-12-31T01:08:55Z` (UTC; la evidencia previa llega a `00:54:21Z` e incluye sondas de contacto INTA/MADES/INMET del follow-up). User-Agent identificable: `PAMPI-SPIKE-09-research/0.1`; timeout `20–30 s`; límite de respuesta `1 MiB` (ampliado a `2 MiB` solo para el manual PDF de ANA); sin credenciales, tokens, JWT, creación de cuentas, envío de solicitudes ni evasión de CAPTCHA/WAF/rate limits.
>
> **Evidencia:** crudo y encabezados HTTP en `/tmp/opencode/spike-09/raw/` (no versionados); índice consolidado en `/tmp/opencode/spike-09/evidence_http_all.json`. En las fichas se cita el prefijo de 12 hex del SHA-256; el hash completo está en `evidence_http_all.json` y los encabezados crudos en `/tmp/opencode/spike-09/raw/`. No se versionalizaron copias completas de documentos de terceros ni PII.
>
> **Criterio de clasificación propuesto:** *Lista blanca* = acceso público verificado y licencia compatible o compatible con condiciones documentadas; *Pendiente de solicitud* = sin acceso anónimo directo (registro/solicitud/pago) o con acceso técnico pero licencia no verificable, existiendo canal público de registro/contacto/acceso a la información; *Lista negra* = sin acceso público y sin canal público de solicitud, o licencia explícitamente incompatible con redistribución/obras derivadas. Las fuentes con `403`, `timeout` o páginas de error se registraron sin intentar eludirlas.

## Resumen

| ID | Fuente | Categoría | Propuesta | Acceso verificado | Licencia / términos |
| --- | --- | --- | --- | --- | --- |
| `CAND-02` | ICAA Corrientes — Estaciones y alertas | Hidrometría / meteorología | **Pendiente de solicitud** | Web pública; agregador de SNIH/INTA/Iberá/SMN | Sin licencia explícita; solicitar confirmación |
| `CAND-03` | IDESF Santa Fe — Situación hídrica y WMS | Hidrometría / hidrografía / riesgo | **Pendiente de solicitud** | WMS público; partes XLS públicos | Sin licencia explícita localizada; solicitar |
| `CAND-04` | CEDEI Chaco — Estaciones meteorológicas | Meteorología | **Blanca condicional** | Datos actuales públicos; histórico con registro gratuito | `CC-BY-4.0` declarado en JSON-LD del sitio |
| `CAND-05` | INTA — SIGA | Meteorología / agrometeorología | **Pendiente de solicitud** | Portal de descarga libre sin autenticación | “Libre descarga” sin identificador de licencia; confirmar |
| `CAND-06` | Defensa Civil Chaco | Alerta / protección civil | **Pendiente de solicitud** | Página institucional y acceso a información pública | Sin datos estructurados ni licencia; solicitar |
| `CAND-07` | ANA Brasil — HidroWeb / API | Hidrometría / meteorología | **Blanca condicional** | Portal Dados Abertos anónimo; API con registro/token | Dados abertos sin restricción de licencias; API con CPF/CNPJ |
| `CAND-08` | INMET Brasil | Meteorología / alertas | **Pendiente de solicitud** | ZIP históricos públicos; API WIS2 con timeout | Sitio `CC BY-ND 3.0`; licencia de datos a confirmar |
| `CAND-09` | CEMADEN Brasil | Meteorología / alertas / hidrología | **Pendiente de solicitud** | PED con registro/token; alertas en panel | Sitio `CC BY-ND 3.0`; licencia de datos a confirmar |
| `CAND-10` | ONS Brasil — Reservorios | Hidrometría / embalses | **Blanca activa** | CSV/Parquet anónimo en S3/portal | `CC-BY 4.0` |
| `CAND-11` | CPTEC/INPE — Previsión XML | Pronóstico | **Lista negra** | XML público anónimo | Prohíbe uso comercial/reproducción sin autorización expresa |
| `CAND-12` | DMH Paraguay — Niveles de río | Hidrometría | **Pendiente de solicitud** | Páginas públicas de niveles; histórico/Informes pagos | Sin licencia abierta explícita; solicitud con arancel |
| `CAND-13` | SIAGUAPY / MADES Paraguay | Hidrometría / alertas / inventario | **Pendiente de solicitud** | Niveles, alertas e histórico público anónimo | URL de licencias oficial es SPA sin texto verificable; confirmar con MADES |
| `CAND-14` | SENAMHI Bolivia | Hidrometría / meteorología | **Pendiente de solicitud** | Reportes PDF públicos; datos históricos presenciales/pagos | Sin licencia abierta explícita; solicitud con proforma |
| `CAND-15` | EBY — Yacyretá | Hidrometría / embalse | **Pendiente de solicitud** | Informes diarios públicos; OAIP | Sin licencia explícita; confirmar autorización |
| `CAND-16` | Itaipú Binacional | Hidrometría / embalse | **Pendiente de solicitud** | Boletín y estaciones públicos; datos técnicos por solicitud | Sin licencia explícita; solicitar por Ouvidoria |
| `CAND-17` | Comisión Trinacional Pilcomayo | Hidrometría / meteorología | **Pendiente de solicitud** | Páginas públicas; descargas requieren registro/login | Sin licencia explícita; registro y confirmación |
| `CAND-18` | INUMET Uruguay | Meteorología | **Blanca condicional** | Catálogo abierto con CSV/XML/XLSX anónimo | Licencia de Datos Abiertos de Uruguay (DAG) |
| `CAND-19` | DINAGUA Uruguay — Observatorio Hídrico | Hidrometría | **Blanca condicional** | Página pública; CKAN histórico abierto; WFS con timeout | Licencia de Datos Abiertos de Uruguay (DAG) |
| `CAND-20` | GRDC — Global Runoff Data Centre | Hidrometría / caudal | **Lista negra** | Solicitud identificada; descarga por enlace temporal | No comercial ni redistribución sin autorización previa |
| `CAND-21` | GEOGLOWS v2 | Pronóstico hidrológico | **Blanca activa** | REST/AWS S3 sin cuenta | `CC-BY-4.0` |
| `CAND-23` | Copernicus GFM | Evidencia espacial / inundación | **Pendiente de solicitud** | Portal/STAC; API con token y registro gratuito | Términos CEMS/Copernicus con citación |
| `CAND-24` | JRC Global Surface Water | Hidrografía / línea base | **Blanca condicional** | Descarga/GeoTIFF y WMTS públicos | Copernicus, sin restricción de uso; citación obligatoria |
| `CAND-25` | MERIT DEM / MERIT Hydro | DEM / hidrografía | **Pendiente de solicitud** | Registro con formulario y contraseña | Doble licencia `CC BY-NC 4.0` u `ODbL 1.0`; no compatible directo con CC-BY-4.0 en bases derivadas |
| `CAND-27` | NOAA GFS | Meteorología / pronóstico | **Blanca activa** | NOMADS/HTTPS y AWS sin cuenta | Dominio público NOAA; atribución solicitada |
| `CAND-28` | NOAA CPC Daily Precipitation | Meteorología / precipitación | **Pendiente de solicitud** | Página oficial 200; descarga THREDDS con timeout | Términos no verificados en HTML crudo; confirmar con NOAA |
| `CAND-29` | ECMWF ERA5 / CDS | Meteorología / reanálisis | **Pendiente de solicitud** | Registro gratuito y aceptación de licencia | `CC-BY-4.0` vía CDS (JSON-LD) |
| `CAND-30` | GPCC / DWD | Meteorología / precipitación | **Blanca activa** | Descarga directa anónima | `CC-BY-4.0`; atribución y DOI |
| `CAND-31` | Landsat / USGS | Satélite / evidencia espacial | **Pendiente de solicitud** | EarthExplorer/ERS; cuenta gratuita para archivo | Dominio público; atribución solicitada |
| `CAND-32` | NASADEM | DEM | **Pendiente de solicitud** | Earthdata Login; catálogo 403/503 en la ventana | Dominio público / `CC0` |
| `CAND-33` | ALOS World 3D — AW3D30 | DEM | **Pendiente de solicitud** | Registro JAXA obligatorio; página principal en mantenimiento | Uso gratuito incluso comercial con aviso previo y atribución |
| `CAND-34` | NASA VIIRS NRT Flood (VCDWD) | Evidencia espacial / inundación | **Pendiente de solicitud** | Archivo NRT con Earthdata Login; ficha 403 | NASA abierto; confirmar licencia específica y registro |

**Totales:** **31 fuentes nuevas evaluadas**: **9 propuestas blancas** (4 activas, 5 condicionales), **20 pendientes de solicitud/confirmación** y **2 propuestas de lista negra**. Además, **3 duplicados con SPIKE-08** (`AR-APA-CHACO`, `GL-CEMS-EMS`, `GL-OSM`) se retiran del conteo de nuevas y se documentan para merge/HITL.

---

## Propuestas para lista blanca

> Acceso público verificado y licencia compatible o compatible con condiciones documentadas. Ninguna queda activa en PAMPI hasta auditoría/HITL.

### Lista blanca activa (propuesta)

- `CAND-10` **ONS Brasil — Reservorios:** datos hidráulicos diarios/horarios abiertos, `CC-BY 4.0`, anónimos, relevantes para aguas arriba del Paraná.
- `CAND-21` **GEOGLOWS v2:** pronóstico global de caudal diario a 15 días e histórico retrospectivo, `CC-BY-4.0`, REST y AWS sin cuenta.
- `CAND-27` **NOAA GFS:** pronóstico meteorológico global 0.25°, 4 ciclos/día, abierto y sin autenticación.
- `CAND-30` **GPCC / DWD:** precipitación grillada diaria/mensual global, `CC-BY-4.0`, descarga anónima.

### Lista blanca condicional (propuesta)

- `CAND-04` **CEDEI Chaco:** estaciones chaqueñas cada 10 min con licencia `CC-BY-4.0` declarada en JSON-LD; histórico requiere registro gratuito y verificar términos.
- `CAND-07` **ANA Brasil:** Portal de Dados Abertos anónimo y declaración de datos sin restricción de licencias; API HidroWebService requiere registro con CPF/CNPJ y token, no usar hasta autorización.
- `CAND-18` **INUMET:** observaciones horarias de estaciones automáticas seleccionadas en catálogo abierto con licencia DAG de Uruguay.
- `CAND-19` **DINAGUA:** observatorio hidrológico público e histórico `2017–2019` en CKAN con licencia DAG; acceso programático actual (WFS/observatorio) no respondió en la ventana.
- `CAND-24` **JRC Global Surface Water:** línea base histórica de agua superficial 1984–2024 con citación `EC JRC/Google`; no es tiempo real.

---

## Pendientes de solicitud

> Fuentes sin acceso anónimo directo (registro, solicitud, pago o contacto) o con acceso técnico pero licencia no verificable, con canal público documentado. **No usar, fusionar ni exportar hasta autorización/confirmación.**

- `CAND-02` **ICAA Corrientes:** acceso público a estaciones y enlaces a SNIH/INTA/Iberá/SMN; valor propio limitado y licencia sin explicitar.
- `CAND-03` **IDESF Santa Fe:** WMS público y partes históricas XLS; sin licencia explícita y página de restricciones devuelve error.
- `CAND-05` **INTA SIGA:** descarga libre sin autenticación, pero sin licencia explícita identificada.
- `CAND-06` **Defensa Civil Chaco:** sin catálogo/API de alertas localizado; solicitar datos y términos vía acceso a la información pública.
- `CAND-08` **INMET:** datos históricos públicos, pero sitio con `CC BY-ND 3.0` y API/WIS2 no verificados; aclarar licencia de datos.
- `CAND-09` **CEMADEN:** PED con token/registro y sitio `CC BY-ND 3.0`; aclarar licencia y condiciones de derivados.
- `CAND-12` **DMH Paraguay:** niveles actuales públicos; series históricas/informes mediante solicitud y arancel; sin licencia abierta.
- `CAND-13` **SIAGUAPY:** niveles, alertas e histórico públicos; permisos comerciales/derivados no verificables (URL de licencias SPA sin texto); solicitar confirmación a MADES.
- `CAND-14` **SENAMHI Bolivia:** reportes PDF públicos; datos históricos requieren carta presencial, proforma y pago.
- `CAND-15` **EBY:** informes diarios de embalse/caudales y alertas públicos; sin licencia explícita; OAIP disponible.
- `CAND-16` **Itaipú:** boletín y estaciones públicos; datos técnicos mediante formulario/Ouvidoria; sin licencia explícita.
- `CAND-17` **Comisión Trinacional Pilcomayo:** páginas públicas e inventario de estaciones; descargas requieren registro/login y licencia no explícita.
- `CAND-23` **Copernicus GFM:** datos globales de inundación Sentinel-1; API con token/registro gratuito y términos CEMS.
- `CAND-25` **MERIT DEM/Hydro:** requiere registro/contraseña y elección de licencia `CC BY-NC 4.0` u `ODbL 1.0`.
- `CAND-28` **NOAA CPC:** precipitación diaria global 0.5° descrita en página PSL; términos no verificados en HTML crudo y descarga THREDDS con timeout; confirmar licencia/términos antes de usar.
- `CAND-29` **ECMWF ERA5:** `CC-BY-4.0`, pero descarga requiere registro gratuito y aceptación de términos.
- `CAND-31` **Landsat:** dominio público, pero descarga de archivo requiere cuenta ERS gratuita.
- `CAND-32` **NASADEM:** `CC0`, pero requiere Earthdata Login; ficha oficial con `403`/`503`/timeout en esta ventana.
- `CAND-33` **ALOS AW3D30:** requiere registro JAXA; términos permiten uso comercial con aviso previo.
- `CAND-34` **NASA VIIRS NRT Flood:** requiere Earthdata Login/token; página NRT advierte cese de datos Terra el `2026-12-01` y recomienda productos alternativos; VCDWD verificado en archivo; estado formal de MODIS no verificado.

---

## Propuestas para lista negra

> Fuentes sin acceso público y sin canal público de solicitud, o con licencia explícitamente incompatible. Incluir motivo, evidencia y condición de reevaluación.

- `CAND-11` **CPTEC/INPE — Previsión XML:** licencia explícita prohíbe uso comercial y reproducción total/parcial sin autorización expresa.
- `CAND-20` **GRDC — Global Runoff Data Centre:** política general restringe a uso no comercial y prohíbe redistribución sin autorización previa; descarga identificada y sujeta a aprobación.

---

## Fuentes existentes no reevaluadas (deduplicación)

No se cuentan como candidatas nuevas por estar ya en [FUENTES_DE_DATOS.md](FUENTES_DE_DATOS.md): `INA SIyAH`, `SNIH`, `Prefectura Naval Argentina`, `SMN Datos Abiertos/SAT/SINARAME`, `CONAE`, visores provinciales genéricos, `Google Flood Hub`, `GloFAS`, `NASA GPM/IMERG`, `CHIRPS`, `DFO`, `Open-Meteo Flood API`, `Google Earth Engine`, `Copernicus Data Space/Sentinel-1/2`, `Copernicus DEM`, `HydroSHEDS v2 Core RIV 1s`, `HydroRIVERS v10` y `Mapzen Terrain Tiles`. Varias semillas del spike ya estaban cubiertas por esas fuentes; la búsqueda se dirigió a fuentes adicionales no listadas.

---

## Duplicados fusionados con evidencia (no cuentan como nuevas)

> Estas fuentes ya estaban identificadas en `SPIKE-08` / listas canónicas. No se crearon IDs nuevos; se retiraron del conteo de fuentes nuevas y su evidencia se incorporó a las fichas canónicas. La aprobación final queda sujeta a HITL.

| ID canónico | Fuente | Clasificación canónica final | Propuesta previa de candidata | Resolución de merge |
| --- | --- | --- | --- | --- |
| `AR-APA-CHACO` | APA Chaco — Mapa Hidrometeorológico | Lista blanca condicional | Pendiente de solicitud | Se mantiene condicional con `include_in_exports=false`: hay acceso público directo verificado (endpoints JSON), pero falta confirmación de licencia/uso. |
| `GL-CEMS-EMS` | Copernicus EMS — On-Demand Mapping | Lista blanca condicional | Lista blanca condicional | Coincide: se mantiene condicional con `include_in_exports=false` hasta verificar un producto público descargable; términos y restricciones de activación documentados. |
| `GL-OSM` | OpenStreetMap / Overpass API | Lista blanca condicional; `include_in_exports=false` | Lista blanca condicional | Coincide: ODbL share-alike no es compatible directo con `CC-BY-4.0` para bases derivadas; bloqueada para exportación/fusión hasta diseño legal/base separada o exclusión. |

### Evidencia de duplicados

- `AR-APA-CHACO`: https://mapas.apachaco.gob.ar/ (`200`, `2026-12-31T00:41:14Z`, `sha256:a57538dc9ee9`): “Vista pública / Vista privada / Ingresar”; endpoints JSON públicos `/public/estaciones/chaco_datos` (`200`, `2026-12-31T00:49:48Z`, `sha256:f3bde2eee004`) e `/public/indicadores-alerta/reportes/vigente` (`200`, `2026-12-31T00:49:49Z`, `sha256:a10e2c88d5c9`); canal de acceso a información: https://gobiernoabierto.chaco.gob.ar/transparencia/acceso-informacion/ (`200`, `2026-12-31T00:41:16Z`, `sha256:f2122b5edcf0`). No se afirma licencia abierta del mapa ni pertenencia al portal de datos abiertos provincial.
- `GL-CEMS-EMS`: https://mapping.emergency.copernicus.eu/terms-and-conditions/ (`200`, `2026-12-31T00:43:07Z`, `sha256:c2b43a34d37b`): “free access… reproduction; distribution… adaptation… citation”; “Some data… restricted… registration”; autorización (`200`, `2026-12-31T00:49:43Z`, `sha256:2e95faadd2db`): “Only Authorised User can request the service”.
- `GL-OSM`: https://www.openstreetmap.org/copyright (`200`, `2026-12-31T00:43:16Z`, `sha256:e17a6e437315`): “you may distribute the result only under the same license… ODbL”; consulta mínima (`200`, `2026-12-31T00:46:06Z`, `sha256:6c8437361eec`): `"copyright":"The data included in this document is from www.openstreetmap.org. The data is made available under ODbL."`. La obligación share-alike de ODbL no permite afirmar compatibilidad directa con la licencia única `CC-BY-4.0` para bases derivadas.

---

## Fichas

### `CAND-02` — ICAA Corrientes — Estaciones hidro-meteorológicas

- **Categoría:** hidrometría / meteorología / alerta.
- **Origen / institución:** Instituto Correntino del Agua y del Ambiente (ICAA), Provincia de Corrientes, Argentina.
- **Descripción breve:** acceso provincial a estaciones hidro-meteorológicas en tiempo real y datos históricos de Corrientes, con enlaces a reportes de alerta y a redes nacionales/provinciales.
- **Página web:** https://icaa.gov.ar/instructivo-acceso-estacion-icaa/
- **API / documentación:** sin API pública documentada; el visualizador declara como fuente el Sistema Nacional de Información Hídrica (SNIH) y redes INTA/Iberá/INTA/SMN.
- **Contenido:** altura de ríos, lluvia, temperatura, humedad, presión y viento; enlaces a alertas/informes hidrometeorológicos; estación meteorológica ICAA; enlaces a PNA/INA/EBY/Itaipú/CARU.
- **Cobertura espacial / temporal:** Provincia de Corrientes (incluye estaciones del río Paraná aguas arriba de la cuenca piloto); variable según red; datos actuales e históricos del visualizador.
- **Cadencia:** “tiempo real”/actualización continua según página; sin contrato de cadencia por estación.
- **Formato / autenticación:** HTML/JS; descarga de registros propios de estación ICAA en enlaces de texto/archivo (según página de registro); sin autenticación para visualización.
- **Acceso:** público anónimo en visualizador y páginas; gran parte de los datos subyacentes son SNIH/INTA/Iberá/SMN ya existentes en `docs/FUENTES_DE_DATOS.md`.
- **Medio de solicitud:** contacto institucional ICAA: https://icaa.gov.ar/contacto/ ; correo `mesadeentradas@icaa.gov.ar`; teléfono institucional publicado.
- **Licencia / términos:** no se encontró licencia explícita de reutilización en las páginas consultadas; el portal declara fuente SNIH para el visualizador.
- **Atribución requerida:** por confirmar; prever “ICAA / fuente SNIH y redes indicadas”.
- **Restricciones:** licencia no verificada; evitar duplicar SNIH; la mayoría de los enlaces son agregación de fuentes existentes; no asumir derechos sobre redes de terceros.
- **Compatibilidad PAMPI (`Apache-2.0` + `CC-BY-4.0`):** requiere revisión legal / posible duplicación de fuente existente.
- **Evidencia:** https://icaa.gov.ar/instructivo-acceso-estacion-icaa/ (`200`, `2026-12-31T00:41:18Z`, `sha256:28c125bf14ab`): “Hacé clic en una estación para ver sus datos en tiempo real, los últimos registros y los datos históricos. Fuente: Sistema Nacional de Información Hídrica…”; https://icaa.gov.ar/ (`200`, `2026-12-31T00:46:48Z`, `sha256:64172bd5a337`): enlace “Acceso a Estación Meteorológica ICAA / MONITOREO ESTACIONES Y RADARES”; `https://icaa.gov.ar/hidrometeorologia/altura-de-los-rios/` devolvió `404` en la ventana.
- **Estado:** **Pendiente de solicitud** (confirmar licencia y valor propio; no usar como fuente nueva hasta aclarar duplicación).
- **Observaciones:** utilidad principal como gateway provincial y para la estación ICAA/alerta local; la mayoría de series ya están en SNIH. Próximo paso: consultar a ICAA sobre licencia de sus propios registros e informes; si no aporta datos propios, no sumar a línea base para evitar doble conteo.

### `CAND-03` — IDESF Santa Fe — Situación hídrica, WMS y partes de altura

- **Categoría:** hidrometría / hidrografía / riesgo hídrico.
- **Origen / institución:** Infraestructura de Datos Espaciales de Santa Fe (IDESF), Ministerio de Obras Públicas, Provincia de Santa Fe, Argentina.
- **Descripción breve:** geoportal provincial con mapa de precipitaciones y alturas hidrométricas, partes históricos del Río Paraná y del Salado, y servicios WMS con capas de hidrografía, riesgo, defensas y estaciones de bombeo.
- **Página web:** https://www.santafe.gob.ar/idesf/geoportal/paginas/situacion-hidrica
- **API / documentación:** WMS público `https://aswe.santafe.gov.ar/idesf/wms?service=WMS&version=1.3.0&request=GetCapabilities`; partes históricos XLS enlazados desde la página; catálogo/visualizador IDESF.
- **Contenido:** alturas hidrométricas, partes del Río Paraná (histórico 2009–2024) y Salado (2010–2024), WMS con curvas de nivel, áreas de riesgo hídrico, cuencas, ríos, canales, defensas, estaciones de bombeo y localidades.
- **Cobertura espacial / temporal:** Provincia de Santa Fe; partes del Paraná 2009–2024 y del Salado 2010–2024; WMS con capas estáticas/actualizables.
- **Cadencia:** partes diarios/históricos según página; WMS sin cadencia garantizada; catálogo con metadatos.
- **Formato / autenticación:** WMS XML/PNG; XLS para partes históricos; HTML/visor; acceso anónimo a WMS y XLS; descarga de capas sujeta a registro/contacto institucional según páginas del geoportal.
- **Acceso:** público anónimo para WMS y partes XLS; la página de “Restricciones de Uso” consultada devolvió HTTP `200` con contenido “Página no econtrada”, por lo que no se tuvo un término vivo.
- **Medio de solicitud:** contacto IDESF: https://www.santafe.gov.ar/idesf/geoportal/paginas/contacto ; correo `idesf@santafe.gov.ar`; teléfono institucional publicado.
- **Licencia / términos:** no se localizó licencia explícita en la página de situación hídrica ni en el WMS; términos de descarga no verificables por la página caída.
- **Atribución requerida:** por confirmar; prever fuente, productor/autor y fechas de origen/actualización.
- **Restricciones:** licencia no verificada; no asumir reutilización libre; respetar registro para descargas de capas; WMS público no implica licencia abierta.
- **Compatibilidad PAMPI (`Apache-2.0` + `CC-BY-4.0`):** requiere revisión legal; solicitar términos y autorización.
- **Evidencia:** https://www.santafe.gob.ar/idesf/geoportal/paginas/situacion-hidrica (`200`, `2026-12-31T00:41:20Z`, `sha256:52dd7531221b`): “Partes de alturas del Río Paraná… Histórico 2009-2024”; WMS (`200`, `2026-12-31T00:41:20Z`, `sha256:81cb01c06701`): capas `areas_de_riesgo_hidrico`, `saguas_trazas_defensas`, `saguas_estaciones_bombeo`; XLS de partes 01-2024 (`200`, `2026-12-31T00:44:25Z`, `sha256:189e72a781fa`, `application/vnd.ms-excel`); contacto (`200`, `2026-12-31T00:50:47Z`, `sha256:7afab6fb2827`): “E-mail: idesf@santafe.gov.ar”.
- **Estado:** **Pendiente de solicitud** (confirmar licencia y autorización; WMS/XLS técnicamente accesibles).
- **Observaciones:** útil para validación de alturas del Paraná/Salado y capas de defensas/riesgo; no cubre la cuenca piloto chaqueña pero sí aguas arriba/delta. Próximo paso: pedir por correo términos de uso de WMS y XLS; no usar hasta respuesta.

### `CAND-04` — CEDEI Chaco — Estaciones Meteorológicas del Chaco

- **Categoría:** meteorología / agrometeorología.
- **Origen / institución:** Centro de Documentación e Información (CEDEI), Ministerio de la Producción y Desarrollo Económico Sostenible, Gobierno del Chaco, Argentina.
- **Descripción breve:** red provincial de estaciones meteorológicas con datos actuales de temperatura, humedad, precipitación y viento, actualizados cada 10 minutos; datos históricos y gráficos requieren registro gratuito.
- **Página web:** https://estaciones-produccion.chaco.gob.ar/
- **API / documentación:** sin API pública documentada; página SPA con datos embebidos (`stationsData`) y sección de registro/login; contacto para históricos `cedeichaco@chaco.gov.ar`.
- **Contenido:** temperatura, humedad ambiente, precipitación acumulada y ráfagas/viento; estaciones chaqueñas; series históricas y gráficos tras registro.
- **Cobertura espacial / temporal:** Provincia del Chaco (cuenca piloto `DP-001`); datos actuales de la red provincial; histórico desde registro (profundidad no verificada).
- **Cadencia:** cada 10 minutos según sitio oficial y nota del Ministerio de Producción; históricos no verificados.
- **Formato / autenticación:** HTML/JSON embebido; registro gratuito para funcionalidades históricas; sin API documentada.
- **Acceso:** público anónimo para datos actuales; registro gratuito para histórico/gráficos; no se creó cuenta.
- **Medio de solicitud:** registro gratuito en el propio sitio (enlace de registro visible en la página verificada); solicitudes de históricos a `cedeichaco@chaco.gov.ar`.
- **Licencia / términos:** JSON-LD del sitio declara `"license": "https://creativecommons.org/licenses/by/4.0/"`; página indica “Los datos meteorológicos son públicos y se actualizan cada 10 minutos”. No se identificó documento legal separado.
- **Atribución requerida:** “Ministerio de la Producción - Gobierno del Chaco / CEDEI” según `creator` del JSON-LD; confirmar texto exacto.
- **Restricciones:** verificar que la licencia CC-BY-4.0 cubra datos históricos y no solo el conjunto actual; respetar registro y límites no documentados; no asumir API estable.
- **Compatibilidad PAMPI (`Apache-2.0` + `CC-BY-4.0`):** compatible con condiciones (atribución y verificación de términos del registro).
- **Evidencia:** https://estaciones-produccion.chaco.gob.ar/ (`200`, `2026-12-31T00:41:21Z`, `sha256:685c1d999e4a`): “Los datos meteorológicos son públicos y se actualizan cada 10 minutos”; JSON-LD: `"name":"Datos Meteorológicos del Chaco"... "license":"https://creativecommons.org/licenses/by/4.0/"`; contacto y solicitud de históricos `cedeichaco@chaco.gov.ar`.
- **Estado:** **Lista blanca condicional (propuesta)**.
- **Observaciones:** fuente local muy relevante para lluvia/estado de suelo en Chaco; complementa SMN/APA. Bloqueante menor: confirmar alcance legal del JSON-LD y condiciones de registro para históricos; sin API formal, el conector deberá documentar extracción estable o solicitar API.

### `CAND-05` — INTA — SIGA (Sistema de Información y Gestión Agrometeorológica)

- **Categoría:** meteorología / agrometeorología.
- **Origen / institución:** Instituto Nacional de Tecnología Agropecuaria (INTA), Argentina.
- **Descripción breve:** base nacional de estaciones agrometeorológicas de INTA y redes asociadas, con consulta actual e histórica y descarga de variables diarias.
- **Página web:** https://siga.inta.gob.ar/
- **API / documentación:** portal SPA y módulo de datos; documentación institucional https://www.argentina.gob.ar/informacion-agroclimatica ; no se identificó API REST pública documentada en las páginas oficiales consultadas.
- **Contenido:** precipitación, temperaturas, humedad, viento, radiación, humedad de suelo y otras variables agrometeorológicas; estaciones INTA y extra-INTA.
- **Cobertura espacial / temporal:** Argentina (incluye estaciones en Chaco y Corrientes); series actuales e históricas; profundidad variable por estación.
- **Cadencia:** observaciones diarias/actuales según estación; sin contrato de cadencia verificado.
- **Formato / autenticación:** descarga por estación desde el portal (formato no verificado en esta ventana); acceso sin autenticación.
- **Acceso:** público anónimo con “libre descarga” según páginas oficiales; no se descargaron series por límite de alcance.
- **Medio de solicitud:** formulario de contacto oficial de INTA: https://www.argentina.gob.ar/inta/contacto (redirige a https://atencionciudadana.inta.gob.ar/); no se envió consulta.
- **Licencia / términos:** “Todos los datos son de libre descarga” en Argentina.gob.ar, pero sin identificador de licencia abierta (CC-BY/CC0) visible en el sitio consultado; no se identificó licencia de datos separada.
- **Atribución requerida:** por confirmar; prever “INTA / red agrometeorológica”.
- **Restricciones:** licencia de datos no verificada; portal SPA con posible fragilidad; no asumir redistribución comercial sin permiso.
- **Compatibilidad PAMPI (`Apache-2.0` + `CC-BY-4.0`):** requiere revisión legal; probablemente compatible con atribución si INTA confirma.
- **Evidencia:** https://siga.inta.gob.ar/ (`200`, `2026-12-31T00:41:23Z`, `sha256:dbba70769967`): “SIGA - Sistema de Información y Gestión Agrometeorológica”; https://www.argentina.gob.ar/informacion-agroclimatica (`200`, `2026-12-31T00:41:23Z`, `sha256:086af7a9b747`): “Todos los datos son de libre descarga y se pueden consultar de manera permanente”; https://www.argentina.gob.ar/inta/contacto (`200`, `2026-12-31T01:00:16Z`, `sha256:a0e84b07aa20`; redirige a `https://atencionciudadana.inta.gob.ar/`): “Contacto… Completá el formulario…”.
- **Estado:** **Pendiente de solicitud** (confirmar licencia de datos y formato/API).
- **Observaciones:** complemento útil de lluvia local (especialmente Chaco/Corrientes); menor prioridad que CEDEI/APA por falta de licencia y API claros. Próximo paso: pedir términos de reutilización y especificación de descarga/API.

### `CAND-06` — Defensa Civil Chaco

- **Categoría:** alerta / protección civil.
- **Origen / institución:** Dirección de Defensa Civil, Subsecretaría de Protección Civil, Ministerio de Gobierno, Justicia, Trabajo y Derechos Humanos, Provincia del Chaco, Argentina.
- **Descripción breve:** organismo provincial de protección civil; publica acciones institucionales y comunicados, pero no se localizó catálogo/API de alertas estructuradas ni serie histórica descargable.
- **Página web:** https://mapadelestado.chaco.gob.ar/dependencia/ver/279
- **API / documentación:** sin API ni catálogo de datos localizado; solo página institucional y canales de noticias/redes.
- **Contenido:** responsabilidades y acciones de defensa civil; articulación de alertas y alarma; no se encontraron datasets estructurados.
- **Cobertura espacial / temporal:** Provincia del Chaco; cobertura de datos no verificable.
- **Cadencia:** no aplica / no documentada.
- **Formato / autenticación:** HTML; sin autenticación.
- **Acceso:** página institucional pública; datos de alerta estructurados no disponibles públicamente en el sitio consultado.
- **Medio de solicitud:** acceso a la información pública de Chaco (Ley N° 2486-A): https://gobiernoabierto.chaco.gob.ar/transparencia/acceso-informacion ; guía de trámite https://tramites.chaco.gob.ar/tramite/Gobierno-Abierto-Acceso-a-la-Informacion-Publica-Ley-2486-A
- **Licencia / términos:** no se encontró licencia/términos de datos; contenido institucional sin licencia explícita.
- **Atribución requerida:** por confirmar.
- **Restricciones:** no usar como fuente de alerta estructurada; no hay dataset verificado; evitar scrapear redes sociales o comunicados sin licencia.
- **Compatibilidad PAMPI (`Apache-2.0` + `CC-BY-4.0`):** requiere revisión legal; actualmente no hay datos reutilizables verificados.
- **Evidencia:** https://mapadelestado.chaco.gob.ar/dependencia/ver/279 (`200`, `2026-12-31T00:41:25Z`, `sha256:7dc944e78b8b`): acciones incluyen “Diseñar subsistemas y redes de información de alerta y alarma”; https://tramites.chaco.gob.ar/tramite/Gobierno-Abierto-Acceso-a-la-Informacion-Publica-Ley-2486-A (`200`, `2026-12-31T00:41:25Z`, `sha256:7924ee5ec68b`): formulario de solicitud de información pública.
- **Estado:** **Pendiente de solicitud** (solicitar feed/archivo de alertas y términos; sin datos estructurados actuales).
- **Observaciones:** relevante por `RF-09`/`RF-26` y aviso oficial, pero el valor como fuente de datos es bajo hasta que exista catálogo/API. Próximo paso: pedido de acceso a la información sobre alertas emitidas, formato y licencia; si no hay datos, no incorporar.

### `CAND-07` — ANA Brasil — HidroWeb y API HidroWebService

- **Categoría:** hidrometría / meteorología.
- **Origen / institución:** Agência Nacional de Águas e Saneamento Básico (ANA), Brasil.
- **Descripción breve:** portal HidroWeb y Portal de Dados Abertos con la Red Hidrometeorológica Nacional (niveles, caudales, lluvia, calidad, sedimentos); API HidroWebService documentada con autenticación.
- **Página web:** https://www.snirh.gov.br/hidroweb/ (redirige a la página gov.br de HidroWeb)
- **API / documentación:** Swagger/OpenAPI: https://www.ana.gov.br/hidrowebservice/api-docs ; manual PDF: https://www.gov.br/ana/pt-br/assuntos/monitoramento-e-eventos-criticos/monitoramento-hidrologico/orientacoes-manuais/manuais/manual-hidrowebservice_publica.pdf ; portal abierto: https://dadosabertos.ana.gov.br/
- **Contenido:** alturas, caudales, precipitación, climatología, calidad de agua y sedimentos; estaciones convencionales y telemétricas; Hidrosat (estimación satelital) en inventario/series.
- **Cobertura espacial / temporal:** Brasil; incluye estaciones de la cuenca alta/media del Paraná y afluentes; histórico y series telemétricas (consulta API limitada a ventanas de 30 días para telemétricas; Hidrosat hasta 366 días según Swagger).
- **Cadencia:** diaria/telemétrica según red; portal de datos abiertos con conjuntos actualizados según dataset; API con series recientes.
- **Formato / autenticación:** portal abierto HTML/descargas en formatos abiertos; API REST JSON con OAuth/bearer JWT (`securityDefinitions: Authorization`, `bearerFormat: JWT`); token temporal según manual.
- **Acceso:** Portal de Dados Abertos público anónimo; API requiere solicitud por correo a `hidro@ana.gov.br` con nombre, CPF/CNPJ y email, y aprobación posterior.
- **Medio de solicitud:** API: correo `hidro@ana.gov.br`, asunto “Solicitação de acesso à API HidroWebService…”, datos de cadastro; portal abierto: https://dadosabertos.ana.gov.br/ ; contacto API: `stiatende@ana.gov.br` en OpenAPI.
- **Licencia / términos:** página oficial de dados abertos: “disponibilizados livremente… sem restrição de licenças, patentes ou mecanismos de controle”; noticia institucional pide “devido crédito à fonte e ao autor – no caso, a ANA”. No se halló licencia SPDX/CC explícita.
- **Atribución requerida:** ANA como fuente; confirmar texto exacto.
- **Restricciones:** API exige CPF/CNPJ (puede requerir entidad brasileña o convenio); no usar API sin autorización; token no debe almacenarse; validar términos del portal abierto y límites.
- **Compatibilidad PAMPI (`Apache-2.0` + `CC-BY-4.0`):** compatible con condiciones (datos abiertos con atribución) para portal; API requiere revisión operativa/legal por CPF/CNPJ y autenticación.
- **Evidencia:** https://dadosabertos.ana.gov.br/ (`200`, `2026-12-31T00:41:47Z`, `sha256:530a37694aff`); https://www.gov.br/ana/pt-br/acesso-a-informacao/dados-abertos (`200`, `2026-12-31T00:41:47Z`, `sha256:718ff2f1aa34`): “Os dados abertos são disponibilizados livremente… sem restrição de licenças…” ; https://www.ana.gov.br/hidrowebservice/api-docs (`200`, `2026-12-31T00:44:26Z`, `sha256:ab715ea45626`): “securityDefinitions… Authorization… bearer… JWT”; manual oficial (`200`, `2026-12-31T00:51:25Z`, `sha256:89e2929cb436`) instruye e-mail con CPF/CNPJ.
- **Estado:** **Lista blanca condicional (propuesta)** (portal abierto anónimo; API pendiente de registro/autorización).
- **Observaciones:** prioridad alta para aguas arriba del Paraná (Brasil). Usar inicialmente Portal de Dados Abertos/HidroWeb; API queda bloqueada hasta evaluar si PAMPI puede solicitar acceso con CPF/CNPJ o vía institución aliada. No se probó token ni se creó cuenta.

### `CAND-08` — INMET Brasil — Dados Históricos y WIS2

- **Categoría:** meteorología / alertas.
- **Origen / institución:** Instituto Nacional de Meteorologia (INMET), Ministério da Agricultura e Pecuária, Brasil.
- **Descripción breve:** red meteorológica nacional brasileña; publica ZIP anuales de estaciones automáticas y productos de pronóstico/avisos; API de observaciones y nodo WIS2 con autenticación o timeouts según servicio.
- **Página web:** https://portal.inmet.gov.br/dadoshistoricos
- **API / documentación:** catálogo WIS2: https://wis2bra.inmet.gov.br/oapi/collections/discovery-metadata/items?f=html (timeout en la ventana); portal de datos históricos y BDMEP https://bdmep.inmet.gov.br/ ; sin documentación de API de estaciones verificada en el portal oficial (la URL de manual probada devolvió `404`).
- **Contenido:** temperatura, humedad, precipitación, presión, viento, radiación y otros parámetros; series diarias/horarias; avisos meteorológicos severos (portal/avisos); ZIP anuales de estaciones automáticas.
- **Cobertura espacial / temporal:** Brasil; incluye estaciones en la cuenca alta del Paraná y estados limítrofes; ZIP automáticos desde 2000 hasta 2026 (según página).
- **Cadencia:** observaciones horarias/diarias; ZIP anuales; actualización diaria/semanal según producto.
- **Formato / autenticación:** ZIP anuales (descarga directa, sin auth); BDMEP/portal; WIS2 con timeout; API de estaciones con token según documentación comunitaria no verificada oficialmente.
- **Acceso:** página de datos históricos y ZIP públicos; descarga de un ZIP grande no se realizó por límite de tamaño; WIS2 no respondió (`000`, timeout) en dos intentos.
- **Medio de solicitud:** Fale Conosco INMET: https://portal.inmet.gov.br/fale-conosco (correo general `inmet@inmet.gov.br`, API `api@inmet.gov.br`, Fala.BR); Acesso à Informação: https://portal.inmet.gov.br/informacao ; no se envió solicitud.
- **Licencia / términos:** pie de página oficial en `https://www.gov.br/agricultura/pt-br/assuntos/inmet`: “Todo o conteúdo deste site está publicado sob a licença Creative Commons Atribuição-SemDerivações 3.0 Não Adaptada.” No está claro si esa licencia cubre datos/observaciones o solo contenido del sitio; no se halló licencia de datos separada.
- **Atribución requerida:** INMET; texto exacto a confirmar.
- **Restricciones:** `CC BY-ND 3.0` puede impedir obras derivadas si se aplica a los datos; API/token no verificados; no usar en fusión/exportación hasta aclarar licencia; respetar la normativa de acceso a información.
- **Compatibilidad PAMPI (`Apache-2.0` + `CC-BY-4.0`):** requiere revisión legal; posible incompatibilidad por cláusula `ND` si cubre datos; pendiente de aclaración.
- **Evidencia:** https://portal.inmet.gov.br/dadoshistoricos (`200`, `2026-12-31T00:41:48Z`, `sha256:a9e0cc8c604d`): “DADOS HISTÓRICOS ANUAIS… ANO 2000 (AUTOMÁTICA)…”; https://www.gov.br/agricultura/pt-br/assuntos/inmet (`200`, `2026-12-31T00:49:51Z`, `sha256:7d43303a5a52`): pie “Creative Commons Atribuição-SemDerivações 3.0 Não Adaptada”; WIS2 (`000`, timeout `2026-12-31T00:42:08Z` y `2026-12-31T00:44:56Z`); https://portal.inmet.gov.br/fale-conosco (`200`, `2026-12-31T01:07:50Z`, `sha256:c7d508940451`): “Informações Gerais… inmet@inmet.gov.br… Solicitação de acesso a API… api@inmet.gov.br… FALA.BR”; https://portal.inmet.gov.br/informacao (`200`, `2026-12-31T01:07:51Z`, `sha256:28a59f23d45d`): “Acesso à Informação”.
- **Estado:** **Pendiente de solicitud** (aclarar licencia de datos y condiciones de API/WIS2).
- **Observaciones:** datos brasileños de lluvia/estado atmosférico muy útiles para cuenca alta; el bloqueo legal (`ND` y ambigüedad) prima sobre la utilidad. Próximo paso: consulta formal a INMET sobre licencia de observaciones y acceso API/WIS2; no usar ZIP ni API en exportaciones hasta respuesta.

### `CAND-09` — CEMADEN Brasil — Plataforma de Entrega de Dados (PED)

- **Categoría:** meteorología / hidrología / alertas.
- **Origen / institución:** Centro Nacional de Monitoramento e Alertas de Desastres Naturais (CEMADEN/MCTI), Brasil.
- **Descripción breve:** red observacional brasileña de estaciones pluviométricas, hidrológicas, meteorológicas y geotécnicas; PED expone endpoints REST con token y panel de alertas.
- **Página web:** https://www.gov.br/cemaden/pt-br
- **API / documentación:** Swagger PED: https://sws.cemaden.gov.br/PED/api/ui/ ; JSON OpenAPI: https://sws.cemaden.gov.br/PED/api/ui/swagger.json
- **Contenido:** precipitación acumulada, niveles, datos ambientales y cadastrales de estaciones; alertas de riesgo hidrológico y movimientos de masa según panel/alertas.
- **Cobertura espacial / temporal:** Brasil; red nacional con estaciones en estados de la cuenca del Paraná; series recientes e históricas según solicitud/agendamiento.
- **Cadencia:** variable por estación/tipo; PED soporta acumulados recientes/históricos y datos agendados; no verificado por descarga.
- **Formato / autenticación:** REST JSON; Swagger muestra encabezado `token` en los endpoints; registro/autenticación necesarios; panel de alertas público separado.
- **Acceso:** API requiere registro gratuito/token (no creado); panel de alertas y sitio institucional públicos; no se probó token.
- **Medio de solicitud:** registro/autenticación en PED (API UI verificada: https://sws.cemaden.gov.br/PED/api/ui/); para dudas/condiciones, acceso a la información (LAI) del gov.br/CEMADEN.
- **Licencia / términos:** pie oficial: “Todo o conteúdo deste site está publicado sob a licença Creative Commons Atribuição-SemDerivações 3.0 Não Adaptada.” No se halló licencia de datos separada; PED exige citação da fonte segundo documentação de terceiros; confirmar oficialmente.
- **Atribución requerida:** “DATA FROM THE CEMADEN/MCTIC OBSERVATIONAL NETWORK” según documentação de terceiros; confirmar texto exacto.
- **Restricciones:** `CC BY-ND 3.0` puede impedir derivados si cubre datos; registro y token; límites de tasa no verificados oficialmente; no crear cuenta ni automatizar sin autorización.
- **Compatibilidad PAMPI (`Apache-2.0` + `CC-BY-4.0`):** requiere revisión legal; riesgo de incompatibilidad por `ND` y ambigüedad de licencia de datos.
- **Evidencia:** https://sws.cemaden.gov.br/PED/api/ui/ (`200`, `2026-12-31T00:42:10Z`, `sha256:c230a44dc064`); https://sws.cemaden.gov.br/PED/api/ui/swagger.json (`200`, `2026-12-31T00:49:51Z`, `sha256:f42594ca03e0`): 15 paths con parámetro `token`; https://www.gov.br/cemaden/pt-br (`200`, `2026-12-31T00:42:11Z`, `sha256:dc1afcece1fd`): pie CC BY-ND 3.0.
- **Estado:** **Pendiente de solicitud** (registro PED y aclaración de licencia; no usar hasta autorización).
- **Observaciones:** relevante para lluvia intensa/alertas en cuenca alta brasileña; el sitio `ND` y la falta de licencia de datos clara son bloqueantes. Próximo paso: LAI/consulta a CEMADEN sobre licencia de observaciones y condiciones PED; no crear cuenta en el spike.

### `CAND-10` — ONS Brasil — Dados Hidráulicos por Reservatório

- **Categoría:** hidrometría / embalses / operación energética.
- **Origen / institución:** Operador Nacional do Sistema Elétrico (ONS), Brasil.
- **Descripción breve:** portal de dados abertos del ONS con datos hidráulicos diarios y horarios de reservatórios brasileños (niveles, caudales afluentes/defluentes/vertidos, volume útil).
- **Página web:** https://dados.ons.org.br/dataset/dados-hidrologicos-res
- **API / documentación:** catálogo CKAN/ONS; descarga directa S3 `https://ons-aws-prod-opendata.s3.amazonaws.com/dataset/dados_hidrologicos_di/DADOS_HIDROLOGICOS_RES_2026.csv`; diccionario de datos PDF/JSON en el dataset; portal AWS Open Data.
- **Contenido:** nivel montante/jusante, volume útil, vazão afluente, turbinada, vertida, defluente, natural, incremental y outras grandezas por reservatório; cadastro de reservatórios.
- **Cobertura espacial / temporal:** Brasil, sistema interligado nacional (incluye reservatórios de la cuenca del Paraná/Paranapanema, aguas arriba de Itaipú); diario desde 2000 según documentación comunitaria; horario reciente.
- **Cadencia:** diaria (actualizaciones 9:15/14:15/17:00) y horaria (cada 15 min, no consistida) según página; portal AWS actualizado diariamente.
- **Formato / autenticación:** CSV, Parquet, XLSX; S3 directo; sin autenticación ni cuenta AWS.
- **Acceso:** público anónimo; descarga directa verificada con `Range` (`206`, 4 KiB) sin credenciales.
- **Medio de solicitud:** no aplica; contacto institucional ONS `relacionamento.agentes@ons.org.br` en metadatos del dataset.
- **Licencia / términos:** página y registro AWS: `Creative Commons Atribuição` / `CC-BY 4.0`; permite distribuir, modificar y adaptar con crédito al creador (ONS) e indicar cambios; datos “como estão”.
- **Atribución requerida:** “ONS” y mención de cambios; texto completo de licencia CC-BY 4.0.
- **Restricciones:** datos provisorios/consistencia recurrente; horario no consistido; verificar unidad/cero de referencia; no usar como nivel de río del Chaco, solo aguas arriba/embalses.
- **Compatibilidad PAMPI (`Apache-2.0` + `CC-BY-4.0`):** compatible (CC-BY 4.0).
- **Evidencia:** https://dados.ons.org.br/dataset/dados-hidrologicos-res (`200`, `2026-12-31T00:42:12Z`, `sha256:85bc1135aa7c`): “Licença Creative Commons Atribuição”; CSV directo (`206` a `Range 0-4095`, `2026-12-31T00:44:58Z`, `sha256:882e39909d15`) con encabezado `val_nivelmontante;val_vazaoafluente;val_vazaovertida;...`; https://registry.opendata.aws/ons-opendata-portal/ (`200`, `2026-12-31T00:54:21Z`, `sha256:81895c8e2846`; encabezados crudos en `/tmp/opencode/spike-09/raw/f10_ons_aws.headers`) cita `CC-BY 4.0` y acceso sin cuenta.
- **Estado:** **Lista blanca activa (propuesta)**.
- **Observaciones:** muy útil para dinámica de embalses aguas arriba y operación de Itaipú/Paraná; no reemplaza estaciones locales. Próximo paso: verificar zerodatum/equivalencia con cotas locales y cobertura de reservatórios de interés.

### `CAND-11` — CPTEC/INPE — Previsión de Tiempo XML

- **Motivo de rechazo:** licencia incompatible: prohíbe uso comercial y reproducción total/parcial sin autorización expresa del CPTEC/INPE.
- **Origen / institución:** Centro de Previsão de Tempo e Estudos Climáticos / Instituto Nacional de Pesquisas Espaciais (CPTEC/INPE), Brasil.
- **Página web:** https://servicos.cptec.inpe.br/XML/
- **Acceso / medio de solicitud:** XML público anónimo; autorización comercial/reproducción solo por contacto institucional CPTEC/INPE; no se envió solicitud.
- **API / documentación:** documentación y ejemplos en la misma página; ejemplo probado `https://servicos.cptec.inpe.br/XML/cidade/244/previsao.xml` (`200`, XML 221 B).
- **Contenido:** previsión de tiempo a 4/7 días, temperatura, tiempo, humedad, viento, precipitación según XML; modelos numéricos en FTP.
- **Cobertura espacial / temporal:** Brasil y localidades de interés; previsión de corto plazo; cobertura de modelos hasta Sudamérica/global según producto.
- **Cadencia:** actualizaciones periódicas del sitio/modelos; no documentada en detalle en la página consultada.
- **Formato / autenticación:** XML puro; HTTP/HTTPS sin autenticación.
- **Acceso:** público anónimo.
- **Medio de solicitud:** para autorización comercial/reproducción, contacto institucional CPTEC/INPE; no se envió solicitud.
- **Licencia / términos:** “Os produtos apresentados nesta página não podem ser usados para propósitos comerciais, copiados integral ou parcialmente para a reprodução em meios de divulgação, sem a expressa autorização do CPTEC/INPE. Os usuários deverão sempre mencionar a fonte… como CPTEC/INPE.”
- **Atribución requerida:** mencionar “CPTEC/INPE”.
- **Restricciones:** prohibido uso comercial y reproducción total/parcial sin autorización expresa; incompatible con redistribución abierta CC-BY-4.0; no usar en exportaciones.
- **Compatibilidad PAMPI (`Apache-2.0` + `CC-BY-4.0`):** incompatible sin autorización escrita.
- **Evidencia:** https://servicos.cptec.inpe.br/XML/ (`200`, `2026-12-31T00:42:14Z`, `sha256:e6acff56a667`): cláusula de termos de uso citada; ejemplo XML (`200`, `2026-12-31T00:42:15Z`, `sha256:5324d912f751`).
- **Estado:** **Lista negra (propuesta)** — licencia incompatible.
- **Condición de reevaluación:** autorización escrita de CPTEC/INPE que permita uso comercial, redistribución y obras derivadas bajo términos compatibles con `CC-BY-4.0`, o publicación oficial de datos bajo licencia abierta.

### `CAND-12` — DMH Paraguay — Nivel del Río

- **Categoría:** hidrometría / meteorología.
- **Origen / institución:** Dirección de Meteorología e Hidrología (DMH), Dinac, Paraguay.
- **Descripción breve:** páginas públicas de niveles de ríos en estaciones convencionales y automáticas, con variación diaria, extremos históricos y enlaces a históricos por estación; informes y datos sistemáticos se solicitan con arancel.
- **Página web:** https://www.meteorologia.gov.py/nivel-rio/indexconvencional.php
- **API / documentación:** sin API pública documentada; páginas HTML y formularios; página de servicio público https://www.meteorologia.gov.py/servicio-publico
- **Contenido:** nivel del día, variación diaria, mínimos/máximos históricos por estación; estaciones en ríos Paraguay, Paraná, Pilcomayo, Tebicuary, Negro y estaciones brasileñas; algunas estaciones automáticas.
- **Cobertura espacial / temporal:** Paraguay y cuenca del Plata; estaciones del río Paraguay/Paraná aguas arriba de la cuenca piloto; serie histórica por estación; datos actuales diarios.
- **Cadencia:** actualización diaria (según tabla de fechas); informes/anuarios según publicación.
- **Formato / autenticación:** HTML; sin autenticación para tablas públicas; históricos/informes en PDF/impresos previa solicitud y pago.
- **Acceso:** público anónimo para niveles actuales; series históricas/informes mediante solicitud formal con arancel.
- **Medio de solicitud:** formulario/modelo de nota y correos `servicios.meteorologicos@meteorologia.gov.py`, `director@meteorologia.gov.py`; dirección física y teléfonos publicados en https://www.meteorologia.gov.py/servicio-publico
- **Licencia / términos:** no se encontró licencia abierta explícita; página de servicio público indica tasas/tarifas por Decreto N° 8.701/2012 y atención previa comprobación de pago.
- **Atribución requerida:** por confirmar; prever “DMH / DINAC Paraguay”.
- **Restricciones:** datos públicos actuales sin licencia clara; informes históricos pagos; no usar en exportación/redistribución sin autorización; respetar aranceles.
- **Compatibilidad PAMPI (`Apache-2.0` + `CC-BY-4.0`):** requiere revisión legal; licencia no verificada.
- **Evidencia:** https://www.meteorologia.gov.py/nivel-rio/indexconvencional.php (`200`, `2026-12-31T00:42:15Z`, `sha256:9700787b96ce`): tabla “ESTACIONES CONVENCIONALES… NIVEL DEL DÍA… VARIACIÓN DIARIA”; https://www.meteorologia.gov.py/servicio-publico/ (`200`, `2026-12-31T00:42:16Z`, `sha256:d655d42c41d7`): “Tasas y tarifas vigentes… Decreto nº 8.701/2012” y correos de contacto.
- **Estado:** **Pendiente de solicitud** (licencia y acceso sistemático a series históricas).
- **Observaciones:** clave para estaciones del río Paraguay y afluentes aguas arriba; tablas actuales útiles para seguimiento manual, pero PAMPI requiere autorización/licencia para ingesta automatizada y exportación. Próximo paso: solicitar condiciones de uso/reutilización y presupuesto de series si aplica.

### `CAND-13` — SIAGUAPY / MADES Paraguay — Monitoreo de cuencas y alertas

- **Categoría:** hidrometría / alertas / inventario hídrico.
- **Origen / institución:** Ministerio del Ambiente y Desarrollo Sostenible (MADES), Paraguay; Sistema Nacional para la Gestión Sostenible del Agua (SIAGUAPY).
- **Descripción breve:** plataforma pública con estaciones convencionales y automáticas, niveles, historial por estación, alertas hidrológicas, inventario de agua y análisis de datos.
- **Página web:** https://siaguapy.mades.gov.py/monitoreo-cuencas-y-acuiferos?tipo=convencional
- **API / documentación:** sin API pública documentada; páginas HTML con historial por estación (`/historico-datos/{id}/{nombre}`), alertas hidrológicas y descargas de inventario.
- **Contenido:** niveles de ríos (Paraguay, Paraná, Pilcomayo, Tebicuary, Negro), estado de alerta (Normal/Desastre), historial; inventario hídrico en shapefiles; estaciones convencionales/automáticas.
- **Cobertura espacial / temporal:** Paraguay y estaciones fronterizas/brasileñas; series históricas por estación; actualización diaria/sincronización horaria del panel.
- **Cadencia:** diaria para niveles/alertas; panel de análisis se sincroniza cada hora; inventario estático/versionado.
- **Formato / autenticación:** HTML y descargas shapefile/ZIP; sin autenticación.
- **Acceso:** público anónimo.
- **Medio de solicitud:** Portal Unificado de Acceso a la Información Pública del Paraguay: https://informacionpublica.paraguay.gov.py/ (`200`, `2026-12-31T01:08:47Z`, `sha256:e78a1e459cd8`): “Portal Unificado de Acceso a la Información Pública”; página institucional MADES de Transparencia y Anticorrupción: https://www.mades.gov.py/direccion-de-transparencia-y-anticorrupcion/ (`200`, `2026-12-31T01:08:55Z`, `sha256:39fd4893fdf0`). No se creó cuenta ni se envió solicitud.
- **Licencia / términos:** **no verificable en esta corrida.** La URL oficial de licencias responde `200`, pero `f13_siaguapy_lic` es una SPA sin texto de licencia (raw `3.400 B`; JSON registra `1.548 B` transferidos comprimidos; mismo SHA-256 `8df99e9984fa`); no se pudo confirmar el marco legal aplicable ni permisos comerciales/derivados. No se asume ni se presenta un permiso verificado.
- **Atribución requerida:** por confirmar con MADES; no asumir condiciones de cita/no endoso hasta obtener licencia oficial.
- **Restricciones:** permisos comerciales y de obras derivadas no verificados; no usar, fusionar ni exportar hasta confirmación escrita; no asumir licencia abierta; no hay API formal.
- **Compatibilidad PAMPI (`Apache-2.0` + `CC-BY-4.0`):** **requiere revisión legal / no verificable**; no afirmar compatibilidad hasta confirmar licencia.
- **Evidencia:** https://siaguapy.mades.gov.py/monitoreo-cuencas-y-acuiferos?tipo=convencional (`200`, `2026-12-31T00:42:17Z`, `sha256:001ab08f0a7a`): “Estaciones Convencionales de Monitoreo… historial completo de la estación”; https://www.paraguay.gov.py/datos-abiertos/licencias (`200`, `2026-12-31T00:42:17Z`, `sha256:8df99e9984fa`; SPA sin texto de licencia; raw `3.400 B`, `1.548 B` transferidos comprimidos, mismo hash); evidencia cruda en `/tmp/opencode/spike-09/raw/f13_siaguapy_lic.body`.
- **Estado:** **Pendiente de solicitud** (confirmar licencia oficial y permisos con MADES; degradada desde blanca condicional).
- **Observaciones:** fuente muy relevante para aguas arriba del Paraguay/Pilcomayo y alertas; sin API documentada, integrar por HTML requiere parser robusto y caché. La licencia no es verificable en scratch, por lo que permanece pendiente; próximo paso: solicitud a MADES y captura/render de la licencia oficial antes de auditoría/merge.

### `CAND-14` — SENAMHI Bolivia — Niveles y datos hidrometeorológicos

- **Categoría:** hidrometría / meteorología.
- **Origen / institución:** Servicio Nacional de Meteorología e Hidrología (SENAMHI), Estado Plurinacional de Bolivia.
- **Descripción breve:** publica reportes diarios de niveles de ríos en PDF y dispone de una base histórica de caudales/niveles y variables meteorológicas mediante solicitud física, proforma y compra.
- **Página web:** https://senamhi.gob.bo/hidrologia/rhidrologico
- **API / documentación:** portal SIApAD (no probado en esta ventana); guía de solicitud en https://senamhi.gob.bo/contacto
- **Contenido:** niveles de ríos, caudales, precipitación, temperatura, viento, humedad, evaporación; reportes de niveles PDF; bases históricas por cuenca.
- **Cobertura espacial / temporal:** Bolivia; cuencas del Plata, Altiplánica y Amazónica según documentación; relevancia para Pilcomayo/Bermejo aguas arriba; profundidad histórica sujeta a consulta (no verificada por descarga).
- **Cadencia:** reportes de niveles diarios; datos históricos por solicitud; no hay descarga masiva en línea.
- **Formato / autenticación:** PDF/HTML para reportes; datos históricos en archivos (xls/txt/csv según trámite; confirmar); sin autenticación web; solicitud presencial.
- **Acceso:** reportes PDF públicos; datos históricos requieren carta presencial, proforma/pago; no se enviaron solicitudes.
- **Medio de solicitud:** carta física en ventanilla según https://senamhi.gob.bo/contacto ; formularios `InformacionCertificadaa.docx`, `ProformaDeDatosHistoricoss.docx`, `CompraDatosHistoricoss.docx`; correo de contacto institucional si se indica en el sitio.
- **Licencia / términos:** no se encontró licencia abierta explícita; página de solicitud describe modalidades y compra de datos históricos; no asumir redistribución.
- **Atribución requerida:** por confirmar; prever “SENAMHI Bolivia”.
- **Restricciones:** acceso histórico presencial y potencialmente pago; sin licencia abierta; no usar en exportación sin autorización; reportes PDF no estructurados.
- **Compatibilidad PAMPI (`Apache-2.0` + `CC-BY-4.0`):** requiere revisión legal; pendiente de autorización.
- **Evidencia:** https://senamhi.gob.bo/hidrologia/rhidrologico (`200`, `2026-12-31T00:42:21Z`, `sha256:148b96ce9be3`): reportes `REPORTE_DE_NIVELES_..._SENAMHI.pdf`; https://senamhi.gob.bo/contacto (`200`, `2026-12-31T00:42:23Z`, `sha256:5b6f54056b23`): “Toda solicitud debe ser de manera física y presencial…”; modalidades “PROFORMA DE DATOS HISTÓRICO” y “COMPRA DE DATOS HISTÓRICOS”.
- **Estado:** **Pendiente de solicitud** (autorización/licencia y acceso a series).
- **Observaciones:** relevante para el sistema Pilcomayo/Bermejo; el acceso presencial y el pago complican la austeridad operativa (`RNF-03`) y la reproducibilidad comunitaria (`RD-04`). Próximo paso: consultar si existen convenios/API para investigación y licencia de redistribución.

### `CAND-15` — EBY — Entidad Binacional Yacyretá

- **Categoría:** hidrometría / embalse / alerta.
- **Origen / institución:** Entidad Binacional Yacyretá (EBY), Argentina/Paraguay.
- **Descripción breve:** publica informes diarios de nivel del embalse, caudales afluentes/vertidos, niveles aguas abajo (Ituzaingó/Ayolas) y alertas hidrológicas.
- **Página web:** https://www.eby.gov.py/category/nivelembalse
- **API / documentación:** sin API pública documentada; informes HTML/PDF en WordPress y redes
- **Contenido:** nivel del embalse (mSNM), caudal afluente diario y pronosticado, vertederos, altura en puertos Ituzaingó/Ayolas, alertas y tendencias; serie histórica de caudales medios mensuales citada desde 1971–2025 en alertas.
- **Cobertura espacial / temporal:** río Paraná en Yacyretá (aguas arriba de la cuenca piloto, límite Paraguay-Argentina); informes diarios; alertas hidrológicas periódicas.
- **Cadencia:** informes diarios (resumen ejecutivo) y alertas según evento; no hay serie descargable continua.
- **Formato / autenticación:** HTML/PDF/gráficos; sin autenticación.
- **Acceso:** público anónimo para informes; no se probó descarga de anexos.
- **Medio de solicitud:** Oficina de Acceso a la Información Pública (OAIP) EBY: https://www.eby.gov.py/oficina-de-acceso-a-la-informacion-publica-eby (verificada); no se envió solicitud.
- **Licencia / términos:** no se encontró licencia explícita de reutilización; contenido del sitio sin términos abiertos identificados.
- **Atribución requerida:** por confirmar; prever “Entidad Binacional Yacyretá (EBY)”.
- **Restricciones:** licencia no verificada; datos en HTML/PDF no estructurados; OAIP puede requerir identificación; no usar en exportación hasta autorización.
- **Compatibilidad PAMPI (`Apache-2.0` + `CC-BY-4.0`):** requiere revisión legal.
- **Evidencia:** https://www.eby.gov.py/category/nivelembalse/ (`200`, `2026-12-31T00:42:25Z`, `sha256:796fc33ff0bd`): “Nivel del Embalse… Informe Situación Operativa Embalse… Niveles y Caudales”; https://www.eby.gov.py/oficina-de-acceso-a-la-informacion-publica-eby/ (`200`, `2026-12-31T00:42:27Z`, `sha256:6559d4f488bf`): “Oficina de Acceso a la Información Pública – EBY… Contactos”.
- **Estado:** **Pendiente de solicitud** (licencia y acceso estructurado a series).
- **Observaciones:** alta utilidad hidrológica para el tramo aguas arriba inmediato de la cuenca piloto (Yacyretá-Ituzaingó). Próximo paso: pedir por OAIP/correo serie histórica de niveles/caudales y términos de reutilización; si no hay licencia abierta, usar solo como referencia interna/no exportable.

### `CAND-16` — Itaipú Binacional — Hidrología y estaciones

- **Categoría:** hidrometría / embalse / pronóstico.
- **Origen / institución:** Itaipú Binacional (Brasil/Paraguay).
- **Descripción breve:** monitoreo hidrológico de la cuenca del Paraná con boletín hidrológico diario, estaciones hidrometeorológicas, vazões diarias y pronóstico de afluencias.
- **Página web:** https://www.itaipu.gov.py/energia/embalse/hidrologia
- **API / documentación:** sin API pública documentada; boletín PDF/HTML y página de estaciones con vazões diarias https://www.itaipu.gov.br/energia/reservatorio/hidrologia/estacoes ; solicitud de datos técnicos por formulario PDF/Ouvidoria.
- **Contenido:** monitoreo de precipitación y niveles en la cuenca del Paraná, caudal afluente, pronóstico de afluencias y niveles aguas abajo; cerca de 40 estaciones automáticas (STH).
- **Cobertura espacial / temporal:** Cuenca del Paraná Brasil/Paraguay; estaciones en seis estados brasileños y área de influencia de Itaipú; relevante para aguas arriba del Paraná; boletín diario.
- **Cadencia:** boletín diario; telemetría hidrometeorológica continua interna; vazões diarias publicadas.
- **Formato / autenticación:** HTML/PDF (boletín, SharePoint enlazado); sin autenticación para páginas públicas.
- **Acceso:** público anónimo para boletín y páginas de hidrología; datos técnicos sistemáticos mediante solicitud/registro de formulario.
- **Medio de solicitud:** Ouvidoria Itaipú: https://www.itaipu.gov.br/contatos/ouvidoria ; formulario “Requisição de Dados Técnicos” (PDF) y correo `ouvidoriageral@itaipu.gov.br`; no se envió solicitud.
- **Licencia / términos:** no se encontró licencia abierta explícita; la página y el boletín no declaran licencia de reutilización.
- **Atribución requerida:** por confirmar; prever “Itaipú Binacional”.
- **Restricciones:** licencia no verificada; boletín PDF/HTML no es serie de datos; formulario requiere datos; no asumir redistribución; enlaces SharePoint pueden ser inestables.
- **Compatibilidad PAMPI (`Apache-2.0` + `CC-BY-4.0`):** requiere revisión legal.
- **Evidencia:** https://www.itaipu.gov.py/energia/embalse/hidrologia (`200`, `2026-12-31T00:42:27Z`, `sha256:024fb1d81b91`): “cerca de 40 estações automáticas… Sistema de Telemetría Hidrometeorológica (STH)”; https://www.itaipu.gov.br/energia/reservatorio/hidrologia/estacoes (`200`, `2026-12-31T00:42:31Z`, `sha256:3db803f0c31a`): “vazões diárias das estações”; https://www.itaipu.gov.br/contatos/ouvidoria (`200`, `2026-12-31T00:44:58Z`, `sha256:9b2904845681`): “Requisição de Dados Técnicos… formulário”.
- **Estado:** **Pendiente de solicitud** (licencia y serie estructurada por convenio).
- **Observaciones:** fuente clave para el régimen de crecidas del alto Paraná y embalse de Itaipú; baja frecuencia de publicación estructurada y licencia incierta. Próximo paso: solicitar por Ouvidoria acceso a series y términos; evaluar utilidad como pronóstico externo (`RF-02`/`RF-09`).

### `CAND-17` — Comisión Trinacional para el Desarrollo de la Cuenca del Río Pilcomayo

- **Categoría:** hidrometría / meteorología / sedimentos.
- **Origen / institución:** Comisión Trinacional para el Desarrollo de la Cuenca del Río Pilcomayo (CTN), Argentina/Bolivia/Paraguay.
- **Descripción breve:** portal trinacional con información hidrometeorológica, estaciones hidrométricas y descargas de datos de la cuenca del Pilcomayo; la sección de descarga exige registro/login.
- **Página web:** https://www.pilcomayo.net/informaciondisponible
- **API / documentación:** sin API pública documentada; páginas de estaciones y hidrología; descargas en `https://www.pilcomayo.net/hidrometeorologia/descargas` requieren iniciar sesión/registrarse.
- **Contenido:** precipitación, temperatura, evaporación, alturas hidrométricas, aforos y sedimentos; estaciones hidrométricas de Bolivia, Argentina y Paraguay (p. ej. Misión La Paz, Villa Montes, Tarapaya).
- **Cobertura espacial / temporal:** Cuenca del Pilcomayo (Argentina, Bolivia, Paraguay), afluente del Paraguay aguas arriba de la cuenca piloto; estaciones con registros desde 2012/2013 según listado público y series de SMN/SSRH desde 1951 según “Información disponible”.
- **Cadencia:** diaria en la mayoría de estaciones; lectura de escala más frecuente/horaria en picos de crecida según información disponible; reportes según publicación.
- **Formato / autenticación:** HTML/PDF; descargas requieren usuario/contraseña; no se creó cuenta.
- **Acceso:** páginas informativas/estaciones públicas; descarga de datos con registro/login; no se verificó contenido descargable.
- **Medio de solicitud:** registro/login enlazado desde https://www.pilcomayo.net/hidrometeorologia/descargas ; contacto Dirección Ejecutiva `dectn@pilcomayo.net` (verificado en página oficial), teléfono publicado.
- **Licencia / términos:** no se encontró licencia abierta explícita; página de descargas indica “Cualquier utilización de los datos originales es responsabilidad del usuario” y requiere login.
- **Atribución requerida:** por confirmar; prever “Comisión Trinacional para el Desarrollo de la Cuenca del Río Pilcomayo / fuentes SMN, SSRH, SENAMHI, DINAC”.
- **Restricciones:** registro/login obligatorio; licencia no explícita; datos originales de múltiples organismos; no crear cuenta ni scrapear; no usar en exportación hasta autorización.
- **Compatibilidad PAMPI (`Apache-2.0` + `CC-BY-4.0`):** requiere revisión legal.
- **Evidencia:** https://www.pilcomayo.net/index.php?id_sysport01=4 (`200`, `2026-12-31T00:45:01Z`, `sha256:ee25769b1bb0`): descripción de hidrología y red; https://www.pilcomayo.net/informaciondisponible (`200`, `2026-12-31T00:45:01Z`, `sha256:477559eb69da`): “Información disponible”; https://www.pilcomayo.net/hidrometeorologia/descargas (`200`, `2026-12-31T00:49:48Z`, `sha256:6552af7a207b`): “Para tener acceso a los datos de esta sección y sus reportes, deben iniciar sesión o registrarse”; https://www.pilcomayo.net/estaciones/hidrometricas (`200`, `2026-12-31T00:42:35Z`, `sha256:abbdcd65dfb8`): listado de estaciones 2012–2026.
- **Estado:** **Pendiente de solicitud** (registro y confirmación de licencia).
- **Observaciones:** relevante para el aporte del Pilcomayo al río Paraguay y para eventos de crecida en la cuenca baja; el valor operativo depende de obtener acceso a series y permiso. Próximo paso: consultar a CTN por condiciones de uso y API/series sin registro manual; no crear cuenta en el spike.

### `CAND-18` — INUMET Uruguay — Catálogo de Datos Abiertos

- **Categoría:** meteorología / observaciones.
- **Origen / institución:** Instituto Uruguayo de Meteorología (INUMET), Uruguay.
- **Descripción breve:** catálogo nacional de datos abiertos con observaciones horarias de estaciones automáticas (temperatura, humedad, presión, precipitación, viento, insolación), más servicios de solicitud de información meteorológica.
- **Página web:** https://catalogodatos.gub.uy/organization/inumet
- **API / documentación:** catálogo CKAN con API estándar y metadatos JSON-LD; ejemplo dataset: https://catalogodatos.gub.uy/dataset/inumet-observaciones-meteorologicas-temperatura-del-aire-en-el-uruguay ; API CKAN `https://catalogodatos.gub.uy/api/3/action/package_show?id=inumet-observaciones-meteorologicas-temperatura-del-aire-en-el-uruguay`
- **Contenido:** temperatura del aire, humedad relativa, presión, precipitación puntual, viento, insolación; observaciones horarias de estaciones automáticas seleccionadas; metadatos y series.
- **Cobertura espacial / temporal:** Uruguay; estaciones automáticas seleccionadas (no toda la red); datos horarios con actualización diaria según catálogo; profundidad histórica no verificada en esta ventana.
- **Cadencia:** horaria; actualización del dataset diaria según catálogo.
- **Formato / autenticación:** CSV, XML, XLSX y metadatos JSON; descarga anónima; sin API key para archivos.
- **Acceso:** público anónimo; archivos directos desde CKAN.
- **Medio de solicitud:** no aplica para datos abiertos; para datos no publicados, solicitud de información meteorológica mediante los trámites en línea del Estado (según el sitio INUMET; no se envió solicitud).
- **Licencia / términos:** “Licencia de DAG de Uruguay” (`Licencia de Datos Abiertos – Uruguay v0.1`), permite uso comercial y no comercial, reproducción, adaptación y fusión con atribución al proveedor, referencia a la licencia y al conjunto de datos; indicar cambios.
- **Atribución requerida:** proveedor INUMET, “Licencia de Datos Abiertos – Uruguay”, título/URL del conjunto, fecha/versión y cambios.
- **Restricciones:** cobertura limitada a estaciones/variables publicadas; datos horarios de estaciones automáticas; no confundir con red completa; citar correctamente.
- **Compatibilidad PAMPI (`Apache-2.0` + `CC-BY-4.0`):** compatible con condiciones (atribución y referencia a licencia DAG).
- **Evidencia:** https://catalogodatos.gub.uy/dataset/inumet-observaciones-meteorologicas-temperatura-del-aire-en-el-uruguay (`200`, `2026-12-31T00:42:38Z`, `sha256:168e861a3ca1`): recursos CSV/XML/XLSX y “Licencia de DAG de Uruguay”; CKAN `package_show` (`200`, `2026-12-31T00:46:13Z`, `sha256:62bb86c2923a`): licencia y 8 recursos; https://catalogodatos.gub.uy/organization/inumet (`200`, `2026-12-31T00:42:37Z`, `sha256:295005be65ca`).
- **Estado:** **Lista blanca condicional (propuesta)**.
- **Observaciones:** útil para lluvia/temperatura en cuenca del Uruguay y como comparación regional; cobertura de estaciones seleccionadas puede ser insuficiente para la cuenca piloto chaqueña. Verificar en el catálogo los datasets de precipitación y viento y su cobertura temporal exacta.

### `CAND-19` — DINAGUA Uruguay — Observatorio Hidrológico Nacional

- **Categoría:** hidrometría / datos abiertos.
- **Origen / institución:** Dirección Nacional de Aguas (DINAGUA), Ministerio de Ambiente, Uruguay.
- **Descripción breve:** observatorio hidrológico de libre acceso con estaciones hidrométricas, niveles, precipitaciones, cuencas y aprovechamientos; catálogo CKAN con mediciones históricas de nivel 2017–2019 y servicios geográficos.
- **Página web:** https://www.gub.uy/ministerio-ambiente/tramites-y-servicios/servicios/observatorio-hidrologico-nacional
- **API / documentación:** CKAN `https://catalogodatos.gub.uy/api/3/action/package_search?q=DINAGUA`; visualizador enlazado `https://ambiente.gub.uy/dinagua-obh/planificacion/idu`; WFS reportado por terceros no verificado (`timeout` en esta ventana).
- **Contenido:** niveles y precipitaciones de estaciones hidrométricas, caudales, cuencas, cursos de agua, embalses y aprovechamientos; históricos de nivel 2017/2018/2019 en CKAN; indicadores del observatorio.
- **Cobertura espacial / temporal:** Uruguay; histórico abierto 2017–2019; observatorio web con datos actuales; cuenca del Uruguay (relevante para margen oriental de la Cuenca del Plata, no para la cuenca piloto chaqueña).
- **Cadencia:** históricos publicados (2017–2019, actualización 2022); observatorio web actualización según red; WFS/observatorio no respondió en la ventana.
- **Formato / autenticación:** CKAN CSV/ZIP/shapefile; WMS/WFS/visor; sin autenticación en página oficial/CKAN.
- **Acceso:** página oficial y CKAN públicos anónimos; visualizador/WFS con timeout desde el entorno de prueba.
- **Medio de solicitud:** contacto institucional DINAGUA/Ministerio de Ambiente; trámite de acceso a información si se requieren series actuales o API; no se envió solicitud.
- **Licencia / términos:** datasets CKAN bajo “Licencia de DAG de Uruguay” (abierta, uso comercial/no comercial, atribución); página oficial declara “plataforma de información hidrológica, de libre acceso”.
- **Atribución requerida:** DINAGUA/Ministerio de Ambiente, “Licencia de Datos Abiertos – Uruguay”, conjunto de datos y cambios.
- **Restricciones:** históricos abiertos desactualizados; acceso actual programático no verificado; no asumir cobertura nacional completa; verificar datum/cero de referencia.
- **Compatibilidad PAMPI (`Apache-2.0` + `CC-BY-4.0`):** compatible con condiciones para CKAN; requiere confirmación para datos actuales.
- **Evidencia:** https://www.gub.uy/ministerio-ambiente/tramites-y-servicios/servicios/observatorio-hidrologico-nacional (`200`, `2026-12-31T00:42:39Z`, `sha256:c4c8c937a335`): “plataforma de información hidrológica, de libre acceso…”; CKAN package_search (`200`, `2026-12-31T00:45:32Z`, `sha256:58f6c1418b8a`): 4 datasets, “Licencia de DAG de Uruguay”; visualizador (`000`, timeout, `2026-12-31T00:46:02Z`); WFS (`000`, timeout, `2026-12-31T00:42:59Z`).
- **Estado:** **Lista blanca condicional (propuesta)** (datos históricos abiertos; acceso actual pendiente de verificación).
- **Observaciones:** valor limitado para la cuenca piloto chaqueña, alto para cobertura Uruguay/Cuenca del Plata. Revisar si hay API/visor accesible desde red de PAMPI y si la licencia DAG cubre datos actuales; no usar históricos 2017–2019 como operativos.

### `CAND-20` — GRDC — Global Runoff Data Centre

- **Motivo de rechazo:** licencia incompatible/restricción de redistribución y uso comercial sin autorización previa; acceso no anónimo y sujeto a aprobación identificada.
- **Origen / institución:** Global Runoff Data Centre (GRDC), Federal Institute of Hydrology (BfG), Alemania / WMO.
- **Página web:** https://grdc.bafg.de/data/data_portal
- **Acceso / medio de solicitud:** no anónimo directo; solicitud identificada mediante formulario del GRDC Data Portal y aprobación; enlace de descarga por correo en hasta 24 h; no se envió solicitud.
- **API / documentación:** portal https://portal.grdc.bafg.de/ ; guía de descarga https://grdc.bafg.de/data/data_portal_guide/ ; política https://grdc.bafg.de/about/data_policy/index.html
- **Contenido:** caudales diarios/mensuales, metadatos de estaciones, límites de cuenca; datos de servicios hidrológicos nacionales.
- **Cobertura espacial / temporal:** global, incluye estaciones de Sudamérica; cobertura histórica variable según país/estación; solicitudes por estación/región.
- **Cadencia:** variable/irregular según proveedor; descarga por solicitud con enlace temporal.
- **Formato / autenticación:** CSV/ZIP/formatos de exportación del portal; requiere formulario de solicitud con datos de contacto y aprobación; enlace por correo en hasta 24 h.
- **Acceso:** no anónimo directo; solicitud identificada; descarga sujeta a términos de uso y aprobación.
- **Medio de solicitud:** formulario del GRDC Data Portal (previo registro/contacto) y guía; no se envió solicitud.
- **Licencia / términos:** política general: uso no comercial y prohibición de redistribución sin autorización previa; algunos países/proveedores pueden tener licencias propias más amplias, a verificar caso por caso. No se puede asumir `CC-BY-4.0`.
- **Atribución requerida:** “The Global Runoff Data Centre, 56068 Koblenz, Germany” (según términos); verificar condiciones aplicables.
- **Restricciones:** no comercial; no redistribución; solicitud identificada; no usar en PAMPI para exportar/redistribuir sin autorización escrita; puede servir solo como referencia interna si se obtiene permiso.
- **Compatibilidad PAMPI (`Apache-2.0` + `CC-BY-4.0`):** incompatible con la política general; reevaluable si el proveedor aplica una licencia explícita que permita redistribución/uso comercial.
- **Evidencia:** https://grdc.bafg.de/data/data_portal (`200`, `2026-12-31T00:43:01Z`, `sha256:6a5ade0b2ec1`); https://grdc.bafg.de/about/data_policy/index.html (`200`, `2026-12-31T00:43:02Z`, `sha256:ca2f401ade0e`): “restricts use to non-commercial purposes and prohibits redistribution without prior authorisation”; guía (`200`, `2026-12-31T00:49:47Z`, `sha256:e43ce7bb75e4`): “download is only allowed for non-commercial use… provide contact information… download link… within 24 hours”.
- **Estado:** **Propuesta lista negra** — licencia incompatible/restricción de redistribución y uso comercial.
- **Condición de reevaluación:** que la licencia específica del proveedor/país para las estaciones de la Cuenca del Plata permita explícitamente uso comercial y redistribución bajo términos compatibles con PAMPI, o autorización escrita del GRDC/proveedor.

### `CAND-21` — GEOGLOWS v2 — Pronóstico global de caudal

- **Categoría:** pronóstico hidrológico / caudal.
- **Origen / institución:** GEOGLOWS / ECMWF, con datasets en AWS Open Data; mantenido por Aquaveo/colaboradores.
- **Descripción breve:** servicio global de pronóstico de caudal diario a 15 días y simulación retrospectiva, accesible por REST (CSV/JSON) y AWS S3 sin cuenta.
- **Página web:** https://geoglows.ecmwf.int/license
- **API / documentación:** documentación https://geoglows.ecmwf.int/documentation ; API v2 (fechas verificadas en `https://geoglows.ecmwf.int/api/v2/dates`) ; AWS Open Data https://registry.opendata.aws/geoglows-v2/
- **Contenido:** caudal promedio diario, estadísticas de pronóstico, ensamble, récords y retrospectiva; IDs de río (LINKNO/COMID) para consulta por punto.
- **Cobertura espacial / temporal:** global; pronóstico diario a 15 días; retrospectiva histórica; resolución de red hidrográfica TDX-Hydro/GEOGLOWS.
- **Cadencia:** pronósticos diarios; actualización de datos según AWS/ECMWF; retrospectiva estática/actualizada.
- **Formato / autenticación:** REST CSV/JSON; AWS S3/Zarr/CSV; sin API key ni cuenta AWS; sin autenticación.
- **Acceso:** público anónimo; API de fechas probada (`200`, CSV 699 B); no se descargó una serie completa.
- **Medio de solicitud:** no aplica; contacto comunitario GEOGLOWS (canal no verificado en esta corrida).
- **Licencia / términos:** datos bajo `Creative Commons CC BY 4.0` (página de licencia); software BSD-3-Clause según misma página; AWS registry declara `CC BY 4.0`.
- **Atribución requerida:** citar GEOGLOWS ECMWF Streamflow Service y publicación Hales et al. (DOI `10.1111/jfr3.12859`) según página/AWS; indicar fecha de acceso.
- **Restricciones:** modelo global, no sustituye observación local; requiere IDs de río; verificar sesgo/calibración local; respetar atribución.
- **Compatibilidad PAMPI (`Apache-2.0` + `CC-BY-4.0`):** compatible.
- **Evidencia:** https://geoglows.ecmwf.int/license (`200`, `2026-12-31T00:43:04Z`, `sha256:f61e1d2f5b57`): “Data License… CC BY 4.0”; https://registry.opendata.aws/geoglows-v2/ (`200`, `2026-12-31T00:43:05Z`, `sha256:550a7ed0efb7`): “No AWS account required… CC BY 4.0”; API `https://geoglows.ecmwf.int/api/v2/dates` (`200`, `2026-12-31T00:46:03Z`, `sha256:5018361b4c26`): lista de fechas `2026123000…`.
- **Estado:** **Lista blanca activa (propuesta)**.
- **Observaciones:** alternativa/complemento modular a Open-Meteo Flood/GloFAS (`DP-003`) con licencia más limpia y acceso directo; útil para `RF-02`/`RF-09` y reemplazo de proveedor único (`RD-02`). Próximo paso: evaluar IDs de río para la cuenca piloto y validar contra INA/observaciones antes de Fase 1.

### `CAND-23` — Copernicus GFM — Global Flood Monitoring

- **Categoría:** evidencia espacial / inundación / SAR.
- **Origen / institución:** Copernicus Emergency Management Service (CEMS) / Expert Flood Monitoring Alliance / EODC / JRC.
- **Descripción breve:** monitoreo global de inundaciones a partir de Sentinel-1 SAR, con productos rápidos, portal, WMS-T, STAC y API REST que requiere token.
- **Página web:** https://portal.gfm.eodc.eu/
- **API / documentación:** wiki de acceso https://extwiki.eodc.eu/GFM/PUM/DataAccess/WebApp ; STAC https://stac.eodc.eu/api/v1 ; API https://api.gfm.eodc.eu/v2/ y OpenAPI https://api.gfm.eodc.eu/v2/swagger.json
- **Contenido:** extensión de agua/inundación observada, mapas de consenso, referencia de agua, métricas y capas derivadas Sentinel-1; GeoTIFF/COG/GeoJSON según producto.
- **Cobertura espacial / temporal:** global, procesamiento de adquisiciones Sentinel-1 IW GRDH; cobertura temporal según pasadas del satélite y archivo; no es óptico ni continuo diario.
- **Cadencia:** por adquisición Sentinel-1; actualizaciones NRT según pasada; archivo histórico.
- **Formato / autenticación:** portal/STAC/API REST; Swagger muestra encabezado `Authorization` en endpoints; token temporal de 5 h obtenido en perfil del portal; registro gratuito.
- **Acceso:** portal/STAC públicos (STAC `200`); API operativa requiere registro/token; no se creó cuenta ni se usó token.
- **Medio de solicitud:** registro gratuito en https://portal.gfm.eodc.eu/ ; usuarios GloFAS/EFAS pueden usar sus cuentas; no se registró.
- **Licencia / términos:** CEMS/Copernicus; productos GFM disponibles gratuitamente con atribución/citación; confirmar términos CEMS aplicables y restricciones de productos derivados.
- **Atribución requerida:** citar Copernicus EMS/GFM y seguir guía CEMS; verificar texto exacto en el portal.
- **Restricciones:** registro/token; cobertura condicionada a Sentinel-1; no usar API sin autorización; revisar calidad en zonas urbanas/defensas; no confundir con verdad terreno.
- **Compatibilidad PAMPI (`Apache-2.0` + `CC-BY-4.0`):** compatible con condiciones (CEMS/citación), pendiente de confirmación legal y registro.
- **Evidencia:** https://extwiki.eodc.eu/GFM/PUM/DataAccess/WebApp (`200`, `2026-12-31T00:43:12Z`, `sha256:2f089ce9a887`): “Registered users… Other users are required to select Register…” y “tokens… valid for the next 5 hours”; Swagger (`200`, `2026-12-31T00:49:46Z`, `sha256:f50206c2cf74`): 71 paths con encabezado `Authorization`; STAC (`200`, `2026-12-31T00:43:13Z`, `sha256:c8f492a51071`); servicios (`200`, `2026-12-31T00:49:44Z`, `sha256:adb568437ef0`).
- **Estado:** **Pendiente de solicitud** (registro gratuito/token y confirmación de términos).
- **Observaciones:** muy relevante para `DP-015`/manchas SAR y `RF-14`; reemplaza o complementa DFO/CONAE. Próximo paso: evaluar registro institucional y términos; mientras tanto usar STAC/WMS público solo si no requiere token y está permitido.

### `CAND-24` — JRC Global Surface Water

- **Categoría:** hidrografía / línea base de agua superficial.
- **Origen / institución:** European Commission Joint Research Centre (JRC) / Google.
- **Descripción breve:** mapa global de ocurrencia, estacionalidad, cambio y recurrencia de agua superficial (1984–2024), con GeoTIFF, WMTS y Google Earth Engine.
- **Página web:** https://global-surface-water.appspot.com/download
- **API / documentación:** página de descarga/FAQ y servicios WMTS/GeoTIFF; guía de usuario y catálogo Earth Engine `JRC/GSW1_4/GlobalSurfaceWater`; no es API de tiempo real.
- **Contenido:** ocurrencia de agua, transiciones, estacionalidad, recurrencia, extensión máxima; línea base histórica.
- **Cobertura espacial / temporal:** global; 1984–2024 (versión descargable actual; página oficial: “Last updated: 15-10-2026”); resolución no verificada en esta ventana.
- **Cadencia:** versión histórica/estática actualizada esporádicamente; no NRT.
- **Formato / autenticación:** GeoTIFF, WMTS, Earth Engine; descarga anónima.
- **Acceso:** público anónimo.
- **Medio de solicitud:** no aplica; contacto `jrc-surfacewater@ec.europa.eu`.
- **Licencia / términos:** Copernicus Programme, gratuita “without restriction of use”; publicaciones/productos deben citar dataset y artículo; mapas publicados con texto “Source: EC JRC/Google”.
- **Atribución requerida:** Pekel et al. (2016), doi:10.1038/nature20584; “Source: EC JRC/Google” para mapas.
- **Restricciones:** línea base histórica, no evidencia de inundación actual; no usar como máscara de agua permanente sin validación local; respetar citación.
- **Compatibilidad PAMPI (`Apache-2.0` + `CC-BY-4.0`):** compatible con condiciones (citación/atribución).
- **Evidencia:** https://global-surface-water.appspot.com/download (`200`, `2026-12-31T00:43:13Z`, `sha256:3eb4755a7dd3`): “Last updated: 15-10-2026”; “All data… free of charge, without restriction of use… proper acknowledgement… Source: EC JRC/Google”; https://global-surface-water.appspot.com/faq (`200`, `2026-12-31T00:43:13Z`): “full and open access conforming to the Copernicus Regulation”.
- **Estado:** **Lista blanca condicional (propuesta)**.
- **Observaciones:** útil para línea base de agua permanente/estacional, máscaras y validación de inundación histórica (`DP-015`), no para monitoreo NRT. Próximo paso: recortar teselas de la cuenca piloto y documentar versión/atribución.

### `CAND-25` — MERIT DEM / MERIT Hydro

- **Categoría:** DEM / hidrografía / topografía.
- **Origen / institución:** Yamazaki Lab, Institute of Industrial Science, University of Tokyo (Japón).
- **Descripción breve:** DEM global mejorado de 3 arc-segundos (~90 m) y dataset de hidrografía global (direcciones de flujo, acumulación, red fluvial) con corrección de errores en llanuras.
- **Página web:** https://global-hydrodynamics.github.io/MERIT_DEM/
- **API / documentación:** página de MERIT DEM; MERIT Hydro https://hydro.iis.u-tokyo.ac.jp/~yamadai/MERIT_Hydro/ ; registro y acuerdo por Google Form; DOI/paper Yamazaki et al. (2017/2019).
- **Contenido:** elevación DEM corregida, pendiente, direcciones de drenaje, acumulación, red hidrográfica, cuencas (MERIT Hydro); relevante para llanuras y HAND/mapeo 2D.
- **Cobertura espacial / temporal:** global, 90°N–60°S; resolución 3 arc-segundos (~90 m); datos estáticos (sin tiempo).
- **Cadencia:** estática/versionada.
- **Formato / autenticación:** GeoTIFF/FLT/archivos HDR; descarga con contraseña tras registro; registro por formulario/licencia.
- **Acceso:** no anónimo directo; registro obligatorio y aceptación de licencia; contraseña enviada por email.
- **Medio de solicitud:** registro y acuerdo de licencia mediante el enlace Google Form publicado en la página oficial (no se abrió ni se registró).
- **Licencia / términos:** doble licencia a elección: `CC BY-NC 4.0` (no comercial) u `ODbL 1.0` (comercial permitido si los datos derivados se liberan bajo ODbL); redistribución del dataset original completo requiere permiso escrito; no se puede usar sin elegir licencia.
- **Atribución requerida:** citar Yamazaki et al. (2017) para MERIT DEM / Yamazaki et al. (2019) para MERIT Hydro; enlace a licencia; indicar cambios.
- **Restricciones:** registro; elección de licencia; `ODbL` impone share-alike a bases derivadas; no redistribuir dataset original sin permiso; no usar `CC BY-NC` si PAMPI necesita exportación comercial/CC-BY.
- **Compatibilidad PAMPI (`Apache-2.0` + `CC-BY-4.0`):** **no compatible directo con `Apache-2.0` + `CC-BY-4.0` para bases derivadas:** `CC BY-NC` es incompatible con CC-BY abierto; `ODbL` exige liberar la base derivada bajo ODbL, no solo CC-BY-4.0. Requiere revisión legal/condicional, liberación ODbL separada o exclusión.
- **Evidencia:** https://global-hydrodynamics.github.io/MERIT_DEM/ (`200`, `2026-12-31T00:43:14Z`, `sha256:c0933406e48a`): “Register via the Google Form (license agreement)… password…”; “dual-license scheme: CC BY-NC 4.0 / ODbL 1.0… derived datasets… ODbL”; https://hydro.iis.u-tokyo.ac.jp/~yamadai/MERIT_Hydro/ redirigido a portada del laboratorio (`200`).
- **Estado:** **Pendiente de solicitud** (registro y revisión de licencia; no usar aún).
- **Observaciones:** alternativa a Copernicus DEM/Mapzen para llanura chaqueña y HAND; el share-alike de `ODbL` impide asumir compatibilidad directa con la licencia única `CC-BY-4.0` para bases derivadas. Próximo paso: consultar con asesoría legal si se libera base derivada ODbL separada o se excluye el dataset; si no, descartar para producción.

### `CAND-27` — NOAA GFS — Global Forecast System

- **Categoría:** meteorología / pronóstico.
- **Origen / institución:** NOAA / National Centers for Environmental Prediction (NCEP), Estados Unidos.
- **Descripción breve:** modelo global de pronóstico atmosférico con salida 0.25°, cuatro ciclos diarios y pronóstico hasta 384 h; acceso por NOMADS (GRIB filter/HTTPS) y AWS Open Data.
- **Página web:** https://nomads.ncep.noaa.gov/
- **API / documentación:** NOMADS GFS 0.25 y GRIB filter (portal NOMADS verificado); AWS registry https://registry.opendata.aws/noaa-gfs-bdp-pds/ ; documentación EMC.
- **Contenido:** precipitación, temperatura, viento, humedad, radiación, presión y otras variables; GRIB2/NetCDF; cobertura global.
- **Cobertura espacial / temporal:** global, 0.25° (también 0.5°/1.0°); ciclos 00/06/12/18 UTC; hasta 384 h (3 h después de 120 h; 1 h hasta 120 h según producto NOMADS).
- **Cadencia:** 4 ciclos/día.
- **Formato / autenticación:** GRIB2/GRIB filter, HTTPS, AWS S3; sin autenticación ni API key.
- **Acceso:** público anónimo; página NOMADS y AWS verificadas; no se descargó archivo GRIB grande.
- **Medio de solicitud:** no aplica; contacto NOAA/NCEP.
- **Licencia / términos:** datos NOAA abiertos, dominio público; “open to the public and can be used as desired”; solicita atribución para datos no alterados y prohíbe insinuar endoso/afiliación NOAA; no presentar datos modificados como originales.
- **Atribución requerida:** “NOAA” / fuente NOAA GFS; no implicar endoso.
- **Restricciones:** modelos globales con sesgo local; peso menor que observaciones/ensemble; no usar como alerta oficial; tamaño de archivos GRIB y necesidad de subsetting; verificar disponibilidad de variables.
- **Compatibilidad PAMPI (`Apache-2.0` + `CC-BY-4.0`):** compatible (dominio público/abierto con atribución).
- **Evidencia:** https://nomads.ncep.noaa.gov/ (`200`, `2026-12-31T00:43:17Z`, `sha256:f5dbc89b0e91`): “GFS 0.25 Degree… 6 hours… grib filter / https”; https://registry.opendata.aws/noaa-gfs-bdp-pds/ (`200`, `2026-12-31T00:43:18Z`, `sha256:eaa1b3126e2f`): “NOAA data disseminated through NODD are open to the public and can be used as desired… requests attribution… no endorsement”.
- **Estado:** **Lista blanca activa (propuesta)**.
- **Observaciones:** insumo de pronóstico de precipitación para el motor 1D y escenarios; complementa SMN/ECMWF. Próximo paso: definir subsetting de variables disponibles y tamaño/caché para austeridad (`RNF-03`).

### `CAND-28` — NOAA CPC — Global Unified Gauge-Based Analysis of Daily Precipitation

- **Categoría:** meteorología / precipitación observada grillada.
- **Origen / institución:** NOAA Physical Sciences Laboratory (PSL) / Climate Prediction Center (CPC), Estados Unidos.
- **Descripción breve:** análisis diario de precipitación global basado en pluviómetros, grilla 0.5°×0.5°, desde 1979, en NetCDF; útil para contexto histórico y validación.
- **Página web:** https://psl.noaa.gov/data/gridded/data.cpc.globalprecip.html
- **API / documentación:** página PSL con enlaces THREDDS/descargas; catálogo THREDDS y `downloads.psl.noaa.gov` (timeout en esta ventana); ficha de datos/README CPC.
- **Contenido:** precipitación diaria total y medias de largo plazo; grilla global 720×360; sesgo/calidad variable según densidad de pluviómetros.
- **Cobertura espacial / temporal:** global terrestre; 1979-01-01 a 2026-12-28 según página (algunas fechas faltantes); 0.5°; actualización diaria.
- **Cadencia:** diaria; datos en tiempo real pueden cambiar antes de N días (según PSL).
- **Formato / autenticación:** NetCDF4/CF; sin autenticación; THREDDS/HTTP.
- **Acceso:** página oficial `200`; descarga THREDDS/`downloads.psl.noaa.gov` no respondió en dos intentos (`000`, timeout); no se descargó archivo.
- **Medio de solicitud:** no aplica; contacto NOAA PSL.
- **Licencia / términos:** no se encontró licencia explícita en el HTML crudo de la página PSL; NOAA solicita atribución/cita; no se verificó una licencia SPDX separada. Queda pendiente hasta confirmar términos/licencia.
- **Atribución requerida:** citar NOAA PSL/CPC y documentación del producto (Xie et al. 2007); verificar cita exacta.
- **Restricciones:** resolución gruesa (0.5°) y retraso/calidad variable; no sustituye pluviómetros locales; descarga no verificada por timeout; puede haber faltantes.
- **Compatibilidad PAMPI (`Apache-2.0` + `CC-BY-4.0`):** requiere revisión legal/confirmación de términos; sin licencia verificada en la ventana.
- **Evidencia:** https://psl.noaa.gov/data/gridded/data.cpc.globalprecip.html (`200`, `2026-12-31T00:43:19Z`, `sha256:e83782167f78`): “CPC 0.5x0.5 Global Daily Unified Gauge-Based Analysis of Precipitation”; el HTML crudo no contiene una cláusula de restricciones/licencia verificable; THREDDS (`000`, timeout en la ventana).
- **Estado:** **Pendiente de solicitud** (confirmar términos/licencia y acceso THREDDS; degradada desde blanca condicional).
- **Observaciones:** complemento histórico/validación de lluvia diaria, no NRT fino; baja resolución para cuenca piloto. Degradada a pendiente porque los términos no son verificables en el HTML crudo; próximo paso: confirmar licencia/términos con NOAA y reintentar THREDDS desde red de PAMPI.

### `CAND-29` — ECMWF ERA5 / Climate Data Store (CDS)

- **Categoría:** meteorología / reanálisis.
- **Origen / institución:** ECMWF / Copernicus Climate Change Service (C3S), Unión Europea.
- **Descripción breve:** reanálisis horario global ERA5 y familia ERA5-Land en el Climate Data Store, con descarga por web o API CDS y licencia CC-BY-4.0.
- **Página web:** https://cds.climate.copernicus.eu/datasets/reanalysis-era5-single-levels?tab=overview
- **API / documentación:** CDS web/API; términos https://cds.climate.copernicus.eu/licences/terms-of-use-cds ; guía de descarga ECMWF; dataset page muestra `license: CC-BY-4.0`.
- **Contenido:** reanálisis de variables atmosféricas y de superficie (precipitación, temperatura, viento, humedad, radiación, presión, etc.); ERA5-Land para tierra.
- **Cobertura espacial / temporal:** global; resolución horaria; periodo y variables según dataset del catálogo CDS; ERA5-Land según catálogo CDS.
- **Cadencia:** reanálisis actualizado con retraso; no es pronóstico NRT.
- **Formato / autenticación:** NetCDF/GRIB vía API CDS; requiere cuenta ECMWF gratuita, aceptación de licencia y clave API; página web con formulario.
- **Acceso:** requiere registro previo; no se creó cuenta ni se usó API key.
- **Medio de solicitud:** registro gratuito en CDS/ECMWF y aceptación de términos; soporte ECMWF; no se registró.
- **Licencia / términos:** página de términos: “Download of Content requires prior registration”; dataset JSON-LD declara `CC-BY-4.0` (SPDX); contenido puede tener licencias adicionales por servicio; atribución a Copernicus/ECMWF y cita del dataset.
- **Atribución requerida:** citar entrada del catálogo CDS, dar atribución visible a Copernicus y producto; seguir guía ERA5.
- **Restricciones:** registro/API key; no usar datos en tiempo real como pronóstico; tamaño/almacenamiento; verificar licencia de cada dataset; no compartir credenciales.
- **Compatibilidad PAMPI (`Apache-2.0` + `CC-BY-4.0`):** compatible con condiciones (CC-BY-4.0 y registro).
- **Evidencia:** https://cds.climate.copernicus.eu/datasets/reanalysis-era5-single-levels?tab=overview (`200`, `2026-12-31T00:43:21Z`, `sha256:3df959d43be9`): JSON-LD `"license":"https://spdx.org/licenses/CC-BY-4.0"`, `"conditionsOfAccess":"Free access upon acceptance of applicable licences"`; términos (`200`, `2026-12-31T00:43:22Z`, `sha256:4a479a113121`): “Download of Content requires prior registration”.
- **Estado:** **Pendiente de solicitud** (registro gratuito y aceptación de licencia).
- **Observaciones:** valioso para climatología/anomalías y entrenamiento/validación de modelos (`RF-12`, `DP-010`), no para operación NRT sin registro. Próximo paso: evaluar si PAMPI crea cuenta institucional/API key en Fase 1 con gestión de secretos; no en este spike.

### `CAND-30` — GPCC / DWD — Precipitación grillada global

- **Categoría:** meteorología / precipitación observada.
- **Origen / institución:** Global Precipitation Climatology Centre (GPCC), Deutscher Wetterdienst (DWD), Alemania.
- **Descripción breve:** productos grillados de precipitación global diaria y mensual derivados de estaciones; descarga anónima en NetCDF y licencia CC-BY-4.0.
- **Página web:** https://opendata.dwd.de/climate_environment/GPCC/html/download_gate.html
- **API / documentación:** GPCC download gate y páginas de producto; información https://www.dwd.de/EN/ourservices/gpcc/gpcc ; aviso legal DWD https://www.dwd.de/EN/service/legal_notice/legal_notice_node.html
- **Contenido:** precipitación mensual/diaria, climatología y first guess/monitoring; grillas globales; resolución 0.25°/0.5°/1.0°/2.5° según producto.
- **Cobertura espacial / temporal:** global terrestre; mensual 1891–presente (producto 2025), diario 1982–2025 (0.5°/1.0°); first guess/monitoring según producto.
- **Cadencia:** mensual/diaria con retraso; actualización periódica; no tiempo real.
- **Formato / autenticación:** NetCDF.gz; descarga directa anónima; sin registro.
- **Acceso:** público anónimo; página de descarga `200`; no se descargó archivo grande.
- **Medio de solicitud:** no aplica; contacto institucional vía DWD/GPCC (página oficial verificada).
- **Licencia / términos:** DWD legal notice: reutilización de datos espaciales abiertos/High Value Datasets bajo `CC BY 4.0` con atribución; GPCC solicita citar producto y DOI específico; no redistribuye datos de estaciones crudas.
- **Atribución requerida:** “GPCC/DWD” + DOI/cita del producto; reglas de atribución DWD; indicar cambios.
- **Restricciones:** resolución gruesa y retraso; no usar como alerta NRT; verificar DOI por producto; no redistribuir estaciones crudas (no están disponibles).
- **Compatibilidad PAMPI (`Apache-2.0` + `CC-BY-4.0`):** compatible (CC-BY 4.0 con atribución/DOI).
- **Evidencia:** https://opendata.dwd.de/climate_environment/GPCC/html/download_gate.html (`200`, `2026-12-31T00:43:24Z`, `sha256:e5c1a8549d69`): “GPCC Precipitation Analysis Daily Version 2025… 0.5°, 1.0°… 1982-2025”; https://www.dwd.de/EN/service/legal_notice/legal_notice_node.html (`200`, `2026-12-31T00:46:15Z`, `sha256:2cb521de6ed6`): “Re-use is permitted solely under… CC BY 4.0 providing the source is duly acknowledged”; https://www.dwd.de/EN/ourservices/gpcc/gpcc (`200`, `2026-12-31T00:43:24Z`, `sha256` en evidencia): productos y requisito de DOI.
- **Estado:** **Lista blanca activa (propuesta)**.
- **Observaciones:** útil para climatología, validación y tendencias; no reemplaza lluvia local. Próximo paso: registrar DOI y versión usados; incluir atribución exacta en exportaciones.

### `CAND-31` — Landsat / USGS

- **Categoría:** satélite / evidencia espacial / línea base.
- **Origen / institución:** U.S. Geological Survey (USGS) / NASA, Estados Unidos.
- **Descripción breve:** archivo público de imágenes Landsat multiespectrales (Collection 2) para cartografía de agua/inundación y línea base; datos de dominio público, con cuenta ERS gratuita para descarga de archivo.
- **Página web:** https://www.usgs.gov/landsat-missions/landsat-data-access
- **API / documentación:** EarthExplorer https://earthexplorer.usgs.gov/ ; M2M API https://m2m.cr.usgs.gov/ ; licencia https://www.usgs.gov/faqs/are-landsat-data-cloud-still-considered-be-within-public-domain
- **Contenido:** imágenes ópticas multiespectrales (visible/IR, según sensor), productos Level-1/Level-2; útil para agua superficial, nubes y validación, no penetra nubes.
- **Cobertura espacial / temporal:** global; resolución y revisit según sensor/misión (no verificados en esta ventana); archivo histórico Collection 2.
- **Cadencia:** por escena/pasada; no tiempo real continuo; escenas diarias disponibles según nubosidad.
- **Formato / autenticación:** GeoTIFF/COG, Level-1/2; EarthExplorer/M2M requieren cuenta ERS gratuita; Landsat en AWS requiere cuenta AWS (costos de nube).
- **Acceso:** metadatos/búsqueda pública; descarga de archivos con ERS (registro gratuito); no se creó cuenta.
- **Medio de solicitud:** registro ERS https://ers.cr.usgs.gov/ ; EarthExplorer/BDWA/M2M; no se registró.
- **Licencia / términos:** datos Landsat son registro oficial USGS en dominio público; “Permission is not required for use… no restrictions on use or redistribution”; se solicita reconocer a USGS.
- **Atribución requerida:** “USGS Landsat” / atribución de fuente solicitada; citar EROS Data Citation.
- **Restricciones:** registro ERS; nubosidad/óptico; no sirve para noches/nubes; escenas de la cuenca piloto pueden ser escasas en crecidas; validar geometría/atribución.
- **Compatibilidad PAMPI (`Apache-2.0` + `CC-BY-4.0`):** compatible (dominio público; atribución solicitada).
- **Evidencia:** https://www.usgs.gov/landsat-missions/landsat-data-access (`200`, `2026-12-31T00:43:28Z`, `sha256:a4faad2e2f59`): EarthExplorer, M2M API, ERS account; https://www.usgs.gov/faqs/are-landsat-data-cloud-still-considered-be-within-public-domain (`200`, `2026-12-31T00:43:32Z`, `sha256:78edfb28c318`): “public domain… Permission is not required… There are no restrictions on Landsat data… used or redistributed as desired”; https://ers.cr.usgs.gov/ (`200`, `2026-12-31T00:50:47Z`, `sha256:7af4f74b54fc`): login/registro.
- **Estado:** **Pendiente de solicitud** (registro gratuito ERS para descarga).
- **Observaciones:** complementa Sentinel-2/DFO para evidencia óptica; no reemplaza SAR en crecidas nubosas. Próximo paso: evaluar cuenta ERS institucional y escenas de la cuenca piloto; si no se obtiene cuenta, queda pendiente.

### `CAND-32` — NASADEM

- **Categoría:** DEM / topografía.
- **Origen / institución:** NASA / LP DAAC, Estados Unidos.
- **Descripción breve:** DEM global de 1 arc-segundo (~30 m) que moderniza SRTM con reducción de vacíos y datos auxiliares; requiere Earthdata Login para descarga.
- **Página web:** https://www.earthdata.nasa.gov/data/catalog/lpcloud-nasadem-hgt-001 (bloqueada con `403` en la ventana)
- **API / documentación:** búsqueda Earthdata https://search.earthdata.nasa.gov/search?q=NASADEM_HGT ; LP DAAC https://lpdaac.usgs.gov/products/nasadem_hgtv001/ (`503` en ventana); foro LP DAAC https://forum.earthdata.nasa.gov/viewtopic.php?t=5421
- **Contenido:** DEM, número de escenas y máscara de agua actualizada; formato GeoTIFF/NetCDF según producto.
- **Cobertura espacial / temporal:** cobertura global según catálogo (no verificable por 403/503 en la ventana), 1 arc-segundo (~30 m según descripción); estático.
- **Cadencia:** estático/versionado.
- **Formato / autenticación:** GeoTIFF/NetCDF; Earthdata Login/EDL gratuito; no se creó cuenta.
- **Acceso:** requiere Earthdata Login; búsqueda Earthdata `200`; ficha de catálogo `403` (CloudFront); LP DAAC `503`; `data.nasa.gov` timeout; no se descargó.
- **Medio de solicitud:** registro gratuito Earthdata https://urs.earthdata.nasa.gov/users/new ; página LP DAAC (https://lpdaac.usgs.gov/products/nasadem_hgtv001/ respondió `503` en la ventana).
- **Licencia / términos:** NASA/LP DAAC: dominio público/`CC0`; sin restricciones de reutilización, venta o redistribución (según foro oficial LP DAAC); citar fuente.
- **Atribución requerida:** citar NASADEM/LP DAAC y DOI `10.5067/MEASURES/NASADEM/NASADEM_HGT.001`; verificar cita.
- **Restricciones:** registro Earthdata; página oficial con `403`/`503` en esta ventana; DEM de superficie (no batimetría); limitaciones en llanuras/vegetación; no usar sin verificar ficha.
- **Compatibilidad PAMPI (`Apache-2.0` + `CC-BY-4.0`):** compatible (CC0/dominio público) sujeto a registro.
- **Evidencia:** https://forum.earthdata.nasa.gov/viewtopic.php?t=5421 (`200`, `2026-12-31T00:50:45Z`, `sha256:4c6acbdf3ae5`): “LP DAAC distributes NASADEM… public domain (CC0)… no restrictions on reuse, sale, or redistribution”; https://search.earthdata.nasa.gov/search?q=NASADEM_HGT (`200`, `2026-12-31T00:46:07Z`, `sha256:c2c52b5e6aeb`); catálogo Earthdata (`403`, `2026-12-31T00:46:07Z`, `sha256:dcb4c2de3745`); LP DAAC (`503`, `2026-12-31T00:43:53Z`, `sha256:b429e25e7813`).
- **Estado:** **Pendiente de solicitud** (registro Earthdata y verificación de ficha oficial).
- **Observaciones:** alternativa a Copernicus DEM para contraste/validación; la inestabilidad HTTP de esta ventana y el registro impiden verificarlo como acceso directo. Próximo paso: reintentar ficha LP DAAC y evaluar si aporta frente a Copernicus DEM ya existente; no duplicar si no hay valor.

### `CAND-33` — ALOS World 3D — AW3D30

- **Categoría:** DEM / topografía.
- **Origen / institución:** Japan Aerospace Exploration Agency (JAXA), Japón.
- **Descripción breve:** modelo digital de superficie global ~30 m (1 arc-segundo) derivado de ALOS PRISM; descarga gratuita previo registro y con uso comercial permitido bajo condiciones.
- **Página web:** https://www.eorc.jaxa.jp/ALOS/en/dataset/aw3d30/aw3d30_e (en la ventana redirigió `301` a `earth.jaxa.jp/service-status/`)
- **API / documentación:** ficha DOI https://eolp.jaxa.jp/research/ALOS_Global_DSM_dataset.html ; términos https://earth.jaxa.jp/en/data/policy/ ; registro enlazado desde la ficha DOI
- **Contenido:** DSM global (elevación superficial, incluye vegetación/edificios), máscara, calidad y metadatos; GeoTIFF.
- **Cobertura espacial / temporal:** global; ~30 m / 1 arc-segundo; datos ALOS 2006–2011; estático (versiones 4.x).
- **Cadencia:** estático/versionado.
- **Formato / autenticación:** GeoTIFF por teselas 1°×1°; registro obligatorio con usuario/contraseña enviados por email.
- **Acceso:** requiere registro JAXA; página principal en mantenimiento/redirección en la ventana; DOI y política accesibles (`200`); no se registró.
- **Medio de solicitud:** formulario de registro ALOS enlazado desde la ficha DOI oficial https://eolp.jaxa.jp/research/ALOS_Global_DSM_dataset.html ; contacto JAXA EORC.
- **Licencia / términos:** términos de uso de datos de investigación JAXA: gratuito, uso comercial permitido sin cargo pero con notificación previa a JAXA; para imágenes publicadas sin modificar indicar “©JAXA”; verificar condiciones de redistribución.
- **Atribución requerida:** “©JAXA” en imágenes no modificadas; cita JAXA/DOI y notificación previa para uso comercial.
- **Restricciones:** registro; notificación previa para uso comercial; sitio principal con mantenimiento; DSM no es DTM (incluye vegetación/edificios), limitación para llanuras; no asumir licencia CC-BY.
- **Compatibilidad PAMPI (`Apache-2.0` + `CC-BY-4.0`):** compatible con condiciones (atribución y notificación previa); revisar si exportaciones derivadas requieren avisos.
- **Evidencia:** https://eolp.jaxa.jp/research/ALOS_Global_DSM_dataset.html (`200`, `2026-12-31T00:46:09Z`, `sha256:eb5acc916a12`): “Access Constraints: No constraints but users need to be registered… to download files”; https://earth.jaxa.jp/en/data/policy/ (`200`, `2026-12-31T00:46:10Z`, `sha256:771557605668`): “Commercial purposes use… without a fee; however, the user needs to notify JAXA thereof in advance”; página principal AW3D30 (`301` a `https://earth.jaxa.jp/service-status/`, `2026-12-31T00:43:54Z`).
- **Estado:** **Pendiente de solicitud** (registro JAXA y verificación de página principal/condiciones).
- **Observaciones:** alternativa de DEM de alta resolución; útil si Copernicus DEM/MERIT no cubren bien llanuras, pero el registro y el sitio en mantenimiento complican la reproducibilidad. Próximo paso: reintentar página y evaluar registro institucional/notificación comercial.

### `CAND-34` — NASA VIIRS NRT Flood Product (VCDWD)

- **Categoría:** evidencia espacial / inundación / óptico NRT.
- **Origen / institución:** NASA / LANCE / LAADS DAAC, Estados Unidos.
- **Descripción breve:** producto NRT de inundación VIIRS (VCDWD) listado en archivo LANCE; la ficha oficial del producto respondió `403` y no se verificaron resolución/campos en esta ventana; requiere Earthdata Login/EDL token.
- **Página web:** https://www.earthdata.nasa.gov/data/instruments/viirs/near-real-time-data/nrt-global-flood-products (devolvió `403` en la ventana)
- **API / documentación:** archivo NRT `https://nrt3.modaps.eosdis.nasa.gov/archive/allData/61/VCDWD_L3_F1C_NRT/` ; registro Earthdata https://urs.earthdata.nasa.gov/users/new ; página NRT advierte cese de datos Terra el `2026-12-01` y recomienda productos alternativos.
- **Contenido:** producto NRT VIIRS (VCDWD) listado en archivo LANCE; contenido, campos y formato específicos no verificados en la ficha 403.
- **Cobertura espacial / temporal:** cobertura global y NRT diario según la página NRT; resolución no verificada en la ventana; cese de datos Terra el `2026-12-01` según aviso de la página NRT; estado formal de MODIS no verificado.
- **Cadencia:** diaria/NRT por pasada; productos recientes en LANCE (ventana corta) y archivo LAADS.
- **Formato / autenticación:** formato no verificado en la ventana; Earthdata Login + token EDL (`Authorization: Bearer ...`); `Sign In`.
- **Acceso:** página de producto `403` (WAF CloudFront); archivo NRT `200` pero requiere EDL token; registro Earthdata `200`; no se creó cuenta ni se descargó.
- **Medio de solicitud:** registro gratuito NASA Earthdata https://urs.earthdata.nasa.gov/users/new ; Earthdata Support.
- **Licencia / términos:** datos NASA abiertos; política NASA abierta/CC0 para misiones NASA salvo restricciones marcadas (verificar ficha del producto y términos de datos externos); citar producto/DOI.
- **Atribución requerida:** citar NASA LANCE/LAADS, producto VCDWD y DOI; verificar cita exacta.
- **Restricciones:** registro/token; cobertura óptica afectada por nubes; NRT con ventana corta; estado de productos MODIS/Terra no verificado; no usar como verdad terreno; página oficial bloqueada en la ventana.
- **Compatibilidad PAMPI (`Apache-2.0` + `CC-BY-4.0`):** compatible con condiciones (NASA abierto, registro); confirmar licencia específica.
- **Evidencia:** https://www.earthdata.nasa.gov/data/instruments/viirs/near-real-time-data/nrt-global-flood-products (`403`, `2026-12-31T00:43:56Z`, `sha256:a2ed9de223f5`); archivo NRT (`200`, `2026-12-31T00:46:12Z`, `sha256:a98f8ed619ff`): “wget… --header ‘Authorization: Bearer INSERT_EDL_TOKEN_HERE’”, “Sign In”, “Delivery of new science data from the Terra satellite ceased on December 1, 2026”; registro Earthdata (`200`, `2026-12-31T00:46:13Z`, `sha256:71c473f7b223`).
- **Estado:** **Pendiente de solicitud** (registro Earthdata/token y verificación de licencia/ficha; no usar en exportación aún).
- **Observaciones:** evidencia óptica complementaria a SAR (`DP-015`), pero nubes y registro limitan utilidad; la página NRT solo acredita el cese de datos Terra (`2026-12-01`) y recomienda alternativas, no el estado formal de MODIS. Próximo paso: verificar ficha VCDWD y términos; evaluar si Sentinel-1/GFM/DFO ya cubren la necesidad sin sumar otra cuenta.

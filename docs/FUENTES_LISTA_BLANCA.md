# Lista Blanca de Fuentes — PAMPI

> Registro canónico de fuentes **clasificadas** para PAMPI; solo las fuentes en **Lista blanca activa** y la excepción documentada `GL-OPENMETEO-FLOOD` quedan habilitadas por defecto (con sus condiciones de licencia/atribución). Consolidado de `SPIKE-08` (`KB-043`) + `SPIKE-09` (`KB-044`) al `2026-12-31 UTC`; QA `APROBADO` y `security-governance-auditor` `NO BLOQUEA`; **pendiente aprobación HITL**. No sustituye un dictamen legal externo. Evidencia cruda no versionada en `/tmp/opencode/spike-08/` y `/tmp/opencode/spike-09/`. Los 3 duplicados (`AR-APA-CHACO`, `GL-CEMS-EMS`, `GL-OSM`) fueron absorbidos con la evidencia de `SPIKE-09` sin crear IDs nuevos.
>
> **Verificación autónoma 2026-12-31:** 17 fuentes en núcleo autoverificado (9 activas + 8 condicionales sin bloqueo externo obligatorio) y 35 con acción/decisión del usuario. Resultado por fuente, evidencia y pasos delegados en [FUENTES_VERIFICACION.md](FUENTES_VERIFICACION.md).

## Criterios de inclusión

- Acceso público verificado: descarga/API anónima o registro/solicitud mediante canal público documentado.
- Licencia o términos verificables, con atribución y restricciones explícitas.
- Compatibilidad evaluada frente a código `Apache-2.0` y datos derivados `CC-BY-4.0`.
- Evidencia registrada: URL oficial, fecha/hora UTC, código HTTP, hash SHA-256 y cita breve.

## Gate de uso según estado

- **Lista blanca activa:** acceso público y licencia/términos compatibles verificados; habilitada para ingesta, fusión y exportación cumpliendo atribución y condiciones de la ficha.
- **Lista blanca condicional:** acceso público pero con restricciones, dudas legales o verificación incompleta; **no habilitada para fusión/exportación por defecto** (`include_in_exports=false`) hasta cumplir condiciones, diseño técnico/legal o aprobación HITL. Excepciones documentadas: `GL-OPENMETEO-FLOOD` sigue habilitada para uso/exportación **no comercial** con restricciones propagadas (`SPIKE-02`, `DP-003`); `GL-OSM` queda bloqueada (`include_in_exports=false`) hasta diseño legal ODbL/base separada.
- **Pendiente de solicitud:** sin acceso directo operativo verificado o requiere registro/licencia previa; **no usar ni almacenar** hasta completar registro/solicitud, revisión legal y aprobación HITL.
- **Plataformas:** no son fuentes de datos; no habilitan datos por sí mismas.

## Resumen consolidado

> `SPIKE-08` (25 fuentes existentes) + `SPIKE-09` (31 fuentes nuevas; 3 duplicados absorbidos) = **56 fuentes clasificadas** + 1 plataforma. La lista negra está en [FUENTES_LISTA_NEGRA.md](FUENTES_LISTA_NEGRA.md).

| Estado | Cantidad | Composición |
| --- | ---: | --- |
| Lista blanca activa | 9 | 5 de `SPIKE-08` + 4 de `SPIKE-09` |
| Lista blanca condicional | 17 | 12 de `SPIKE-08` + 5 de `SPIKE-09` |
| Pendiente de solicitud | 26 | 6 de `SPIKE-08` + 20 de `SPIKE-09` |
| Lista negra (otro archivo) | 4 | 2 de `SPIKE-08` + 2 de `SPIKE-09` |
| Plataformas (no fuentes) | 1 | `PLAT-GEE` |

### Modo de consumo

> Clasificación operativa de las 52 fuentes: `API/OGC` = consulta directa por endpoint/servicio OGC; `ARCHIVO` = descarga automatizable de archivo/objeto (CSV/TXT/GRIB/GeoTIFF/NetCDF/ZIP/PNG); `HTML/SPA` = scraping o interfaz web sin API/archivo estable. Incluye fuentes condicionales y pendientes; no cambia su estado.

| Modo | Cantidad | Detalle |
| --- | ---: | --- |
| `API/OGC` | 13 | 1 activa (`CAND-21`) + 8 condicionales + 4 pendientes |
| `ARCHIVO` | 27 | 8 activas + 5 condicionales + 14 pendientes |
| `HTML/SPA` | 12 | 4 condicionales + 8 pendientes |

## Índice

### Lista blanca activa

| ID | Fuente | Categoría | Estado | Modo consumo | Acceso | Licencia |
| --- | --- | --- | --- | --- | --- | --- |
| `AR-SNIH` | SNIH (Sistema Nacional de Información Hídrica) | hidrometría / meteorología | Lista blanca activa | ARCHIVO | Público anónimo (web) | Términos permisivos con atribución; CC sin versión declarada |
| `GL-COPERNICUS-DEM` | Copernicus DEM GLO-30 (AWS Open Data) | DEM | Lista blanca activa | ARCHIVO | Público anónimo (S3) | Licencia Copernicus DEM GLO-30 Free & Open (atribución DLR/Airbus) |
| `GL-CHIRPS` | CHIRPS v2 / v3 | precipitación | Lista blanca activa | ARCHIVO | Público anónimo (HTTPS) | Dominio público / CC0; v3 también CC-BY-4.0 |
| `GL-DFO-FLOODRECORDS` | DFO — Global Flood Records | eventos históricos de inundación | Lista blanca activa | ARCHIVO | Público anónimo (wiki + Zenodo) | CC0 1.0 (Zenodo declara además CC-BY-4.0) |
| `GL-HYDROSHEDS-V2` | HydroSHEDS v2 Core | hidrografía | Lista blanca activa | ARCHIVO | Público anónimo (índice JSON de descargas) | CC-BY-4.0 |
| `CAND-10` | ONS Brasil — Reservorios | Hidrometría / embalses | Lista blanca activa | ARCHIVO | CSV/Parquet anónimo en S3/portal | `CC-BY 4.0` |
| `CAND-21` | GEOGLOWS v2 | Pronóstico hidrológico | Lista blanca activa | API/OGC | REST/AWS S3 sin cuenta | `CC-BY-4.0` |
| `CAND-27` | NOAA GFS | Meteorología / pronóstico | Lista blanca activa | ARCHIVO | NOMADS/HTTPS y AWS sin cuenta | Dominio público NOAA; atribución solicitada |
| `CAND-30` | GPCC / DWD | Meteorología / precipitación | Lista blanca activa | ARCHIVO | Descarga directa anónima | `CC-BY-4.0`; atribución y DOI |

### Lista blanca condicional

| ID | Fuente | Categoría | Estado | Modo consumo | Acceso | Licencia |
| --- | --- | --- | --- | --- | --- | --- |
| `GL-CEMS-EMS` | Copernicus EMS — On-Demand Mapping | evidencia espacial / emergencias | Lista blanca condicional | ARCHIVO | Portal/API pública 200; descarga de producto no verificada | CEMS On-Demand Mapping: libre, pleno y abierto con atribución; producto público descargable pendiente de verificar |
| `AR-INA-SIYAH` | INA — SIyAH y GeoServer | hidrometría / pronóstico / alerta | Lista blanca condicional | API/OGC | Público anónimo (REST/JSON, WMS/WFS) | CC-BY-4.0 en Argentina.gob.ar/INA; alcance sobre `alerta.ina.gob.ar` a confirmar |
| `AR-PNA-ALTURAS` | Prefectura Naval Argentina — Alturas de ríos | hidrometría / alerta | Lista blanca condicional | HTML/SPA | Público anónimo (HTML) | Sin licencia explícita en el portal de alturas |
| `AR-SMN-DATOS` | SMN — Datos Abiertos | meteorología / pronóstico | Lista blanca condicional | ARCHIVO | Público anónimo (TXT/ZIP vía `ssl.smn.gob.ar`) | Contradicción: CC-BY-2.5-AR (política) vs ODbL-1.0 (catálogo) vs CC-BY-4.0 (RSS CAP) |
| `AR-SMN-SINARAME` | SMN/SINARAME — Imágenes de radar | meteorología / radar | Lista blanca condicional | HTML/SPA | Público anónimo (visor SSRH; portal SMN bloquea curl) | CC-BY-4.0 en página Argentina.gob.ar/SINARAME; subdominio radar a confirmar |
| `AR-AIC` | AIC — Cuencas Limay, Neuquén y Negro | hidrometría / pronóstico | Lista blanca condicional | HTML/SPA | Público anónimo (web/HTML) | Términos limitados a reproducción sin alteración con atribución/fecha; derivados no autorizados explícitamente |
| `AR-APA-CHACO` | APA Chaco — Mapa Hidrometeorológico | hidrometeorología / riesgo hídrico | Lista blanca condicional | API/OGC | Público anónimo (visor web) | Sin licencia/términos verificados en el visor |
| `AR-IGN` | IGN — MDE-Ar, GEOIDE-Ar16, WMS/WFS | DEM / geodesia / cartografía | Lista blanca condicional | API/OGC | Público anónimo (web, WMS/WFS) | Términos IGN: atribución, compartir libre/gratis, uso comercial solo en obras derivadas |
| `GL-OPENMETEO-FLOOD` | Open-Meteo Flood API | pronóstico externo | Lista blanca condicional (habilitada con restricciones `SPIKE-02`) | API/OGC | Público anónimo sin API key (uso no comercial) | CC-BY-4.0 con restricción no comercial y límites de tasa; exportación permitida solo propagando restricciones (`DP-003`) |
| `GL-GLOFAS` | GloFAS / CEMS-Flood (WMS + EWDS) | pronóstico hidrológico global | Lista blanca condicional | API/OGC | WMS público anónimo; descarga EWDS con registro gratuito | CEMS-FLOODS rev. 1 libre/abierta con avisos de atribución; datos restringidos con registro |
| `GL-MAPZEN-TERRAIN` | Mapzen Terrain Tiles / Terrarium | DEM / pendiente | Lista blanca condicional | ARCHIVO | Público anónimo (S3) | Sin licencia única; atribución obligatoria por fuente (USGS/NOAA/otras) |
| `GL-OSM` | OpenStreetMap / Overpass (defensas) | hidrografía urbana / defensas | Lista blanca condicional; `include_in_exports=false` | API/OGC | Público anónimo (Overpass) | ODbL 1.0 con atribución y share-alike; bloqueada hasta diseño legal/base separada |
| `CAND-04` | CEDEI Chaco — Estaciones meteorológicas | Meteorología | Lista blanca condicional | HTML/SPA | Datos actuales públicos; histórico con registro gratuito | `CC-BY-4.0` declarado en JSON-LD del sitio |
| `CAND-07` | ANA Brasil — HidroWeb / API | Hidrometría / meteorología | Lista blanca condicional | API/OGC | Portal Dados Abertos anónimo; API con registro/token | Dados abertos sin restricción de licencias; API con CPF/CNPJ |
| `CAND-18` | INUMET Uruguay | Meteorología | Lista blanca condicional | ARCHIVO | Catálogo abierto con CSV/XML/XLSX anónimo | Licencia de Datos Abiertos de Uruguay (DAG) |
| `CAND-19` | DINAGUA Uruguay — Observatorio Hídrico | Hidrometría | Lista blanca condicional | ARCHIVO | Página pública; CKAN histórico abierto; WFS con timeout | Licencia de Datos Abiertos de Uruguay (DAG) |
| `CAND-24` | JRC Global Surface Water | Hidrografía / línea base | Lista blanca condicional | API/OGC | Descarga/GeoTIFF y WMTS públicos | Copernicus, sin restricción de uso; citación obligatoria |

### Pendientes de solicitud

| ID | Fuente | Categoría | Estado | Modo consumo | Acceso | Licencia |
| --- | --- | --- | --- | --- | --- | --- |
| `AR-SMN-SAT` | SMN — SAT / Alertas CAP | alerta institucional | Pendiente de solicitud | API/OGC | RSS CAP público pero desactualizado y con ítems 404; web 403; API JSON con JWT no automatizable | Política SMN CC-BY-2.5-AR; RSS CAP declara CC-BY-4.0 |
| `AR-CONAE-SAOCOM` | CONAE — SAOCOM | SAR | Pendiente de solicitud | ARCHIVO | Catálogo público para búsqueda; descarga tras registro y licencia online | Licencia SAOCOM específica; requiere revisión legal |
| `GL-SENTINEL-1` | Copernicus Sentinel-1 (CDSE) | SAR | Pendiente de solicitud | ARCHIVO | Catálogo STAC/OData anónimo; descarga con cuenta gratuita CDSE | Copernicus Sentinel Data Legal Notice (libre/plena/abierta con atribución) |
| `GL-SENTINEL-2` | Copernicus Sentinel-2 (CDSE) | óptico | Pendiente de solicitud | ARCHIVO | Catálogo STAC/OData anónimo; descarga con cuenta gratuita CDSE | Copernicus Sentinel Data Legal Notice (libre/plena/abierta con atribución) |
| `GL-NASA-GPM-IMERG` | NASA GPM / IMERG (GES DISC, Giovanni) | precipitación satelital | Pendiente de solicitud | ARCHIVO | Metadatos CMR anónimos; descarga/análisis con Earthdata Login gratuito | GPM data policy: datos gratuitos, citación requerida; sin licencia CC formal |
| `GL-GOOGLE-FLOOD` | Google Flood Forecasting API / Flood Hub | pronóstico / alertas | Pendiente de solicitud | API/OGC | Solo Flood Hub web público; API requiere lista de espera, aprobación, proyecto y API key | Datos de API CC-BY-4.0; programa piloto sujeto a aprobación |
| `CAND-02` | ICAA Corrientes — Estaciones y alertas | Hidrometría / meteorología | Pendiente de solicitud | HTML/SPA | Web pública; agregador de SNIH/INTA/Iberá/SMN | Sin licencia explícita; solicitar confirmación |
| `CAND-03` | IDESF Santa Fe — Situación hídrica y WMS | Hidrometría / hidrografía / riesgo | Pendiente de solicitud | API/OGC | WMS público; partes XLS públicos | Sin licencia explícita localizada; solicitar |
| `CAND-05` | INTA — SIGA | Meteorología / agrometeorología | Pendiente de solicitud | HTML/SPA | Portal de descarga libre sin autenticación | “Libre descarga” sin identificador de licencia; confirmar |
| `CAND-06` | Defensa Civil Chaco | Alerta / protección civil | Pendiente de solicitud | HTML/SPA | Página institucional y acceso a información pública | Sin datos estructurados ni licencia; solicitar |
| `CAND-08` | INMET Brasil | Meteorología / alertas | Pendiente de solicitud | ARCHIVO | ZIP históricos públicos; API WIS2 con timeout | Sitio `CC BY-ND 3.0`; licencia de datos a confirmar |
| `CAND-09` | CEMADEN Brasil | Meteorología / alertas / hidrología | Pendiente de solicitud | API/OGC | PED con registro/token; alertas en panel | Sitio `CC BY-ND 3.0`; licencia de datos a confirmar |
| `CAND-12` | DMH Paraguay — Niveles de río | Hidrometría | Pendiente de solicitud | HTML/SPA | Páginas públicas de niveles; histórico/Informes pagos | Sin licencia abierta explícita; solicitud con arancel |
| `CAND-13` | SIAGUAPY / MADES Paraguay | Hidrometría / alertas / inventario | Pendiente de solicitud | HTML/SPA | Niveles, alertas e histórico público anónimo | URL de licencias oficial es SPA sin texto verificable; confirmar con MADES |
| `CAND-14` | SENAMHI Bolivia | Hidrometría / meteorología | Pendiente de solicitud | HTML/SPA | Reportes PDF públicos; datos históricos presenciales/pagos | Sin licencia abierta explícita; solicitud con proforma |
| `CAND-15` | EBY — Yacyretá | Hidrometría / embalse | Pendiente de solicitud | HTML/SPA | Informes diarios públicos; OAIP | Sin licencia explícita; confirmar autorización |
| `CAND-16` | Itaipú Binacional | Hidrometría / embalse | Pendiente de solicitud | HTML/SPA | Boletín y estaciones públicos; datos técnicos por solicitud | Sin licencia explícita; solicitar por Ouvidoria |
| `CAND-17` | Comisión Trinacional Pilcomayo | Hidrometría / meteorología | Pendiente de solicitud | ARCHIVO | Páginas públicas; descargas requieren registro/login | Sin licencia explícita; registro y confirmación |
| `CAND-23` | Copernicus GFM | Evidencia espacial / inundación | Pendiente de solicitud | ARCHIVO | Portal/STAC; API con token y registro gratuito | Términos CEMS/Copernicus con citación |
| `CAND-25` | MERIT DEM / MERIT Hydro | DEM / hidrografía | Pendiente de solicitud | ARCHIVO | Registro con formulario y contraseña | Doble licencia `CC BY-NC 4.0` u `ODbL 1.0`; no compatible directo con CC-BY-4.0 en bases derivadas |
| `CAND-28` | NOAA CPC Daily Precipitation | Meteorología / precipitación | Pendiente de solicitud | ARCHIVO | Página oficial 200; descarga THREDDS con timeout | Términos no verificados en HTML crudo; confirmar con NOAA |
| `CAND-29` | ECMWF ERA5 / CDS | Meteorología / reanálisis | Pendiente de solicitud | ARCHIVO | Registro gratuito y aceptación de licencia | `CC-BY-4.0` vía CDS (JSON-LD) |
| `CAND-31` | Landsat / USGS | Satélite / evidencia espacial | Pendiente de solicitud | ARCHIVO | EarthExplorer/ERS; cuenta gratuita para archivo | Dominio público; atribución solicitada |
| `CAND-32` | NASADEM | DEM | Pendiente de solicitud | ARCHIVO | Earthdata Login; catálogo 403/503 en la ventana | Dominio público / `CC0` |
| `CAND-33` | ALOS World 3D — AW3D30 | DEM | Pendiente de solicitud | ARCHIVO | Registro JAXA obligatorio; página principal en mantenimiento | Uso gratuito incluso comercial con aviso previo y atribución |
| `CAND-34` | NASA VIIRS NRT Flood (VCDWD) | Evidencia espacial / inundación | Pendiente de solicitud | ARCHIVO | Archivo NRT con Earthdata Login; ficha 403 | NASA abierto; confirmar licencia específica y registro |


### Plataformas (no son fuentes de datos)

| ID | Plataforma | Estado | Uso permitido |
| --- | --- | --- | --- |
| `PLAT-GEE` | Google Earth Engine | Pendiente de registro; no incorporada como fuente | Plataforma de cómputo/acceso a datasets de terceros sujeta a términos GEE (no comercial/gobierno gratis; comercial pago). Cada dataset conserva su licencia. |

## Fichas

### Lista blanca activa

#### `AR-SNIH` — Sistema Nacional de Información Hídrica (SNIH)

- **Categoría:** hidrometría / meteorología (histórica y cuasi tiempo real).
- **Origen / institución:** Secretaría de Infraestructura y Política Hídrica (SIPH/SsRH) y redes adheridas, Argentina.
- **Descripción breve:** Base de datos de estaciones hidrológicas y meteorológicas argentinas; series históricas consolidadas y registros telemáticos crudos.
- **Página web:** https://snih.hidricosargentina.gob.ar/ ; https://www.argentina.gob.ar/obras-publicas/recursos-hidricos/sistema-nacional-de-informacion-hidrica-0
- **API / documentación:** Sin API REST pública documentada. Consulta y descarga por formularios web (`filtros.aspx`, series por estación).
- **Contenido:** alturas, caudales, precipitaciones y demás parámetros hidrometeorológicos de la Red Hidrológica Nacional y redes adheridas; datos históricos validados y telemétricos sin validar.
- **Cobertura espacial / temporal:** Argentina; profundidad histórica variable según estación.
- **Cadencia:** histórica consolidada + transmisión telemétrica en tiempo cuasi real; actualización variable.
- **Formato / autenticación:** HTML/XLSX por estación; acceso anónimo sin credenciales.
- **Acceso:** público anónimo.
- **Medio de solicitud:** no aplica; consultas/confirmación de licencia a `snih@infraestructura.gob.ar`.
- **Licencia / términos:** https://snih.hidricosargentina.gob.ar/Terminos.aspx §7 permite cualquier utilización (incluido fin comercial), obras derivadas y distribución con condiciones de atribución, cita, fecha de actualización y mantenimiento del sentido original. La página Argentina.gob.ar menciona "licencia Creative Commons" sin versión.
- **Atribución requerida:** citar a la SIPH o al organismo responsable de la red; conservar metadatos de fuente, fecha de actualización y condiciones; explicitar fecha de última actualización.
- **Restricciones:** mantener el sentido original; no suprimir metadatos; sin API, requiere extracción web; advertencias de heterogeneidad de series y responsabilidad del usuario.
- **Compatibilidad PAMPI (`Apache-2.0` + `CC-BY-4.0`):** compatible con condiciones (términos permisivos; confirmar versión CC en HITL).
- **Evidencia:** https://snih.hidricosargentina.gob.ar/Terminos.aspx — `2026-12-31T00:41:13Z`, HTTP `200`, SHA-256 `7fbd7554506175ab34cb10a632b23abcc8227cb9d2e72b5777ce4d77caddc37e`; cita: "Se permite cualquier utilización de los datos... incluyendo una finalidad comercial, así como la creación de obras derivadas... obligación de reconocer, citar y/o enlazar a la entidad SIPH". Sitio `https://snih.hidricosargentina.gob.ar/` `2026-12-31T00:41:13Z` HTTP `200` (SHA-256 `2e01f552da4e32999e70cbdaff30e4624c4edabaf2c49e4a4e9383024761ca17`); `filtros.aspx` `2026-12-31T00:44:59Z` HTTP `200`.
- **Estado:** Lista blanca activa.
- **Modo de consumo:** `ARCHIVO`.
- **Observaciones:** el dato telemétrico es crudo y no validado (aviso del sitio): marcarlo como tal para `RNF-11`. Confirmar versión CC con SIPH; sin API pública, evaluar extracción responsable en Fase 1.

#### `GL-COPERNICUS-DEM` — Copernicus DEM GLO-30 (AWS Open Data / Copernicus)

- **Categoría:** DEM (modelo digital de superficie).
- **Origen / institución:** Programa Copernicus (UE/ESA); © DLR e.V. y Airbus Defence and Space GmbH; distribuido en AWS Open Data.
- **Descripción breve:** DEM global GLO-30 (30 m) en COG, con instancias GLO-90; acceso anónimo al bucket `copernicus-dem-30m`.
- **Página web:** https://registry.opendata.aws/copernicus-dem/ ; https://dataspace.copernicus.eu/
- **API / documentación:** bucket S3 anónimo `https://copernicus-dem-30m.s3.amazonaws.com/` (listado XML y GET de objetos); documentación de licencia en PDF (`Licence-COPDEM-30.pdf`).
- **Contenido:** superficies DSM GLO-30/GLO-90, COG GeoTIFF y capas auxiliares (EDM, FLM, HEM, WBM, metadatos XML).
- **Cobertura espacial / temporal:** global (GLO-30 Public con países aún no liberados); tesela piloto `S27_00_W059_00` verificada en bucket; estático.
- **Cadencia:** estática/versionada.
- **Formato / autenticación:** GeoTIFF COG vía HTTPS; anónimo en AWS; CDSE puede requerir registro/categoría para otras instancias.
- **Acceso:** público anónimo (AWS Open Data verificado).
- **Medio de solicitud:** no aplica para AWS; cuenta CDSE solo si se usan otras vías (https://documentation.dataspace.copernicus.eu/Registration.html).
- **Licencia / términos:** *Licence for Copernicus DEM instance COP-DEM-GLO-30-F Global 30m Full, Free & Open*: derechos de reproducción, distribución, comunicación pública y adaptación/ combinación; gratuita; obligaciones de aviso y no endoso.
- **Atribución requerida:** "© DLR e.V. 2010-2014 and © Airbus Defence and Space GmbH 2014-2018 provided under COPERNICUS by the European Union and ESA; all rights reserved."; si se modifica: "produced using Copernicus WorldDEM-30 © DLR e.V. ...". Añadir aviso de no responsabilidad de las entidades del programa.
- **Restricciones:** cumplir avisos; no sugerir endoso; GLO-30 Public puede omitir países no liberados; no confundir con WorldDEM-10.
- **Compatibilidad PAMPI (`Apache-2.0` + `CC-BY-4.0`):** compatible con condiciones (obligaciones de atribución específicas).
- **Evidencia:** licencia https://documentation.dataspace.copernicus.eu/APIs/SentinelHub/Data/DEM/resources/license/License-COPDEM-30.pdf — `2026-12-31T00:43:24Z`, HTTP `200`, SHA-256 `9cd37d37ea654bbcaf0a2e059e6a3a5b5f76072824d8dd860ccf274ada8951bd`; cita: "The Licensor grants to the User the following non-exclusive rights of use... reproduction; distribution; communication to the General Public; adaptation, modification and combination". Bucket `https://copernicus-dem-30m.s3.amazonaws.com/?list-type=2&max-keys=3` `2026-12-31T00:40:59Z` HTTP `200` (SHA-256 `7b006900d61126783aac2f977f91218aa257cd095d9b2fff13c0d19e50706524`); tesela `...S27_00_W059_00_DEM.tif` `2026-12-31T00:46:09Z` HTTP `206` (range 0-0, SHA-256 del byte `a83dd0ccbffe39d071cc317ddf6e97f5c6b1c87af91919271f9fa140b0508c6c`); EULA `https://copernicus-dem-30m.s3.amazonaws.com/.../INFO/eula_F.pdf` HTTP `200` (117,522 B).
- **Estado:** Lista blanca activa.
- **Modo de consumo:** `ARCHIVO`.
- **Observaciones:** fuente preferida para `SPIKE-04` frente a Mapzen/IGN por licencia clara y acceso anónimo; registrar obligatoriamente los avisos DLR/Airbus.

#### `GL-CHIRPS` — CHIRPS v2 / v3 (Climate Hazards Center)

- **Categoría:** precipitación (satélite + estaciones).
- **Origen / institución:** Climate Hazards Center, University of California, Santa Barbara (CHC/UCSB).
- **Descripción breve:** Dataset global de lluvia (~5 km) diaria/mensual y productos derivados; v2 en producción hasta dic-2026 y v3 ya disponible.
- **Página web:** https://www.chc.ucsb.edu/data/chirps ; https://www.chc.ucsb.edu/data/chirps3
- **API / documentación:** directorios HTTPS públicos: `https://data.chc.ucsb.edu/products/CHIRPS/v2.0/` (y subdirectorios); sin autenticación.
- **Contenido:** estimaciones de precipitación diaria/mensual, productos globales/regionales en GeoTIFF y otros formatos.
- **Cobertura espacial / temporal:** global (~5 km registrado en `FUENTES_DE_DATOS`); cobertura histórica y temporal según producto (v2 y v3).
- **Cadencia:** diaria/mensual (actualización continua); v2 cesa producción tras dic-2026; v3 disponible.
- **Formato / autenticación:** GeoTIFF (`.tif.gz`), directorios de descarga; acceso anónimo.
- **Acceso:** público anónimo verificado (listado 200 y descarga parcial HTTP 206).
- **Medio de solicitud:** no aplica.
- **Licencia / términos:** v2: dominio público con waiver de derechos (registrado en Creative Commons); v3: dominio público y CC-BY-4.0 según la página de CHIRPS3.
- **Atribución requerida:** citar el dataset y fuentes; CHC recomienda citación y DOI (v3: https://doi.org/10.15780/G2JQ0P).
- **Restricciones:** sin restricciones legales de redistribución; se recomienda atribución/citación; planificar migración a v3.
- **Compatibilidad PAMPI (`Apache-2.0` + `CC-BY-4.0`):** compatible.
- **Evidencia:** página CHIRPS — `2026-12-31T00:40:57Z`, HTTP `200`, SHA-256 `3be79ebe5d7811808fcb2a309594a336754066fb618197e8082a76fa99f85c09`; cita: "CHIRPS data is in the public domain as registered with Creative Commons". Directorio v2 `https://data.chc.ucsb.edu/products/CHIRPS/v2.0/global_daily/tifs/p05/2026/` `2026-12-31T00:42:17Z` HTTP `200` (SHA-256 `7de99b048ef777b957f4736a7cc10460b368fed616b57b72676d51e92b24b718`); archivo `chirps-v2.0.2026.01.01.tif.gz` `2026-12-31T00:44:56Z` HTTP `206` (rango 0-1023, SHA-256 parcial `41c262e0551105faad7194a1bead14cba808ec74209ac331c26c789b27702303`). Página v3 `https://www.chc.ucsb.edu/data/chirps3` `2026-12-31T00:42:20Z` HTTP `200` ("licensed under a Creative Commons Attribution 4.0 International License").
- **Estado:** Lista blanca activa.
- **Modo de consumo:** `ARCHIVO`.
- **Observaciones:** usar v2 solo hasta dic-2026; planificar v3 en `KB-013`; verificar DOI/citación en exportaciones.

#### `GL-DFO-FLOODRECORDS` — DFO Global Flood Records (Dartmouth Flood Observatory)

- **Categoría:** eventos históricos de inundación (base tabular/vectorial de registros).
- **Origen / institución:** Dartmouth Flood Observatory, University of Colorado (USA).
- **Descripción breve:** Registro global de grandes eventos de inundación (1985–2023 en v0.9.0) con atributos de fechas, área, causa, severidad e impacto; **no incluye polígonos de extensión de inundación**.
- **Página web:** https://floodobservatory.colorado.edu/wiki/FloodRecords
- **API / documentación:** página wiki con tabla y descarga vía Zenodo DOI https://doi.org/10.5281/zenodo.19288170 (v0.9.0, CSV/GPKG/CITATION/LICENSE).
- **Contenido:** número de evento, Glide, fechas, país, área afectada, fuente, causa, fatalidades, desplazados, severidad, índice de impacto.
- **Cobertura espacial / temporal:** global; enero 1985–diciembre 2023 (v0.9.0).
- **Cadencia:** dataset versionado (v0.9.0, mar-2026); el archivo "activo" se actualiza en la wiki.
- **Formato / autenticación:** CSV, GeoPackage, tabla HTML; acceso anónimo.
- **Acceso:** público anónimo.
- **Medio de solicitud:** no aplica; contacto `Kettner@Colorado.edu` (https://floodobservatory.colorado.edu/wiki/Contact).
- **Licencia / términos:** página FloodRecords declara CC0 1.0 (dedicación al dominio público, acceso/reutilización/redistribución sin restricciones); Zenodo lista CC0 1.0 y CC-BY-4.0.
- **Atribución requerida:** no obligatoria bajo CC0; se recomienda citar el dataset (DFO - Flood Observatory, 2026, Global Flood Records v0.9.0, DOI 10.5281/zenodo.19288171/19288170) y reconocer fuentes.
- **Restricciones:** sin restricciones declaradas; no confundir con los mapas de eventos (ver `BL-DFO-FLOODMAPS` en lista negra).
- **Compatibilidad PAMPI (`Apache-2.0` + `CC-BY-4.0`):** compatible.
- **Evidencia:** https://floodobservatory.colorado.edu/wiki/FloodRecords — `2026-12-31T00:43:34Z`, HTTP `200`, SHA-256 `fc23b601c46699ac64eeb58f779bf0e4e667f726ffa0a4598f5712fb7e43080b`; cita: "The data below is released under a Creative Commons Zero (CC0) public domain dedication, ensuring unrestricted access, reuse, and redistribution". Zenodo `https://doi.org/10.5281/zenodo.19288170` `2026-12-31T00:44:54Z` HTTP `200` (SHA-256 `bc9bab2a64f908b4b1d28f3dfa7f79a8e0e3efbd19cf700a092a8b9cad21b6ca`); contacto `https://floodobservatory.colorado.edu/wiki/Contact` `2026-12-31T00:43:35Z` HTTP `200`.
- **Estado:** Lista blanca activa.
- **Modo de consumo:** `ARCHIVO`.
- **Observaciones:** sirve para catálogo/estadística de eventos, **no** para manchas SAR de `DP-015`; los mapas de extensión no están disponibles públicamente (ver lista negra).

#### `GL-HYDROSHEDS-V2` — HydroSHEDS v2 Core

- **Categoría:** hidrografía (red de drenaje, cuencas, dirección/acumulación).
- **Origen / institución:** WWF / HydroSHEDS.
- **Descripción breve:** Red hidrográfica global v2 a 1 arc-segundo (~30 m), sucesora de HydroSHEDS v1; capas vectoriales y ráster.
- **Página web:** https://www.hydrosheds.org/products/hydrosheds-v2 ; https://www.hydrosheds.org/downloads-core-data-v2
- **API / documentación:** índice JSON público `https://data.hydrosheds.org/file/hydrosheds-v2/download-index.json?v=20260830`; documentación técnica PDF `HydroSHEDS_TechDoc_v2_0_0.pdf`; sin registro observado.
- **Contenido:** RIV (red de ríos), BAS (cuencas), DIR, ACC, ACA y otras capas; GeoTIFF y GPKG/GDB.
- **Cobertura espacial / temporal:** global y composites continentales (América del Sur listada en índice); v2r0 (2022), estática.
- **Cadencia:** estática/versionada.
- **Formato / autenticación:** GeoTIFF COG, GPKG, GDB zip; descarga HTTPS anónima (archivos de gran tamaño).
- **Acceso:** público anónimo (índice y documentación verificados; no se descargó archivo completo por tamaño).
- **Medio de solicitud:** no aplica; contacto vía https://www.hydrosheds.org/ ; se pide permiso escrito para redistribuir el dato original completo en otros sitios.
- **Licencia / términos:** CC-BY-4.0 (página del producto y TechDoc v2 §4.1); se solicita no redistribuir el dato completo en formato original sin permiso escrito.
- **Atribución requerida:** Lehner, B., Roth, A., Huber, M., Anand, M., Thieme, M. (2022), *Eos*, 103, https://doi.org/10.1029/2022EO220167; enlace a licencia CC-BY-4.0; indicar cambios realizados.
- **Restricciones:** no redistribuir datos originales completos en otros sitios; atribución y cambios; tamaño muy grande (procesar recortes).
- **Compatibilidad PAMPI (`Apache-2.0` + `CC-BY-4.0`):** compatible con condiciones.
- **Evidencia:** página del producto — `2026-12-31T00:41:10Z`, HTTP `200`, SHA-256 `3c529417776a5fecb9408e1e5d8785cf6bca874011c4d48eabebfb28853b2168`; cita: "The core products of HydroSHEDS v2 are freely available... distributed under a CC-BY 4.0 license". TechDoc `2026-12-31T00:43:23Z`, HTTP `200`, SHA-256 `d1a26b8bec211a8006c52ac98ae9177ef30707b637992324bbd2b841486cf879` (§4.1: CC-BY-4.0 + pedido de no redistribución íntegra); índice de descargas `2026-12-31T00:44:57Z`, HTTP `200`, SHA-256 `28a3b61e2c6ade29fc4e8eed5c409a6704b73dad36e80324ca2d90934aecba6d`.
- **Estado:** Lista blanca activa.
- **Modo de consumo:** `ARCHIVO`.
- **Observaciones:** reemplazo aprobado de HydroRIVERS v10 para el Grafo Hidrológico; pendiente descarga/procesamiento/umbral/re-benchmark (`SPIKE-03`). No publicar el dataset crudo completo.

#### `CAND-10` — ONS Brasil — Dados Hidráulicos por Reservatório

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
- **Estado:** **Lista blanca activa**.
- **Modo de consumo:** `ARCHIVO`.
- **Observaciones:** muy útil para dinámica de embalses aguas arriba y operación de Itaipú/Paraná; no reemplaza estaciones locales. Próximo paso: verificar zerodatum/equivalencia con cotas locales y cobertura de reservatórios de interés.

#### `CAND-21` — GEOGLOWS v2 — Pronóstico global de caudal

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
- **Estado:** **Lista blanca activa**.
- **Modo de consumo:** `API/OGC`.
- **Observaciones:** alternativa/complemento modular a Open-Meteo Flood/GloFAS (`DP-003`) con licencia más limpia y acceso directo; útil para `RF-02`/`RF-09` y reemplazo de proveedor único (`RD-02`). Próximo paso: evaluar IDs de río para la cuenca piloto y validar contra INA/observaciones antes de Fase 1.

#### `CAND-27` — NOAA GFS — Global Forecast System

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
- **Estado:** **Lista blanca activa**.
- **Modo de consumo:** `ARCHIVO`.
- **Observaciones:** insumo de pronóstico de precipitación para el motor 1D y escenarios; complementa SMN/ECMWF. Próximo paso: definir subsetting de variables disponibles y tamaño/caché para austeridad (`RNF-03`).

#### `CAND-30` — GPCC / DWD — Precipitación grillada global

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
- **Estado:** **Lista blanca activa**.
- **Modo de consumo:** `ARCHIVO`.
- **Observaciones:** útil para climatología, validación y tendencias; no reemplaza lluvia local. Próximo paso: registrar DOI y versión usados; incluir atribución exacta en exportaciones.

### Lista blanca condicional

#### `GL-CEMS-EMS` — Copernicus Emergency Management Service (On-Demand Mapping)

- **Categoría:** evidencia espacial / emergencias.
- **Origen / institución:** Comisión Europea — Copernicus EMS.
- **Descripción breve:** Productos cartográficos satelitales de emergencia (Rapid Mapping y Risk & Recovery Mapping) con coberturas de inundación y capas auxiliares.
- **Página web:** https://emergency.copernicus.eu/ ; https://mapping.emergency.copernicus.eu/activations/
- **API / documentación:** portal público y API pública de activaciones (`https://mapping.emergency.copernicus.eu/backend/dashboard-api/public-activations/`; sonda `2026-12-31T00:57:45Z` HTTP `200` sin autenticación, cuerpo `{"code":"Activation code parameter is mandatory"}`). Descarga de productos por portal; **no se descargó un producto público en esta corrida**.
- **Contenido:** productos de mapeo de inundaciones, extensión, capas accesorias; disponibles para activaciones concretas.
- **Cobertura espacial / temporal:** global según activaciones aprobadas; la cuenca piloto solo tendrá cobertura si existe activación.
- **Cadencia:** por evento/activación (no operación continua garantizada).
- **Formato / autenticación:** vectores/GeoJSON/PDF/GeoTIFF vía portal; productos públicos anónimos; datos restringidos requieren registro.
- **Acceso:** portal público anónimo; descarga de un producto concreto no verificada en esta corrida; productos restringidos requieren registro.
- **Medio de solicitud:** no aplica para productos públicos; las activaciones solo las solicitan usuarios autorizados; datos restringidos requieren registro en el portal.
- **Licencia / términos:** CEMS On-Demand Mapping Terms (rev. 2023-06-07): acceso libre, pleno y abierto; se permite reproducción, distribución, comunicación pública, adaptación y combinación; algunos datos restringidos por art. 53 del Reglamento (UE) 2021/696.
- **Atribución requerida:** informar fuente a destinatarios; aviso tipo "Generated using Copernicus Emergency Management Service information [Year]" (o "Contains modified..." si se adapta), conforme a la sección de términos.
- **Restricciones:** productos restringidos no públicos; no constituye alerta oficial; dependencia de activaciones.
- **Compatibilidad PAMPI (`Apache-2.0` + `CC-BY-4.0`):** compatible con condiciones (atribución; excluir datos restringidos).
- **Evidencia:** https://mapping.emergency.copernicus.eu/terms-and-conditions/ — `2026-12-31T00:43:28Z`, HTTP `200`, SHA-256 `a98339430f802ea412b266b63b9d31add0e8036c9ae9c1ec2741d0c47af450d8`; cita: "users are granted free access ... for the following purposes ... reproduction; distribution; communication to the public; adaptation, modification and combination". Portal `https://emergency.copernicus.eu/` `2026-12-31T00:40:49Z` HTTP `200` (SHA-256 `c7d20b86098f77301f534172ec61d0a25b86e9d90a3c80ffeff4a260536aa54c`); página de datos `https://emergency.copernicus.eu/data` `2026-12-31T00:43:29Z` HTTP `200` ("Access, visualise and download CEMS data for free"). API pública `https://mapping.emergency.copernicus.eu/backend/dashboard-api/public-activations/` `2026-12-31T00:57:45Z` HTTP `200` (49 B; SHA-256 `1fee0691a0e23855c9e78aacbc91a2890a8f33a7d9470d4423b108672df8df72`; cuerpo `{"code":"Activation code parameter is mandatory"}`, evidencia `evidence_qa.json`).
- **Estado:** Lista blanca condicional.
- **Modo de consumo:** `ARCHIVO`.
- **Observaciones:** portal y licencia verificados, pero **no se descargó un producto público de activación**; permanece condicional y con `include_in_exports=false` hasta verificar un producto descargable y trazable en Fase 1/`SPIKE-04`. No usar para `DP-015` si no hay activación sobre la cuenca; complementar con Sentinel-1/SAOCOM.
- **Reconciliación `SPIKE-09` (duplicado `CAND-22`):** evidencia de términos CEMS (`mapping.emergency.copernicus.eu/terms-and-conditions/` 200 `00:43:07Z`) y autorización de activaciones (`Only Authorised User can request the service`); se mantiene **Lista blanca condicional** con `include_in_exports=false` hasta verificar un producto público descargable. La propuesta previa de `SPIKE-09` como condicional coincide.

#### `AR-INA-SIYAH` — Instituto Nacional del Agua (INA) — SIyAH y GeoServer

- **Categoría:** hidrometría / pronóstico / alerta.
- **Origen / institución:** Instituto Nacional del Agua (INA), Subgerencia de Sistemas de Información y Alerta Hidrológico (SIyAH), Argentina.
- **Descripción breve:** Red nacional/federada de estaciones con alturas, caudales, precipitación, pronósticos y alertas de la Cuenca del Plata; API REST JSON y GeoServer WMS/WFS.
- **Página web:** https://www.argentina.gob.ar/ina ; https://www.ina.gob.ar/siyah/index.php ; https://alerta.ina.gob.ar/pub/mapa
- **API / documentación:** `https://alerta.ina.gob.ar/pub/datos/capabilities` (catálogo JSON); endpoints `/pub/datos/estaciones`, `/series`, `/datos`, `/seriesProno`; GeoServer WMS `https://alerta.ina.gob.ar/geoserver/ows?service=WMS&version=1.3.0&request=GetCapabilities` (200); UI `/geoserver/web/` devolvió 403 a cliente automatizado.
- **Contenido:** alturas/caudales/precipitación observados, pronósticos y alertas; capas geográficas de estaciones.
- **Cobertura espacial / temporal:** Cuenca del Plata y redes argentinas; profundidad variable por estación/serie.
- **Cadencia:** diaria/horaria según estación; pronósticos actualizados cada 3–6 h; reportes operativos diarios.
- **Formato / autenticación:** JSON REST + WMS/WFS; sin credenciales.
- **Acceso:** público anónimo.
- **Medio de solicitud:** no aplica para consulta; confirmación de términos/alcance de licencia a `alerta@ina.gob.ar` (contacto en `ina.gob.ar/siyah`).
- **Licencia / términos:** Argentina.gob.ar T&C: contenidos bajo CC-BY-4.0 salvo indicación contraria; `alerta.ina.gob.ar` muestra pie `©SIyAH-INA 2019` sin aviso CC explícito en API/GeoServer → alcance a confirmar.
- **Atribución requerida:** "Instituto Nacional del Agua (INA) — SIyAH"; enlazar a la fuente/licencia y señalar cambios.
- **Restricciones:** atribución; no usar en fusión/exportación hasta confirmar alcance de la licencia sobre la API; sin rate limits publicados.
- **Compatibilidad PAMPI (`Apache-2.0` + `CC-BY-4.0`):** compatible con condiciones (CC-BY-4.0 con atribución; confirmar subdominio).
- **Evidencia:** T&C Argentina.gob.ar — `2026-12-31T00:40:33Z`, HTTP `200`, SHA-256 `7ceedc544ee24ab8a6c1a27ad3712ce140a8c6910feeb2de548ee8348c78cbf9`; cita: "El Administrador licencia todos sus contenidos bajo la licencia Creative Commons Atribución 4.0 Internacional... excepto cuando se declare lo contrario". Catálogo API `https://alerta.ina.gob.ar/pub/datos/capabilities` `2026-12-31T00:40:31Z` HTTP `200` (SHA-256 `3590ba5c54467ddfe1b6972e783358550f3d735bf089fb528f2ca71904cde7ca`); GeoServer WMS `2026-12-31T00:45:59Z` HTTP `200` (SHA-256 `6c8ca0b43193e2e568113c928390fb468c6b774f7dcd34a6be0985bdc55da957`); `ina.gob.ar/siyah` `2026-12-31T00:40:33Z` HTTP `200`.
- **Estado:** Lista blanca condicional.
- **Modo de consumo:** `API/OGC`.
- **Observaciones:** clave para la cuenca piloto. Elevar consulta formal a INA para confirmar CC-BY-4.0 en `alerta.ina.gob.ar`; mientras tanto mantener `include_in_exports=false` (`SPIKE-02`). `seriesProno` vacío para Corrientes en prueba previa (limitación operativa). Pronósticos y alertas son orientativos y no sustituyen avisos oficiales de Defensa/Protección Civil/PNA/SMN (`RF-26`); exponer incertidumbre y no presentar datos crudos como deterministas (`RNF-12`).

#### `AR-PNA-ALTURAS` — Prefectura Naval Argentina — Alturas de ríos

- **Categoría:** hidrometría / alerta / umbrales.
- **Origen / institución:** Prefectura Naval Argentina (PNA), Argentina.
- **Descripción breve:** Tabla pública de alturas actuales e históricas por puerto, con estado y umbrales de alerta/evacuación; sin API JSON documentada.
- **Página web:** https://contenidosweb.prefecturanaval.gob.ar/alturas/index.php ; https://www.argentina.gob.ar/prefecturanaval/consulta-el-estado-de-los-rios
- **API / documentación:** sin API pública documentada; HTML con parámetros `?page=historico&tiempo=7&id=130` (histórico verificado).
- **Contenido:** altura del río por puerto, variación, estado (normal/alerta/evacuación/crece/baja), umbrales de alerta y evacuación, serie histórica.
- **Cobertura espacial / temporal:** puertos fluviales de Argentina y datos de Brasil/Uruguay; historial variable por puerto.
- **Cadencia:** registros cada 2–6 h; actualización del sitio varias veces al día.
- **Formato / autenticación:** HTML; acceso anónimo.
- **Acceso:** público anónimo.
- **Medio de solicitud:** no aplica para lectura; solicitud de autorización/aclaración de uso a `info@prefecturanaval.gob.ar` (página institucional Argentina.gob.ar/PNA).
- **Licencia / términos:** sin licencia explícita en el portal de alturas. Argentina.gob.ar/PNA tiene pie CC-BY-4.0 para contenidos de Argentina.gob.ar, pero los datos están en `contenidosweb.prefecturanaval.gob.ar` sin aviso legal; no se asume CC-BY para el tablero.
- **Atribución requerida:** citar "Prefectura Naval Argentina (PNA)" mientras se resuelve licencia.
- **Restricciones:** licencia pendiente; no redistribuir ni usar en fusión/exportaciones; mantener conector desactivado por defecto.
- **Compatibilidad PAMPI (`Apache-2.0` + `CC-BY-4.0`):** requiere revisión legal.
- **Evidencia:** https://contenidosweb.prefecturanaval.gob.ar/alturas/index.php — `2026-12-31T00:40:33Z`, HTTP `200`, SHA-256 `ec28dddaeb8677b66f7284ccc8d6bd4c6a68b4e0d4c60abd4e2a9a59618cc019`; cita: "FUENTES y ACLARACIONES: - Los datos de los hidrómetros argentinos son obtenidos por la Prefectura Naval Argentina..." (sin mención de licencia). Histórico `...?page=historico&tiempo=7&id=130` `2026-12-31T00:46:09Z` HTTP `200` (SHA-256 `5ff9d91d719b69e3...`, 477,530 B). Página Argentina.gob.ar `2026-12-31T00:40:34Z` HTTP `200`.
- **Estado:** Lista blanca condicional.
- **Modo de consumo:** `HTML/SPA`.
- **Observaciones:** bloqueante legal para fusión/exportación (`SPIKE-02`); solicitar autorización escrita a PNA vía `info@prefecturanaval.gob.ar`. Datos de Corrientes útiles para la cuenca piloto. Alturas/estados/umbrales son orientativos y pueden tener demora o revisión; no sustituyen alerta oficial de PNA/Defensa Civil (`RF-26`, `RNF-12`).

#### `AR-SMN-DATOS` — Servicio Meteorológico Nacional — Datos Abiertos

- **Categoría:** meteorología / pronóstico.
- **Origen / institución:** Servicio Meteorológico Nacional (SMN), Argentina.
- **Descripción breve:** Observaciones horarias y pronóstico a 5 días en archivos de texto de ancho fijo y catálogo DCAT; acceso por `ssl.smn.gob.ar`.
- **Página web:** https://www.smn.gob.ar/descarga-de-datos (bloqueado a curl con Cloudflare 403); catálogo https://monitoreo.datos.gob.ar/catalog/smn/data.json
- **API / documentación:** descargas `https://ssl.smn.gob.ar/dpd/descarga_opendata.php?file=observaciones/datohorarioYYYYMMDD.txt` y `...?file=pron5d/pronYYYYMMDD.txt`; catálogo DCAT JSON.
- **Contenido:** temperatura, humedad, viento, presión, precipitación; pronóstico de temperatura, viento, precipitación por pasos de 3 h a 5 días; estaciones.
- **Cobertura espacial / temporal:** Argentina; observación horaria y pronóstico diario; histórico por archivos diarios.
- **Cadencia:** observación horaria; pronóstico 5 días (archivo diario); actualización operativa.
- **Formato / autenticación:** TXT `latin-1` de ancho fijo; ZIP; acceso anónimo por User-Agent identificable.
- **Acceso:** público anónimo (vía `ssl.smn.gob.ar`).
- **Medio de solicitud:** no aplica para datos abiertos; aclaración de licencia y acceso al documento legal vía `smn@smn.gob.ar` (correo de la Disposición 25/2022). `PAD_legales.pdf` en `www3.smn.gob.ar` devolvió 403 a curl (no verificado).
- **Licencia / términos:** **contradictoria**: Disposición 25/2022 (política de datos SMN) declara CC-BY-2.5-AR para datos Abiertos y Públicos; el catálogo DCAT declara `Open Database License (ODbL) v1.0` con `rights` al PDF legal; el RSS CAP declara CC-BY-4.0. Requiere definición formal.
- **Atribución requerida:** atribuir al SMN como fuente; enlazar licencia; indicar cambios (según política).
- **Restricciones:** pendiente definir ODbL vs CC; tasa/User-Agent; no exportar/fusionar hasta aclaración; no automatizar JWT de SAT.
- **Compatibilidad PAMPI (`Apache-2.0` + `CC-BY-4.0`):** requiere revisión legal (la política CC-BY-2.5-AR sería compatible con atribución; ODbL impone share-alike).
- **Evidencia:** Disposición 25/2022 `https://servicios.infoleg.gob.ar/infolegInternet/anexos/360000-364999/361173/disp25.pdf` — `2026-12-31T00:40:37Z`, HTTP `200`, SHA-256 `47969d8bdc4dea8dbb4ab0e135996833eba3d416445aa2d798bee0eeb24ed5aa`; cita: "el SMN comparte sus contenidos bajo la licencia Creative Commons Atribución 2.5 Argentina". Catálogo `https://monitoreo.datos.gob.ar/catalog/smn/data.json` `2026-12-31T00:40:34Z` HTTP `200` (SHA-256 `79911e3d90224e30c33902a769c144438186744c3507ef9587868e773f976e41`; `"license": "Open Database License (ODbL) v1.0"`). Observación `datohorario20261229.txt` `2026-12-31T00:42:16Z` HTTP `200` (190,128 B; SHA-256 `70d91190b1920233fe8879d0a09d7b0a4cf0224e4370db927ed55dcf4e31334d`); pronóstico `pron20261230.txt` `2026-12-31T00:42:17Z` HTTP `200` (341,866 B; SHA-256 `77716411ee8b03edf19072a38c555616d162c6753f2ac4a387c9d95cc3a1e093`). `www.smn.gob.ar/descarga-de-datos` `2026-12-31T00:40:34Z` HTTP `403` (Cloudflare; no se intentó bypass).
- **Estado:** Lista blanca condicional.
- **Modo de consumo:** `ARCHIVO`.
- **Observaciones:** el archivo del día corriente (`datohorario20261230.txt`) devolvió "El archivo no existe" a las 00:40 UTC; usar el día anterior como en `SPIKE-02`. Enviar consulta formal al SMN para resolver licencia y obtener `PAD_legales.pdf`.

#### `AR-SMN-SINARAME` — SMN/SINARAME — Imágenes de radar

- **Categoría:** meteorología / radar.
- **Origen / institución:** Sistema Nacional de Radares Meteorológicos (SINARAME), Subsecretaría de Recursos Hídricos / SMN, Argentina.
- **Descripción breve:** Imágenes y mosaicos de radares meteorológicos argentinos en visor público; capa de apoyo, no pronóstico ni alerta oficial.
- **Página web:** https://www.argentina.gob.ar/obras-publicas/recursos-hidricos/sistema-nacional-de-radares-meteorologicos-sinarame/imagenes ; https://radares.hidricosargentina.gob.ar/
- **API / documentación:** visor web público (radares SSRH); SMN `/radar` devolvió HTTP `403` a cliente automatizado; sin API JSON pública documentada verificada en esta corrida.
- **Contenido:** imágenes de reflectividad, mosaicos regionales/nacionales; frames por radar.
- **Cobertura espacial / temporal:** Argentina; cobertura según radar; RMA4 Resistencia listado en visor.
- **Cadencia:** actualización periódica por frame (no medida en esta corrida).
- **Formato / autenticación:** imágenes/visor web; acceso anónimo.
- **Acceso:** público anónimo (visor SSRH y página Argentina.gob.ar); portal SMN bloqueado a automatización.
- **Medio de solicitud:** no aplica para visualización; confirmar términos/descarga programática con SSRH/SMN vía `smn@smn.gob.ar` o contacto institucional de Argentina.gob.ar.
- **Licencia / términos:** página SINARAME en Argentina.gob.ar con pie CC-BY-4.0; subdominio `radares.hidricosargentina.gob.ar` sin aviso de licencia propio. Descargo: no constituye pronóstico ni alerta oficial.
- **Atribución requerida:** citar SINARAME/SSRH; no presentar como alerta oficial.
- **Restricciones:** imágenes sin API estable; no usar como fuente de alerta; confirmar términos del subdominio.
- **Compatibilidad PAMPI (`Apache-2.0` + `CC-BY-4.0`):** compatible con condiciones (CC-BY-4.0 en página Argentina.gob.ar; confirmar subdominio).
- **Evidencia:** página Argentina.gob.ar SINARAME — `2026-12-31T00:40:36Z`, HTTP `200`, SHA-256 `f3dc65ab11bba69887b094bd00eff557c0e5e2e8da64bd9eba02c9168742e7eb`; pie: "Los contenidos de Argentina.gob.ar están licenciados bajo Creative Commons Atribución 4.0 Internacional". Visor `https://radares.hidricosargentina.gob.ar/` `2026-12-31T00:43:22Z` HTTP `200` (SHA-256 `5e9680a072ed42f581c3e4eb820a3da5e39059e3abe8071705fb64503ac5b08d`); `www.smn.gob.ar/radar` `2026-12-31T00:40:36Z` HTTP `403`.
- **Estado:** Lista blanca condicional.
- **Modo de consumo:** `HTML/SPA`.
- **Observaciones:** usar solo como capa visual de apoyo si se confirma licencia/descarga; no sustituye alertas oficiales (`RF-26`).

#### `AR-AIC` — Autoridad Interjurisdiccional de las Cuencas (AIC)

- **Categoría:** hidrometría / pronóstico / alerta regional.
- **Origen / institución:** AIC — cuencas de los ríos Limay, Neuquén y Negro (Neuquén, Río Negro, Buenos Aires y Estado Nacional).
- **Descripción breve:** Red hidrometeorológica y pronósticos de la Patagonia norte; datos por estación en portal web y publicaciones periódicas.
- **Página web:** https://www.aic.gob.ar/sitio/home ; estaciones https://www.aic.gob.ar/sitio/laaic
- **API / documentación:** sin API pública documentada; páginas HTML de estaciones (`/Sitio/estaciones-detalle?...`) y publicaciones; botón "Pedir datos".
- **Contenido:** altura de río/lago, caudal medio diario, precipitación, temperatura, pronósticos e informes hidrometeorológicos.
- **Cobertura espacial / temporal:** cuencas Limay, Neuquén y Negro (~140.000 km² según AIC); fuera de la cuenca piloto.
- **Cadencia:** valores diarios (caudal medio diario) y reportes/publicaciones periódicas según páginas de estación; frecuencia de telemetría no verificada en esta corrida.
- **Formato / autenticación:** HTML/PDF; acceso anónimo; sin API.
- **Acceso:** público anónimo.
- **Medio de solicitud:** formulario de contacto https://www.aic.gob.ar/sitio/contacto.aspx ; "Pedir datos" en estación.
- **Licencia / términos:** https://www.aic.gob.ar/sitio/terminos-condiciones permite reproducir/copiar manteniendo orden, contenido y características, identificando fecha de emisión y AIC como fuente (logo y nombre); no autoriza explícitamente obras derivadas ni redistribución comercial.
- **Atribución requerida:** identificar fecha de emisión y AIC como fuente (logotipo y nombre).
- **Restricciones:** no alterar contenido; sin autorización explícita para derivados/comercial; sin API; no usar en exportaciones hasta autorización.
- **Compatibilidad PAMPI (`Apache-2.0` + `CC-BY-4.0`):** requiere revisión legal (términos limitados).
- **Evidencia:** términos https://www.aic.gob.ar/sitio/terminos-condiciones.aspx — `2026-12-31T00:43:23Z`, HTTP `200`, SHA-256 `2446fca3a74bf44e5d6940a1ec7aa63642e7299fea999aed562e11688f59803c`; cita: "La información publicada en esta página puede ser reproducida o copiada mientras sean mantenidos el orden, contenido del texto... y se identifiquen claramente la fecha de emisión y la AIC como fuente". Datos `2026-12-31T00:41:20Z` HTTP `200` (SHA-256 `375baa9452e7b9ea...`); contacto `2026-12-31T00:43:23Z` HTTP `200`.
- **Estado:** Lista blanca condicional.
- **Modo de consumo:** `HTML/SPA`.
- **Observaciones:** fuente potencial para extensibilidad a cuencas patagónicas (`RD-04`/`RNF-04`), no para v1.0 piloto; pedir autorización si se integra. Pronósticos/alertas orientativos y con incertidumbre; no sustituyen avisos oficiales de Defensa/Protección Civil ni organismos competentes (`RF-26`, `RNF-12`).

#### `AR-APA-CHACO` — Administración Provincial del Agua (Chaco) — Mapa Hidrometeorológico

- **Categoría:** hidrometeorología / riesgo hídrico provincial.
- **Origen / institución:** Administración Provincial del Agua (APA), Provincia del Chaco, Argentina.
- **Descripción breve:** Visor público provincial con reportes de precipitación, altura de ríos, pronóstico, alertas, estaciones SMN/Chaco, radar y zonificación de riesgo hídrico (Res. 121/14 y 303/17).
- **Página web:** https://mapas.apachaco.gob.ar/
- **API / documentación:** visor web (HTML/JS) público; capas públicas e internas con login; sin API abierta documentada localizada.
- **Contenido:** precipitaciones, alturas de ríos, cuencas, pronóstico, alertas SMN, zonificación de riesgo por precipitaciones y crecidas, estaciones meteorológicas, radar, indicadores APA.
- **Cobertura espacial / temporal:** Provincia de Chaco / Área Metropolitana Gran Resistencia; reportes vigentes e históricos.
- **Cadencia:** reportes periódicos por evento/diarios (no medida).
- **Formato / autenticación:** HTML/JS; visualización anónima; capas privadas requieren usuario.
- **Acceso:** público anónimo (visor).
- **Medio de solicitud:** consulta a APA Chaco vía directorio oficial https://mapadelestado.chaco.gob.ar/dependencia/ver/1368 (`apa@chaco.gob.ar`, `apa.presidente@chaco.gob.ar`, teléfono de oficina).
- **Licencia / términos:** no se encontraron términos/licencia en el visor; sin autorización explícita para reutilización/derivación.
- **Atribución requerida:** citar APA Chaco y fecha del reporte mientras se obtenga autorización.
- **Restricciones:** sin licencia; no redistribuir/derivar; capas internas privadas fuera de alcance; no es alerta oficial sustituta de Defensa Civil.
- **Compatibilidad PAMPI (`Apache-2.0` + `CC-BY-4.0`):** requiere revisión legal.
- **Evidencia:** visor `https://mapas.apachaco.gob.ar/` — `2026-12-31T00:41:21Z`, HTTP `200`, SHA-256 `a57538dc9ee9d4eb29112b88617c37a1615c80d2aaf703d27d8040c2252a15b5`; contenido muestra "Administración Provincial del Agua" y capas "Zonificación de Riesgo Hídrico: Res. 121/14... Res. 303/17". Directorio oficial `https://mapadelestado.chaco.gob.ar/dependencia/ver/1368` `2026-12-31T00:44:58Z` HTTP `200` (SHA-256 `0e1d2f10b967e4ffeb1b404b3e77bdd27822c364ef8d630404d92c66cfe68a5e`; `apa@chaco.gob.ar`). `www.apachaco.gob.ar` `2026-12-31T00:41:21Z` HTTP `404` (probaron dominio alternativo).
- **Estado:** Lista blanca condicional.
- **Modo de consumo:** `API/OGC`.
- **Observaciones:** muy relevante para la cuenca piloto (`DP-001`): solicitar oficialmente capas GeoJSON/PMTiles y autorización de uso/derivación. La app `elnino.ptpchaco.org.ar` es de terceros no oficiales y no se considera fuente.
- **Reconciliación `SPIKE-09` (duplicado `CAND-01`):** `SPIKE-09` confirmó endpoints JSON públicos anónimos (`/public/estaciones/chaco_datos` 200 `2026-12-31T00:49:48Z`, `/public/indicadores-alerta/reportes/vigente` 200 `00:49:49Z`) y el canal de acceso a la información; se mantiene **Lista blanca condicional** con `include_in_exports=false` hasta confirmación de licencia/uso. La propuesta previa de `SPIKE-09` como pendiente se reconcilia por existir acceso público directo, sin habilitar uso/exportación.

#### `AR-IGN` — Instituto Geográfico Nacional (IGN) — MDE, geoide y geoservicios

- **Categoría:** DEM / geodesia / cartografía.
- **Origen / institución:** Instituto Geográfico Nacional (IGN), República Argentina.
- **Descripción breve:** MDE-Ar v2.1 (30 m), MDE/MDT 5 m, modelo GEOIDE-Ar16 y servicios OGC WMS/WFS para la base geoespacial nacional.
- **Página web:** https://www.ign.gob.ar/ ; datos abiertos https://www.ign.gob.ar/area-institucional/datos-abiertos
- **API / documentación:** WMS `https://wms.ign.gob.ar/geoserver/ows?service=wms&version=1.3.0&request=GetCapabilities` (200); WFS equivalente (200); páginas de Geodesia/Geoide-Ar16/MDE.
- **Contenido:** MDE-Ar v2.1 30 m (combinación SRTM+ALOS según sitio), MDE/MDT 5 m, GEOIDE-Ar16, capas base y geoservicios; soporte para `DP-007` (datum vertical).
- **Cobertura espacial / temporal:** Argentina continental; estático/actualizaciones periódicas.
- **Cadencia:** estática/versionada y servicios web.
- **Formato / autenticación:** GeoTIFF/descargas y WMS/WFS; acceso anónimo.
- **Acceso:** público anónimo.
- **Medio de solicitud:** no aplica para descargas públicas; consultas a `contacto@ign.gob.ar` (términos) o `ventas@ign.gob.ar` (productos).
- **Licencia / términos:** https://www.ign.gob.ar/descargas/tyc1.html y `tyc3.html`: citar "FUENTE: Instituto Geográfico Nacional de la República Argentina"; no alterar metadatos; no sugerir endoso; compartir de manera libre y gratuita; uso comercial permitido solo en obras derivadas donde la información sea insumo de un nuevo producto; indicar fecha de datos originales en derivados; se permite copia/difusión/modificación/adaptación/combinación sin desnaturalizar el sentido.
- **Atribución requerida:** "FUENTE: Instituto Geográfico Nacional de la República Argentina" + fecha de datos originales en derivados; conservar metadatos.
- **Restricciones:** no uso comercial de datos sin transformar; compartir libre y gratuito; no endoso; verificar si `tyc1` aplica a MDE-Ar/GEOIDE-Ar16.
- **Compatibilidad PAMPI (`Apache-2.0` + `CC-BY-4.0`):** compatible con condiciones (términos propios; no es CC-BY estándar).
- **Evidencia:** términos https://www.ign.gob.ar/descargas/tyc1.html — `2026-12-31T00:45:18Z`, HTTP `200`, SHA-256 `702e96596719d95c773d67112f43f8e19c304e5036a8d3941b357393436fde31`; cita: "Debe citarse la fuente... 'FUENTE: Instituto Geográfico Nacional de la República Argentina'... Los datos descargados deben compartirse de manera libre y gratuita". PDF de términos `https://riesgo.ign.gob.ar/pdf/Terminos-y-condiciones-de-uso-IGN.pdf` `2026-12-31T00:45:18Z` HTTP `200` (SHA-256 `486bbdf3bed6e4ba...`); WMS `https://wms.ign.gob.ar/geoserver/ows?service=wms&version=1.3.0&request=GetCapabilities` `2026-12-31T00:44:51Z` HTTP `200` (SHA-256 `c73f1d10dcf7f86a...`); datos abiertos `2026-12-31T00:43:37Z` HTTP `200`.
- **Estado:** Lista blanca condicional.
- **Modo de consumo:** `API/OGC`.
- **Observaciones:** confirmar con IGN qué `tyc` aplica a MDE-Ar y GEOIDE-Ar16; útil como alternativa nacional a Copernicus DEM y para `DP-007`.

#### `GL-OPENMETEO-FLOOD` — Open-Meteo Flood API

- **Categoría:** pronóstico externo (caudal derivado de GloFAS).
- **Origen / institución:** Open-Meteo (servicio); datos subyacentes de modelos GloFAS/Copernicus.
- **Descripción breve:** API REST JSON de caudal de ríos histórico y pronosticado por latitud/longitud; sin API key para uso no comercial.
- **Página web:** https://open-meteo.com/en/terms
- **API / documentación:** `https://flood-api.open-meteo.com/v1/flood?latitude=...&longitude=...&daily=river_discharge` (JSON); términos en `/en/terms`.
- **Contenido:** caudal `m³/s` diario (GloFAS), hindcast y pronóstico; variables adicionales de otras APIs.
- **Cobertura espacial / temporal:** global (grilla GloFAS); ventana histórica reciente y pronóstico diario.
- **Cadencia:** diaria.
- **Formato / autenticación:** JSON REST; anónimo para uso no comercial; límites 10.000 llamadas/día, 5.000/hora, 600/minuto.
- **Acceso:** público anónimo (restricciones).
- **Medio de solicitud:** no aplica para uso no comercial; condiciones y opciones comerciales en https://open-meteo.com/en/terms.
- **Licencia / términos:** datos CC-BY-4.0; API gratuita solo uso no comercial; límites de tasa; atribución.
- **Atribución requerida:** atribución Open-Meteo/Copernicus según términos y condiciones de licencia.
- **Restricciones:** no comercial; límites; sin SLA; reemplazo modular por GloFAS directo (`DP-003`).
- **Compatibilidad PAMPI (`Apache-2.0` + `CC-BY-4.0`):** compatible con condiciones (no comercial + atribución + límites).
- **Evidencia:** términos `https://open-meteo.com/en/terms` — `2026-12-31T00:40:38Z`, HTTP `200`, SHA-256 `66a4f08a9882b815128bae4d139aa57bd33969ff558500cb639eb80169f1c34c`; cita: "You may only use the free API services for non-commercial purposes. You accept to the CC-BY 4.0 licence... Less than 10'000 API calls per day, 5'000 per hour and 600 per minute". API `https://flood-api.open-meteo.com/v1/flood?...` `2026-12-31T00:40:38Z` HTTP `200` (310 B; SHA-256 `39605477c9ddc112...`).
- **Estado:** Lista blanca condicional (habilitada para uso/exportación no comercial con restricciones propagadas según `SPIKE-02`/`DP-003`).
- **Modo de consumo:** `API/OGC`.
- **Observaciones:** la clasificación condicional refleja la restricción no comercial y los límites de tasa, **no un bloqueo nuevo**: sigue siendo el único exportable verificado de `SPIKE-02` con `license_verified=true`, atribución y `use_restrictions` propagadas (`uso_no_comercial`, límites). Si el uso deviene comercial o no se respetan límites/atribución, deshabilitar y migrar a GloFAS directo (`DP-003`).

#### `GL-GLOFAS` — Global Flood Awareness System (GloFAS) / CEMS-Flood

- **Categoría:** pronóstico hidrológico global.
- **Origen / institución:** Copernicus Emergency Management Service (CEMS) / ECMWF.
- **Descripción breve:** Pronósticos y reanálisis hidrológicos globales; WMS público y descarga de series/NetCDF vía CEMS Early Warning Data Store (EWDS).
- **Página web:** https://global-flood.emergency.copernicus.eu/ ; https://ewds.climate.copernicus.eu/
- **API / documentación:** WMS público `https://ows.globalfloods.eu/glofas-ows/ows.py?SERVICE=WMS&VERSION=1.3.0&REQUEST=GetCapabilities` (200); EWDS dataset `cems-glofas-forecast`; guía de descarga en Confluence CEMS.
- **Contenido:** caudal fluvial, pronósticos 15 días/estacionales, reanálisis, reporting points, mapas de peligro/impacto rápido; NetCDF y mapas.
- **Cobertura espacial / temporal:** global; cobertura temporal según dataset (reanálisis/forecast).
- **Cadencia:** ciclos diarios de pronóstico según GloFAS/CEMS (no medida).
- **Formato / autenticación:** WMS XML/PNG anónimo; NetCDF/descarga EWDS con cuenta ECMWF (registro).
- **Acceso:** WMS público anónimo; descarga masiva con registro gratuito ECMWF.
- **Medio de solicitud:** registro en EWDS https://ewds.climate.copernicus.eu/ ; guía https://confluence.ecmwf.int/spaces/CEMS/pages/242067437/EWDS+-+How+to+Download ; soporte por ticket ECMWF para operación crítica.
- **Licencia / términos:** CEMS-FLOODS datasets licence rev. 1: acceso gratuito para reproducción, distribución, comunicación pública, adaptación y combinación; algunos datos restringidos requieren registro (art. 12 Reg. 1159/2013); términos EWDS exigen registro previo para descarga.
- **Atribución requerida:** "Generated using Copernicus Emergency Management Service information [Year]" o "Contains modified Copernicus Emergency Management Service information [Year]" según corresponda.
- **Restricciones:** datos restringidos no públicos; registro; no es alerta oficial; sin garantía; respetar avisos.
- **Compatibilidad PAMPI (`Apache-2.0` + `CC-BY-4.0`):** compatible con condiciones (atribución; excluir/restringir datasets restringidos).
- **Evidencia:** licencia `https://ewds.climate.copernicus.eu/licences/cems-floods` — `2026-12-31T00:40:41Z`, HTTP `200`, SHA-256 `82760a2ad3c48b2d988054006a8cd62e6dc7a41252f043934ba82f17e962a49e`; cita: "users are granted free access ... reproduction; distribution; communication to the public; adaptation, modification and combination". Términos EWDS `https://ewds.climate.copernicus.eu/disclaimer-privacy` `2026-12-31T00:40:47Z` HTTP `200` (SHA-256 `ebbee97c5a4e9ac7...`; "Download of Content requires prior registration"). WMS `https://ows.globalfloods.eu/glofas-ows/ows.py?SERVICE=WMS&VERSION=1.3.0&REQUEST=GetCapabilities` `2026-12-31T00:44:47Z` HTTP `200` (161,869 B; SHA-256 `af5ede773a5d2a7d...`). Guía de descarga `2026-12-31T00:46:50Z` HTTP `200`.
- **Estado:** Lista blanca condicional.
- **Modo de consumo:** `API/OGC`.
- **Observaciones:** reemplazo directo de Open-Meteo (`DP-003`); WMS ya público; para series/NetCDF se requiere registro gratuito ECMWF (no creado en esta corrida). Verificar cobertura local del modelo hidrológico antes de usar en la cuenca piloto.

#### `GL-MAPZEN-TERRAIN` — Mapzen Terrain Tiles / Terrarium (AWS Open Data)

- **Categoría:** DEM / pendiente proxy.
- **Origen / institución:** Mapzen/Tilezen (Linux Foundation) en AWS Open Data; datos fuente de USGS (SRTM/GMTED2010/3DEP), NOAA (ETOPO1) y otros según región.
- **Descripción breve:** Teselas de elevación PNG Terrarium globales; usadas solo en PoC `SPIKE-03`.
- **Página web:** https://registry.opendata.aws/terrain-tiles/
- **API / documentación:** S3 público `https://s3.amazonaws.com/elevation-tiles-prod/terrarium/{z}/{x}/{y}.png`; atribución en `https://raw.githubusercontent.com/tilezen/joerd/master/docs/attribution.md`.
- **Contenido:** elevación codificada Terrarium PNG; pendiente aproximada z10 (~150 m/px según `SPIKE-03`).
- **Cobertura espacial / temporal:** global; estática (no versionado uniforme).
- **Cadencia:** estática.
- **Formato / autenticación:** PNG vía HTTPS; anónimo.
- **Acceso:** público anónimo (tesela z10 verificada HTTP 200).
- **Medio de solicitud:** no aplica.
- **Licencia / términos:** sin licencia única; `attribution.md` exige atribución por fuente y remite a `data-sources.md`/licencias de cada proveedor; créditos USGS para SRTM/GMTED2010/3DEP y NOAA ETOPO1.
- **Atribución requerida:** incluir bloque de atribución de Mapzen y proveedores aplicables por región; cita de acceso sugerida en `SPIKE-03`.
- **Restricciones:** verificar créditos/condiciones por país; evitar uso productivo si hay alternativa con licencia clara; atribución obligatoria.
- **Compatibilidad PAMPI (`Apache-2.0` + `CC-BY-4.0`):** compatible con condiciones (atribución por fuente); requiere revisión si se usa en producción.
- **Evidencia:** `https://registry.opendata.aws/terrain-tiles/` — `2026-12-31T00:41:12Z`, HTTP `200`, SHA-256 `3705b787fbfac867f0b2462bb4249c19c7eff32a4cf86482473e5fce3c457a3e`; `attribution.md` `2026-12-31T00:41:12Z` HTTP `200` (SHA-256 `2ce4d3414b4592d17ad56a5af57feb480686ddcfb0a3e4ea0b566d28cde13567`; "Attribution is required for many terrain tile data providers..."); tesela `terrarium/10/313/671.png` `2026-12-31T00:41:12Z` HTTP `200` (37,233 B; SHA-256 `22efc0cab7465514...`).
- **Estado:** Lista blanca condicional.
- **Modo de consumo:** `ARCHIVO`.
- **Observaciones:** usar solo como respaldo de PoC; en `SPIKE-04` preferir Copernicus DEM (activa) o IGN (condicional).

#### `GL-OSM` — OpenStreetMap / Overpass API (defensas y elementos urbanos)

- **Categoría:** hidrografía urbana / defensas / cartografía base.
- **Origen / institución:** OpenStreetMap Foundation y colaboradores.
- **Descripción breve:** Datos geográficos abiertos, incluidas defensas, canales, cursos de agua y elementos urbanos; consulta vía Overpass API.
- **Página web:** https://www.openstreetmap.org/copyright ; https://overpass-api.de/
- **API / documentación:** Overpass API `https://overpass-api.de/api/status` (200); API OSM; sin clave.
- **Contenido:** geometrías y etiquetas OSM (barreras/defensas, waterway, flood/prone tags, asentamientos, vialidad).
- **Cobertura espacial / temporal:** global; Argentina; actualización continua por comunidad.
- **Cadencia:** continua; consultas puntuales.
- **Formato / autenticación:** XML/JSON Overpass, PBF; acceso anónimo con uso justo.
- **Acceso:** público anónimo.
- **Medio de solicitud:** no aplica.
- **Licencia / términos:** ODbL 1.0 para la base de datos; atribución "© OpenStreetMap contributors" y enlace a ODbL; share-alike para bases derivadas; documentación del sitio CC BY-SA 2.0.
- **Atribución requerida:** "© OpenStreetMap contributors", indicar licencia ODbL y cambios.
- **Restricciones:** share-alike de bases derivadas; respetar políticas de uso de Overpass; no descargas masivas sin planificar; **gate de fusión/exportación: `include_in_exports=false` hasta diseño legal ODbL/base separada y aprobación HITL**.
- **Compatibilidad PAMPI (`Apache-2.0` + `CC-BY-4.0`):** compatible con condiciones; requiere diseño legal por ODbL share-alike (mantener base separada y atribuir) y permanece bloqueada para fusión/exportación hasta aprobación HITL.
- **Evidencia:** `https://www.openstreetmap.org/copyright` — `2026-12-31T00:41:18Z`, HTTP `200`, SHA-256 `3f991b932bef199aa5df4d26d912913dba17b9c21bb92c9f50469c14ed6d3c12`; cita: "OpenStreetMap is open data, licensed under the Open Data Commons Open Database License (ODbL) by the OpenStreetMap Foundation". Overpass status `https://overpass-api.de/api/status` `2026-12-31T00:41:19Z` HTTP `200` (SHA-256 `48815ee94a7c2fe2...`).
- **Estado:** Lista blanca condicional.
- **Modo de consumo:** `API/OGC`.
- **Observaciones:** usado en `DP-015` para máscaras OSM/manuales de defensas; **no habilitado para fusión/exportación (`include_in_exports=false`)** hasta resolver diseño legal ODbL/share-alike con base separada; documentar atribución y consultar límites de uso de Overpass en Fase 2.

#### `CAND-04` — CEDEI Chaco — Estaciones Meteorológicas del Chaco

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
- **Estado:** **Lista blanca condicional**.
- **Modo de consumo:** `HTML/SPA`.
- **Observaciones:** fuente local muy relevante para lluvia/estado de suelo en Chaco; complementa SMN/APA. Bloqueante menor: confirmar alcance legal del JSON-LD y condiciones de registro para históricos; sin API formal, el conector deberá documentar extracción estable o solicitar API.

#### `CAND-07` — ANA Brasil — HidroWeb y API HidroWebService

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
- **Estado:** **Lista blanca condicional** (portal abierto anónimo; API pendiente de registro/autorización).
- **Modo de consumo:** `API/OGC`.
- **Observaciones:** prioridad alta para aguas arriba del Paraná (Brasil). Usar inicialmente Portal de Dados Abertos/HidroWeb; API queda bloqueada hasta evaluar si PAMPI puede solicitar acceso con CPF/CNPJ o vía institución aliada. No se probó token ni se creó cuenta.

#### `CAND-18` — INUMET Uruguay — Catálogo de Datos Abiertos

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
- **Estado:** **Lista blanca condicional**.
- **Modo de consumo:** `ARCHIVO`.
- **Observaciones:** útil para lluvia/temperatura en cuenca del Uruguay y como comparación regional; cobertura de estaciones seleccionadas puede ser insuficiente para la cuenca piloto chaqueña. Verificar en el catálogo los datasets de precipitación y viento y su cobertura temporal exacta.

#### `CAND-19` — DINAGUA Uruguay — Observatorio Hidrológico Nacional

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
- **Estado:** **Lista blanca condicional** (datos históricos abiertos; acceso actual pendiente de verificación).
- **Modo de consumo:** `ARCHIVO`.
- **Observaciones:** valor limitado para la cuenca piloto chaqueña, alto para cobertura Uruguay/Cuenca del Plata. Revisar si hay API/visor accesible desde red de PAMPI y si la licencia DAG cubre datos actuales; no usar históricos 2017–2019 como operativos.

#### `CAND-24` — JRC Global Surface Water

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
- **Estado:** **Lista blanca condicional**.
- **Modo de consumo:** `API/OGC`.
- **Observaciones:** útil para línea base de agua permanente/estacional, máscaras y validación de inundación histórica (`DP-015`), no para monitoreo NRT. Próximo paso: recortar teselas de la cuenca piloto y documentar versión/atribución.
- **Reconciliación `SPIKE-09` (duplicado `CAND-26`):** evidencia de copyright y consulta Overpass (`openstreetmap.org/copyright` 200 `00:43:16Z`; consulta mínima 200 `00:46:06Z`) confirma ODbL 1.0 y share-alike; se mantiene **Lista blanca condicional** con `include_in_exports=false` hasta diseño legal/base separada. No es compatible directo con `CC-BY-4.0` para bases derivadas.

### Pendientes de solicitud

#### `AR-SMN-SAT` — SMN — Sistema de Alerta Temprana (CAP)

- **Categoría:** alerta institucional.
- **Origen / institución:** Servicio Meteorológico Nacional (SMN), Argentina.
- **Descripción breve:** Alertas, advertencias y avisos a corto plazo en formato CAP/XML y visor web; requiere acceso confiable vía RSS/CAP o acuerdo con SMN.
- **Página web:** https://www.smn.gob.ar/alertas (403 a curl); RSS https://ssl.smn.gob.ar/feeds/CAP/rss_alertaCAP_nuevo.xml
- **API / documentación:** RSS CAP oficial accesible (200) pero `lastBuildDate` 2026-09-29 y enlaces a XML CAP devuelven 404; API JSON `ws1.smn.gob.ar` requiere JWT de web (prohibido automatizar). No hay endpoint JSON público documentado verificado.
- **Contenido:** alertas/advertencias/avisos meteorológicos con áreas y vigencia (CAP 1.2).
- **Cobertura espacial / temporal:** Argentina; por evento.
- **Cadencia:** por evento; el RSS verificado está desactualizado (3 meses).
- **Formato / autenticación:** XML CAP vía RSS (anónimo); visor web; JSON requiere JWT.
- **Acceso:** restringido/parcial (no operativo verificado).
- **Medio de solicitud:** consulta formal al SMN `smn@smn.gob.ar` para feed CAP operativo/acceso público estable sin JWT; portal de contacto institucional.
- **Licencia / términos:** Política SMN CC-BY-2.5-AR; pie del RSS CAP: "Licencia CC BY 4.0". Compatible con atribución; definir fuente.
- **Atribución requerida:** citar SMN y fecha de emisión/vigencia; no usar como alerta oficial de PAMPI sin aviso `RF-26`.
- **Restricciones:** no automatizar JWT ni evadir Cloudflare; feed desactualizado; enlaces CAP 404.
- **Compatibilidad PAMPI (`Apache-2.0` + `CC-BY-4.0`):** compatible con condiciones una vez habilitado acceso estable.
- **Evidencia:** RSS `https://ssl.smn.gob.ar/feeds/CAP/rss_alertaCAP_nuevo.xml` — `2026-12-31T00:40:35Z`, HTTP `200`, SHA-256 `949c5408f1227c9aa8969f9c9decd38468968bf8da08fc778e96f9dc7f28be8a`; cita: "Copyright 2025 SMN ... Licencia CC BY 4.0". Ítem CAP `https://ssl.smn.gob.ar/feeds/CAP/cap_salida/CAP_20260927150200_Tormenta_Llanura_alertas_104.xml` `2026-12-31T00:44:53Z` HTTP `404` (SHA-256 `c904d2da54c58577...`); variantes `rss_alertaCAP.xml` y otro ítem también 404; `www.smn.gob.ar/alertas` HTTP `403`.
- **Estado:** Pendiente de solicitud.
- **Modo de consumo:** `API/OGC`.
- **Observaciones:** no crear cuenta ni reutilizar JWT; solicitar a SMN feed CAP vigente o API pública. Mantener SAT fuera de integración hasta respuesta.

#### `AR-CONAE-SAOCOM` — CONAE — Productos SAOCOM

- **Categoría:** SAR.
- **Origen / institución:** Comisión Nacional de Actividades Espaciales (CONAE), Argentina.
- **Descripción breve:** Productos radar SAOCOM 1A/1B (L1/L2 y derivados) sobre territorio argentino; catálogo de búsqueda libre, descarga con registro y licencia online.
- **Página web:** https://www.argentina.gob.ar/ciencia/conae/productos-saocom/acceso-productos-saocom-1 ; https://catalogos.conae.gov.ar/catalogo/catalogoSatSaocom.html
- **API / documentación:** catálogo web https://catalog.saocom.conae.gov.ar/catalog/ (búsqueda anónima; descarga con cuenta); manual de usuario SAOCOM en `catalogos.conae.gov.ar`.
- **Contenido:** productos SAR SAOCOM 1A/1B; archivo sobre territorio argentino y pedidos de adquisición.
- **Cobertura espacial / temporal:** territorio argentino (archivo One-Click); otras regiones vía convenio; archivo + adquisición.
- **Cadencia:** archivo según plan de adquisición + pedidos; no continua en tiempo real.
- **Formato / autenticación:** productos SAR; cuenta CONAE + licencia de uso online.
- **Acceso:** registro previo + aceptación de licencia (no anónimo para descarga).
- **Medio de solicitud:** registro de usuarios https://registro.conae.gov.ar/registracion/view/ ; formulario One-Click tras iniciar sesión; soporte `atencion.usuario@conae.gov.ar`; licencia se acepta online en el formulario.
- **Licencia / términos:** licencia de uso específica SAOCOM (términos aceptados online). El PDF de términos enlazado desde el registro (`/docs/TERMINOS_Y_CONDICIONES_.pdf`) devolvió 404 en la prueba; no se leyó el texto → requiere revisión legal antes de aceptar.
- **Atribución requerida:** según licencia SAOCOM (no verificada); prever crédito CONAE/SAOCOM.
- **Restricciones:** no crear cuenta ni aceptar licencia sin aprobación HITL; uso/redistribución sujeto a licencia específica.
- **Compatibilidad PAMPI (`Apache-2.0` + `CC-BY-4.0`):** requiere revisión legal.
- **Evidencia:** página de acceso — `2026-12-31T00:41:14Z`, HTTP `200`, SHA-256 `6afbde361e2530639da63138ee7fee4d7a24ada9c42462b5d9bedd8da481e3c0`; cita: "El registro en el siguiente Formulario y la aceptación de los Términos y Condiciones de la Licencia... habilitan el acceso". Registro `https://registro.conae.gov.ar/registracion/view/` `2026-12-31T00:41:14Z` HTTP `200` (SHA-256 `29967490d533c5e1...`); catálogo `https://catalogos.conae.gov.ar/catalogo/catalogoSatSaocom.html` `2026-12-31T00:41:14Z` HTTP `200`. PDF de términos enlazado `2026-12-31T00:43:31Z` HTTP `404` (SHA-256 `f968b21b435bccedb16f08ee0ac6f1785a470a6bb08d86b4d0c8657a6e92a1ce`).
- **Estado:** Pendiente de solicitud.
- **Modo de consumo:** `ARCHIVO`.
- **Observaciones:** insumo citado en `DP-015`; antes de registrarse, solicitar copia pública de términos/licencia a `atencion.usuario@conae.gov.ar` y revisión legal. Si la licencia es incompatible, aplicar alternativa Sentinel-1 (también pendiente de registro) o degradar calibración con etiqueta visible (`ADR-007`).

#### `GL-SENTINEL-1` — Copernicus Sentinel-1 (CDSE)

- **Categoría:** SAR.
- **Origen / institución:** ESA / Copernicus Data Space Ecosystem (CDSE).
- **Descripción breve:** Imágenes radar C-band Sentinel-1 para evidencia espacial de inundación y calibración (`DP-015`).
- **Página web:** https://dataspace.copernicus.eu/ ; catálogo https://catalogue.dataspace.copernicus.eu/
- **API / documentación:** STAC `https://catalogue.dataspace.copernicus.eu/stac/collections` y OData `https://catalogue.dataspace.copernicus.eu/odata/v1/Products` (metadatos anónimos 200); descarga requiere token de cuenta CDSE (`documentation.dataspace.copernicus.eu/APIs/Token.html`).
- **Contenido:** productos SAR Sentinel-1 (GRD/SLC/derivados según colección).
- **Cobertura espacial / temporal:** global; revisita según misión; archivo histórico.
- **Cadencia:** según pasadas satelitales.
- **Formato / autenticación:** SAFE/GeoTIFF; cuenta CDSE + token para descarga.
- **Acceso:** metadatos públicos; descarga con registro gratuito.
- **Medio de solicitud:** registro CDSE https://documentation.dataspace.copernicus.eu/Registration.html (cuenta gratuita, verificación de email); soporte `help-login@dataspace.copernicus.eu` solo para problemas de registro (ver docs).
- **Licencia / términos:** Copernicus Sentinel Data Legal Notice: acceso libre, pleno y abierto; reproducción/distribución/comunicación/adaptación/combinación con aviso de atribución; T&C CDSE §4 exige registro para datos EO; otro contenido del portal es solo no comercial.
- **Atribución requerida:** "Copernicus Sentinel data [Year]" / "Contains modified Copernicus Sentinel data [Year]".
- **Restricciones:** requiere registro; cuotas de uso justo; no crear cuentas múltiples; no almacenar credenciales/tokens; contenido no-Sentinel del portal no comercial.
- **Compatibilidad PAMPI (`Apache-2.0` + `CC-BY-4.0`):** compatible con condiciones (Sentinel Data); requiere revisión legal para metadatos/portal.
- **Evidencia:** STAC `https://catalogue.dataspace.copernicus.eu/stac/collections` — `2026-12-31T00:41:01Z`, HTTP `200`, SHA-256 `4c686713ce78cf392e5c591012b027e3c82e6ae49d8acad8f5e248a693906ea3`; OData `https://catalogue.dataspace.copernicus.eu/odata/v1/Products?$top=1` `2026-12-31T00:41:02Z` HTTP `200` (SHA-256 `70bb464c3d8afffb...`). T&C `https://dataspace.copernicus.eu/terms-and-conditions` `2026-12-31T00:42:23Z` HTTP `200` (SHA-256 `85e2e5a69dbb8db7...`; §4: "To access Earth observation data... users need to register"). Legal Notice PDF `https://sentinels.copernicus.eu/documents/247904/690755/Sentinel_Data_Legal_Notice` `2026-12-31T00:43:26Z` HTTP `200` (SHA-256 `fa2955ff48a1d82e...`). Registro docs `https://documentation.dataspace.copernicus.eu/Registration.html` `2026-12-31T00:46:46Z` HTTP `200` (SHA-256 `94100ddcd91ecb2a...`).
- **Estado:** Pendiente de solicitud.
- **Modo de consumo:** `ARCHIVO`.
- **Observaciones:** no se creó cuenta. `DP-015` depende de Sentinel-1/SAOCOM; priorizar solicitud de cuenta gratuita CDSE y revisión legal de términos; verificar cuota.

#### `GL-SENTINEL-2` — Copernicus Sentinel-2 (CDSE)

- **Categoría:** óptico / cobertura superficial.
- **Origen / institución:** ESA / Copernicus Data Space Ecosystem (CDSE).
- **Descripción breve:** Imágenes multiespectrales Sentinel-2 (L1C/L2A según colección) para agua/cobertura; complemento de Sentinel-1.
- **Página web:** https://dataspace.copernicus.eu/ ; catálogo https://catalogue.dataspace.copernicus.eu/
- **API / documentación:** mismos STAC/OData verificados que Sentinel-1 (metadatos anónimos); descarga con token/cuenta CDSE.
- **Contenido:** bands multiespectrales, productos L1C/L2A.
- **Cobertura espacial / temporal:** global; archivo histórico.
- **Cadencia:** según misión.
- **Formato / autenticación:** SAFE/JP2/COG; cuenta CDSE para descarga.
- **Acceso:** metadatos públicos; descarga con registro gratuito.
- **Medio de solicitud:** igual que Sentinel-1 (registro CDSE).
- **Licencia / términos:** Copernicus Sentinel Data Legal Notice (libre/plena/abierta con atribución); registro obligatorio según T&C §4.
- **Atribución requerida:** "Copernicus Sentinel data [Year]" / "Contains modified...".
- **Restricciones:** registro/cuotas; no crear cuentas múltiples; no usar metadatos del portal fuera de términos no comerciales sin revisar.
- **Compatibilidad PAMPI (`Apache-2.0` + `CC-BY-4.0`):** compatible con condiciones (Sentinel Data); revisión legal de portal.
- **Evidencia:** mismas fuentes CDSE verificadas para Sentinel-1 (`2026-12-31T00:41:01Z` STAC HTTP 200 SHA-256 `4c686713...`; `2026-12-31T00:42:23Z` T&C 200; `2026-12-31T00:43:26Z` Legal Notice 200; `2026-12-31T00:46:46Z` Registration docs 200).
- **Estado:** Pendiente de solicitud.
- **Modo de consumo:** `ARCHIVO`.
- **Observaciones:** menos prioritario que Sentinel-1 para inundación bajo nubes; incluir si se validan espejos de agua/cobertura (`SPIKE-09` puede proponer alternativas abiertas).

#### `GL-NASA-GPM-IMERG` — NASA GPM / IMERG (GES DISC, Giovanni)

- **Categoría:** precipitación satelital.
- **Origen / institución:** NASA Global Precipitation Measurement (GPM) / GES DISC / Giovanni, EE.UU.
- **Descripción breve:** Productos IMERG de precipitación global (Early/Late/Final) y TRMM; datos gratuitos con Earthdata Login para descarga/análisis.
- **Página web:** https://gpm.nasa.gov/data/imerg ; https://giovanni.gsfc.nasa.gov/giovanni/
- **API / documentación:** CMR metadata `https://cmr.earthdata.nasa.gov/search/collections.json?short_name=GPM_3IMERGDL` (anónimo 200); datos en GES DISC; Giovanni web (registro gratuito para datasets grandes).
- **Contenido:** tasa/acumulación de precipitación IMERG Early/Late/Final; TRMM y otros productos.
- **Cobertura espacial / temporal:** global; archivo histórico y casi tiempo real (según run).
- **Cadencia:** Early/Late casi tiempo real; Final con latencia mayor (según documentación).
- **Formato / autenticación:** NetCDF/HDF y servicios; Earthdata Login gratuito.
- **Acceso:** metadatos públicos; datos con registro gratuito NASA Earthdata.
- **Medio de solicitud:** registro gratuito https://urs.earthdata.nasa.gov/users/new ; política y citación en https://gpm.nasa.gov/data/policy ; soporte GES DISC mediante Earthdata.
- **Licencia / términos:** GPM Data Usage Policy: datos gratuitos en todos los niveles; se requiere reconocer/citar el dataset y no endosar; imágenes NASA generalmente sin copyright con atribución; no hay identificador CC formal.
- **Atribución requerida:** citar dataset (autores, título, versión, DOI/archivo NASA GES DISC) y reconocer NASA.
- **Restricciones:** Earthdata Login; sin cuenta no hay descarga masiva; cumplir política de datos y citación.
- **Compatibilidad PAMPI (`Apache-2.0` + `CC-BY-4.0`):** compatible con condiciones (datos abiertos gratuitos con citación; sin licencia CC formal).
- **Evidencia:** GPM IMERG `https://gpm.nasa.gov/data/imerg` — `2026-12-31T00:40:53Z`, HTTP `200`, SHA-256 `68b18e3586284bf0c77962a0ebd4ec028a8c8785589ed65aa911009ebbf9fedd`; cita: "Register for free with NASA Earthdata to view and analyze larger datasets". Política GPM `https://gpm.nasa.gov/data/policy` `2026-12-31T00:43:31Z` HTTP `200` (SHA-256 `468419b561f83ea4...`; "GPM and TRMM data are freely available at all levels..."). CMR metadata `2026-12-31T00:40:55Z` HTTP `200` (SHA-256 `767dba88f36c23a9...`); registro `https://urs.earthdata.nasa.gov/users/new` `2026-12-31T00:43:32Z` HTTP `200` (SHA-256 `fa1b4ece805ac9b4...`).
- **Estado:** Pendiente de solicitud.
- **Modo de consumo:** `ARCHIVO`.
- **Observaciones:** `SPIKE-02` dejó GPM/CHIRPS como `Exploratoria`; CHIRPS ya está activa; GPM requiere cuenta Earthdata (no creada). Sitios NASA Earthdata devolvieron 403 a curl (Cloudflare) en algunas rutas; sin bypass.

#### `GL-GOOGLE-FLOOD` — Google Flood Forecasting API / Flood Hub

- **Categoría:** pronóstico / alertas.
- **Origen / institución:** Google Research (Flood Forecasting / Flood Hub), EE.UU.
- **Descripción breve:** Pronósticos de crecidas fluviales en tiempo real y Flood Hub; API bajo lista de espera y términos piloto.
- **Página web:** https://developers.google.com/flood-forecasting ; https://sites.research.google/floods/
- **API / documentación:** Flood Forecasting API (requiere lista de espera, proyecto de Google Cloud, API key y habilitación); Flood Hub web solo lectura; datasets históricos GRRR e Inundation History mencionados.
- **Contenido:** pronóstico de caudal/nivel y estado de inundación; umbrales de retorno; mapas de Flood Hub.
- **Cobertura espacial / temporal:** cobertura por país (verificar Argentina/cuenca piloto al ser aprobado); horizontes de pronóstico según API.
- **Cadencia:** actualizaciones varias veces al día según documentación (no medida).
- **Formato / autenticación:** REST/JSON con API key; Flood Hub HTML.
- **Acceso:** API solo con aprobación de lista de espera; Flood Hub web público sin descarga/API anónima.
- **Medio de solicitud:** formulario público de lista de espera (Google Forms) enlazado desde la página oficial: https://docs.google.com/forms/d/e/1FAIpQLSfcKhe3CHsncM-_NQ66zLheEfXKnNbDPBtuIT7BSYCqYkmOaA/viewform ; requiere cuenta Google y proyecto Google Cloud; aprobación por email.
- **Licencia / términos:** datos de la API bajo CC-BY-4.0, sin costo; programa piloto sujeto a aprobación y términos de servicio; uso principal no comercial según recursos del programa.
- **Atribución requerida:** atribución a Google Flood Forecasting / Flood Hub según documentación de soporte (incluir aviso de que no reemplaza alertas oficiales).
- **Restricciones:** lista de espera y aprobación; API key; dependencia propietaria (RNF-16); no hay acceso anónimo a datos.
- **Compatibilidad PAMPI (`Apache-2.0` + `CC-BY-4.0`):** compatible con condiciones (CC-BY-4.0; aprobación y términos del piloto).
- **Evidencia:** página de desarrolladores `https://developers.google.com/flood-forecasting` — `2026-12-31T00:41:14Z`, HTTP `200`, SHA-256 `9a53b0edf438eb947cbd52a62bd243aede3361b58695d28c0d1faa4d8afac53d`; cita: "The data exposed by this API is under the CC BY 4.0 license and offered at no charge" y "fill out the waitlist form". Formulario de lista de espera `2026-12-31T00:44:57Z` HTTP `200` (SHA-256 `1100b26acf67d909...`); Flood Hub `https://sites.research.google/floods/` `2026-12-31T00:41:15Z` HTTP `200`.
- **Estado:** Pendiente de solicitud.
- **Modo de consumo:** `API/OGC`.
- **Observaciones:** no completar formulario ni crear cuentas sin HITL. No es fuente primaria indispensable; GloFAS cubre pronóstico hidrológico con licencia Copernicus.

#### `CAND-02` — ICAA Corrientes — Estaciones hidro-meteorológicas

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
- **Modo de consumo:** `HTML/SPA`.
- **Observaciones:** utilidad principal como gateway provincial y para la estación ICAA/alerta local; la mayoría de series ya están en SNIH. Próximo paso: consultar a ICAA sobre licencia de sus propios registros e informes; si no aporta datos propios, no sumar a línea base para evitar doble conteo.

#### `CAND-03` — IDESF Santa Fe — Situación hídrica, WMS y partes de altura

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
- **Modo de consumo:** `API/OGC`.
- **Observaciones:** útil para validación de alturas del Paraná/Salado y capas de defensas/riesgo; no cubre la cuenca piloto chaqueña pero sí aguas arriba/delta. Próximo paso: pedir por correo términos de uso de WMS y XLS; no usar hasta respuesta.

#### `CAND-05` — INTA — SIGA (Sistema de Información y Gestión Agrometeorológica)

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
- **Modo de consumo:** `HTML/SPA`.
- **Observaciones:** complemento útil de lluvia local (especialmente Chaco/Corrientes); menor prioridad que CEDEI/APA por falta de licencia y API claros. Próximo paso: pedir términos de reutilización y especificación de descarga/API.

#### `CAND-06` — Defensa Civil Chaco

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
- **Modo de consumo:** `HTML/SPA`.
- **Observaciones:** relevante por `RF-09`/`RF-26` y aviso oficial, pero el valor como fuente de datos es bajo hasta que exista catálogo/API. Próximo paso: pedido de acceso a la información sobre alertas emitidas, formato y licencia; si no hay datos, no incorporar.

#### `CAND-08` — INMET Brasil — Dados Históricos y WIS2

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
- **Modo de consumo:** `ARCHIVO`.
- **Observaciones:** datos brasileños de lluvia/estado atmosférico muy útiles para cuenca alta; el bloqueo legal (`ND` y ambigüedad) prima sobre la utilidad. Próximo paso: consulta formal a INMET sobre licencia de observaciones y acceso API/WIS2; no usar ZIP ni API en exportaciones hasta respuesta.

#### `CAND-09` — CEMADEN Brasil — Plataforma de Entrega de Dados (PED)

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
- **Modo de consumo:** `API/OGC`.
- **Observaciones:** relevante para lluvia intensa/alertas en cuenca alta brasileña; el sitio `ND` y la falta de licencia de datos clara son bloqueantes. Próximo paso: LAI/consulta a CEMADEN sobre licencia de observaciones y condiciones PED; no crear cuenta en el spike.

#### `CAND-12` — DMH Paraguay — Nivel del Río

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
- **Modo de consumo:** `HTML/SPA`.
- **Observaciones:** clave para estaciones del río Paraguay y afluentes aguas arriba; tablas actuales útiles para seguimiento manual, pero PAMPI requiere autorización/licencia para ingesta automatizada y exportación. Próximo paso: solicitar condiciones de uso/reutilización y presupuesto de series si aplica.

#### `CAND-13` — SIAGUAPY / MADES Paraguay — Monitoreo de cuencas y alertas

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
- **Modo de consumo:** `HTML/SPA`.
- **Observaciones:** fuente muy relevante para aguas arriba del Paraguay/Pilcomayo y alertas; sin API documentada, integrar por HTML requiere parser robusto y caché. La licencia no es verificable en scratch, por lo que permanece pendiente; próximo paso: solicitud a MADES y captura/render de la licencia oficial antes de auditoría/merge.

#### `CAND-14` — SENAMHI Bolivia — Niveles y datos hidrometeorológicos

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
- **Modo de consumo:** `HTML/SPA`.
- **Observaciones:** relevante para el sistema Pilcomayo/Bermejo; el acceso presencial y el pago complican la austeridad operativa (`RNF-03`) y la reproducibilidad comunitaria (`RD-04`). Próximo paso: consultar si existen convenios/API para investigación y licencia de redistribución.

#### `CAND-15` — EBY — Entidad Binacional Yacyretá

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
- **Modo de consumo:** `HTML/SPA`.
- **Observaciones:** alta utilidad hidrológica para el tramo aguas arriba inmediato de la cuenca piloto (Yacyretá-Ituzaingó). Próximo paso: pedir por OAIP/correo serie histórica de niveles/caudales y términos de reutilización; si no hay licencia abierta, usar solo como referencia interna/no exportable.

#### `CAND-16` — Itaipú Binacional — Hidrología y estaciones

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
- **Modo de consumo:** `HTML/SPA`.
- **Observaciones:** fuente clave para el régimen de crecidas del alto Paraná y embalse de Itaipú; baja frecuencia de publicación estructurada y licencia incierta. Próximo paso: solicitar por Ouvidoria acceso a series y términos; evaluar utilidad como pronóstico externo (`RF-02`/`RF-09`).

#### `CAND-17` — Comisión Trinacional para el Desarrollo de la Cuenca del Río Pilcomayo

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
- **Modo de consumo:** `ARCHIVO`.
- **Observaciones:** relevante para el aporte del Pilcomayo al río Paraguay y para eventos de crecida en la cuenca baja; el valor operativo depende de obtener acceso a series y permiso. Próximo paso: consultar a CTN por condiciones de uso y API/series sin registro manual; no crear cuenta en el spike.

#### `CAND-23` — Copernicus GFM — Global Flood Monitoring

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
- **Modo de consumo:** `ARCHIVO`.
- **Observaciones:** muy relevante para `DP-015`/manchas SAR y `RF-14`; reemplaza o complementa DFO/CONAE. Próximo paso: evaluar registro institucional y términos; mientras tanto usar STAC/WMS público solo si no requiere token y está permitido.

#### `CAND-25` — MERIT DEM / MERIT Hydro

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
- **Modo de consumo:** `ARCHIVO`.
- **Observaciones:** alternativa a Copernicus DEM/Mapzen para llanura chaqueña y HAND; el share-alike de `ODbL` impide asumir compatibilidad directa con la licencia única `CC-BY-4.0` para bases derivadas. Próximo paso: consultar con asesoría legal si se libera base derivada ODbL separada o se excluye el dataset; si no, descartar para producción.

#### `CAND-28` — NOAA CPC — Global Unified Gauge-Based Analysis of Daily Precipitation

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
- **Modo de consumo:** `ARCHIVO`.
- **Observaciones:** complemento histórico/validación de lluvia diaria, no NRT fino; baja resolución para cuenca piloto. Degradada a pendiente porque los términos no son verificables en el HTML crudo; próximo paso: confirmar licencia/términos con NOAA y reintentar THREDDS desde red de PAMPI.

#### `CAND-29` — ECMWF ERA5 / Climate Data Store (CDS)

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
- **Modo de consumo:** `ARCHIVO`.
- **Observaciones:** valioso para climatología/anomalías y entrenamiento/validación de modelos (`RF-12`, `DP-010`), no para operación NRT sin registro. Próximo paso: evaluar si PAMPI crea cuenta institucional/API key en Fase 1 con gestión de secretos; no en este spike.

#### `CAND-31` — Landsat / USGS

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
- **Modo de consumo:** `ARCHIVO`.
- **Observaciones:** complementa Sentinel-2/DFO para evidencia óptica; no reemplaza SAR en crecidas nubosas. Próximo paso: evaluar cuenta ERS institucional y escenas de la cuenca piloto; si no se obtiene cuenta, queda pendiente.

#### `CAND-32` — NASADEM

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
- **Modo de consumo:** `ARCHIVO`.
- **Observaciones:** alternativa a Copernicus DEM para contraste/validación; la inestabilidad HTTP de esta ventana y el registro impiden verificarlo como acceso directo. Próximo paso: reintentar ficha LP DAAC y evaluar si aporta frente a Copernicus DEM ya existente; no duplicar si no hay valor.

#### `CAND-33` — ALOS World 3D — AW3D30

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
- **Modo de consumo:** `ARCHIVO`.
- **Observaciones:** alternativa de DEM de alta resolución; útil si Copernicus DEM/MERIT no cubren bien llanuras, pero el registro y el sitio en mantenimiento complican la reproducibilidad. Próximo paso: reintentar página y evaluar registro institucional/notificación comercial.

#### `CAND-34` — NASA VIIRS NRT Flood Product (VCDWD)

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
- **Modo de consumo:** `ARCHIVO`.
- **Observaciones:** evidencia óptica complementaria a SAR (`DP-015`), pero nubes y registro limitan utilidad; la página NRT solo acredita el cese de datos Terra (`2026-12-01`) y recomienda alternativas, no el estado formal de MODIS. Próximo paso: verificar ficha VCDWD y términos; evaluar si Sentinel-1/GFM/DFO ya cubren la necesidad sin sumar otra cuenta.

### Plataformas

#### `PLAT-GEE` — Google Earth Engine (plataforma, no fuente de datos)

- **Categoría:** plataforma de cómputo/acceso a datasets.
- **Origen / institución:** Google LLC.
- **Descripción breve:** Plataforma de análisis geoespacial que sirve datasets de terceros (p. ej. CHIRPS, GPM, DEM); **no es una fuente de datos propia** y cada dataset conserva su licencia original.
- **Página web:** https://earthengine.google.com/ ; términos https://earthengine.google.com/terms/
- **API / documentación:** requiere proyecto de Google Cloud con Earth Engine API habilitada y registro; API REST/Python/JS.
- **Contenido:** catálogo de datasets y cómputo; no se evalúa como origen de datos.
- **Cobertura espacial / temporal:** según datasets de terceros.
- **Cadencia:** según datasets.
- **Formato / autenticación:** cuenta Google + proyecto Google Cloud + registro Earth Engine.
- **Acceso:** registro previo; no anónimo.
- **Medio de solicitud:** registro en https://developers.google.com/earth-engine/guides/register (200); consola Google Cloud.
- **Licencia / términos:** Google Earth Engine Terms of Service (mod. 2022-09-29): uso gratuito solo para actividades no comerciales o de investigación gubernamental; uso comercial requiere términos GCP y pago.
- **Atribución requerida:** según términos GEE y licencia de cada dataset.
- **Restricciones:** dependencia de plataforma propietaria (RNF-16); cuotas/tiers; uso comercial pago; no usar como fuente única.
- **Compatibilidad PAMPI (`Apache-2.0` + `CC-BY-4.0`):** no aplica como fuente; plataforma con lock-in y términos no comerciales/gobierno.
- **Evidencia:** términos `https://earthengine.google.com/terms/` — `2026-12-31T00:41:22Z`, HTTP `200`, SHA-256 `0ab8ce38cda73fd003d142c72d91940e871b61223d43d420e8ff00dc22313f42`; cita: "Your continued use of the Services under these Google Earth Engine Terms of Service must qualify as a non-commercial or government research activity. If it doesn't, then you must pay a fee". Guía de acceso `https://developers.google.com/earth-engine/guides/access` `2026-12-31T00:41:23Z` HTTP `200` (SHA-256 `201f1860e970deb9a...`).
- **Estado:** Plataforma no incorporada — pendiente de registro si se evalúa; no usar como fuente.
- **Observaciones:** por `RNF-16` y simplicidad, descargar directamente CHIRPS/NASA/Copernicus; GEE solo como herramienta exploratoria si HITL lo aprueba.

## Notas de verificación

- **Alcance:** verificación documental y HTTP anónima con `User-Agent: PAMPI-SPIKE-08-research/0.1`, timeout y límite de tamaño; no constituye dictamen legal externo.
- **Sin bypass ni cuentas:** no se usaron credenciales/tokens/JWT, no se crearon cuentas, no se enviaron formularios, no se evadieron CAPTCHA/Cloudflare/rate limits. Bloqueos 403 (p. ej. `www.smn.gob.ar`, `earthdata.nasa.gov`) se registraron como restricción.
- **Evidencia cruda:** `/tmp/opencode/spike-08/` (no versionada; `evidence_probes.json`..`evidence_probes7.json` + `evidence_qa.json`). Fecha/hora de sondas en JSON: `2026-12-31T00:40:31Z–00:58:10Z`; respuestas crudas hasta `2026-12-31T00:58:11Z` (hora Argentina `2026-12-30 21:40:31–21:58:11 ART`).
- **Fuente mal llamada o no fuente:** `elnino.ptpchaco.org.ar` es app de terceros no oficiales; no se incluye como fuente. `Google Earth Engine` se registra solo como plataforma.
- **Pendiente HITL:** confirmar INA (`alerta.ina.gob.ar`), SMN (licencia única y feed CAP), PNA (autorización escrita), CONAE (términos), Copernicus EMS (descarga de producto público), Sentinel-1/2 (registro CDSE), NASA (registro Earthdata), Google Flood (lista de espera), IGN (alcance `tyc`), APA Chaco (autorización y capas), AIC (autorización), y diseño legal/gate de OSM/ODbL (`include_in_exports=false`).
- **Verificación `SPIKE-09`:** evidencia cruda en `/tmp/opencode/spike-09/` (índice `evidence_http_all.json` + raw), ventana `2026-12-31T00:41:14Z–01:08:55Z`, User-Agent `PAMPI-SPIKE-09-research/0.1`; 31 fuentes nuevas = 9 blancas (4 activas + 5 condicionales) + 20 pendientes + 2 negras; sin credenciales/cuentas/solicitudes ni evasión de WAF/rate limits.
- **Duplicados reconciliados:** `AR-APA-CHACO`, `GL-CEMS-EMS`, `GL-OSM` absorben evidencia de `SPIKE-09` sin IDs nuevos; ver fichas canónicas. Pendiente decisión HITL sobre condiciones y gates.

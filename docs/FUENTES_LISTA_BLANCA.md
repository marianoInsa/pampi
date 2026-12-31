# Lista Blanca de Fuentes — PAMPI

> Registro canónico de fuentes **clasificadas** para PAMPI; solo las fuentes en **Lista blanca activa** quedan habilitadas por defecto (sujetas a sus condiciones de licencia/atribución), más la excepción documentada `GL-OPENMETEO-FLOOD` (uso/exportación no comercial con restricciones `SPIKE-02`/`DP-003`). Clasificación documental trazable al `2026-12-31 UTC`; **no sustituye un dictamen legal externo**. La lista final se aprueba con HITL y alimenta `DP-002` y `KB-009`. Entrega de `SPIKE-08` (`KB-043`), pendiente de auditoría de `security-governance-auditor` y aprobación HITL. Evidencia cruda (no versionada) en `/tmp/opencode/spike-08/`.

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

## Índice

### Lista blanca activa

| ID | Fuente | Categoría | Estado | Acceso | Licencia |
| --- | --- | --- | --- | --- | --- |
| `AR-SNIH` | SNIH (Sistema Nacional de Información Hídrica) | hidrometría / meteorología | Lista blanca activa | Público anónimo (web) | Términos permisivos con atribución; CC sin versión declarada |
| `GL-COPERNICUS-DEM` | Copernicus DEM GLO-30 (AWS Open Data) | DEM | Lista blanca activa | Público anónimo (S3) | Licencia Copernicus DEM GLO-30 Free & Open (atribución DLR/Airbus) |
| `GL-CHIRPS` | CHIRPS v2 / v3 | precipitación | Lista blanca activa | Público anónimo (HTTPS) | Dominio público / CC0; v3 también CC-BY-4.0 |
| `GL-DFO-FLOODRECORDS` | DFO — Global Flood Records | eventos históricos de inundación | Lista blanca activa | Público anónimo (wiki + Zenodo) | CC0 1.0 (Zenodo declara además CC-BY-4.0) |
| `GL-HYDROSHEDS-V2` | HydroSHEDS v2 Core | hidrografía | Lista blanca activa | Público anónimo (índice JSON de descargas) | CC-BY-4.0 |

### Lista blanca condicional

| ID | Fuente | Categoría | Estado | Acceso | Licencia |
| --- | --- | --- | --- | --- | --- |
| `GL-CEMS-EMS` | Copernicus EMS — On-Demand Mapping | evidencia espacial / emergencias | Lista blanca condicional | Portal/API pública 200; descarga de producto no verificada | CEMS On-Demand Mapping: libre, pleno y abierto con atribución; producto público descargable pendiente de verificar |
| `AR-INA-SIYAH` | INA — SIyAH y GeoServer | hidrometría / pronóstico / alerta | Lista blanca condicional | Público anónimo (REST/JSON, WMS/WFS) | CC-BY-4.0 en Argentina.gob.ar/INA; alcance sobre `alerta.ina.gob.ar` a confirmar |
| `AR-PNA-ALTURAS` | Prefectura Naval Argentina — Alturas de ríos | hidrometría / alerta | Lista blanca condicional | Público anónimo (HTML) | Sin licencia explícita en el portal de alturas |
| `AR-SMN-DATOS` | SMN — Datos Abiertos | meteorología / pronóstico | Lista blanca condicional | Público anónimo (TXT/ZIP vía `ssl.smn.gob.ar`) | Contradicción: CC-BY-2.5-AR (política) vs ODbL-1.0 (catálogo) vs CC-BY-4.0 (RSS CAP) |
| `AR-SMN-SINARAME` | SMN/SINARAME — Imágenes de radar | meteorología / radar | Lista blanca condicional | Público anónimo (visor SSRH; portal SMN bloquea curl) | CC-BY-4.0 en página Argentina.gob.ar/SINARAME; subdominio radar a confirmar |
| `AR-AIC` | AIC — Cuencas Limay, Neuquén y Negro | hidrometría / pronóstico | Lista blanca condicional | Público anónimo (web/HTML) | Términos limitados a reproducción sin alteración con atribución/fecha; derivados no autorizados explícitamente |
| `AR-APA-CHACO` | APA Chaco — Mapa Hidrometeorológico | hidrometeorología / riesgo hídrico | Lista blanca condicional | Público anónimo (visor web) | Sin licencia/términos verificados en el visor |
| `AR-IGN` | IGN — MDE-Ar, GEOIDE-Ar16, WMS/WFS | DEM / geodesia / cartografía | Lista blanca condicional | Público anónimo (web, WMS/WFS) | Términos IGN: atribución, compartir libre/gratis, uso comercial solo en obras derivadas |
| `GL-OPENMETEO-FLOOD` | Open-Meteo Flood API | pronóstico externo | Lista blanca condicional (habilitada con restricciones `SPIKE-02`) | Público anónimo sin API key (uso no comercial) | CC-BY-4.0 con restricción no comercial y límites de tasa; exportación permitida solo propagando restricciones (`DP-003`) |
| `GL-GLOFAS` | GloFAS / CEMS-Flood (WMS + EWDS) | pronóstico hidrológico global | Lista blanca condicional | WMS público anónimo; descarga EWDS con registro gratuito | CEMS-FLOODS rev. 1 libre/abierta con avisos de atribución; datos restringidos con registro |
| `GL-MAPZEN-TERRAIN` | Mapzen Terrain Tiles / Terrarium | DEM / pendiente | Lista blanca condicional | Público anónimo (S3) | Sin licencia única; atribución obligatoria por fuente (USGS/NOAA/otras) |
| `GL-OSM` | OpenStreetMap / Overpass (defensas) | hidrografía urbana / defensas | Lista blanca condicional; `include_in_exports=false` | Público anónimo (Overpass) | ODbL 1.0 con atribución y share-alike; bloqueada hasta diseño legal/base separada |

### Pendientes de solicitud

| ID | Fuente | Categoría | Estado | Acceso | Licencia |
| --- | --- | --- | --- | --- | --- |
| `AR-SMN-SAT` | SMN — SAT / Alertas CAP | alerta institucional | Pendiente de solicitud | RSS CAP público pero desactualizado y con ítems 404; web 403; API JSON con JWT no automatizable | Política SMN CC-BY-2.5-AR; RSS CAP declara CC-BY-4.0 |
| `AR-CONAE-SAOCOM` | CONAE — SAOCOM | SAR | Pendiente de solicitud | Catálogo público para búsqueda; descarga tras registro y licencia online | Licencia SAOCOM específica; requiere revisión legal |
| `GL-SENTINEL-1` | Copernicus Sentinel-1 (CDSE) | SAR | Pendiente de solicitud | Catálogo STAC/OData anónimo; descarga con cuenta gratuita CDSE | Copernicus Sentinel Data Legal Notice (libre/plena/abierta con atribución) |
| `GL-SENTINEL-2` | Copernicus Sentinel-2 (CDSE) | óptico | Pendiente de solicitud | Catálogo STAC/OData anónimo; descarga con cuenta gratuita CDSE | Copernicus Sentinel Data Legal Notice (libre/plena/abierta con atribución) |
| `GL-NASA-GPM-IMERG` | NASA GPM / IMERG (GES DISC, Giovanni) | precipitación satelital | Pendiente de solicitud | Metadatos CMR anónimos; descarga/análisis con Earthdata Login gratuito | GPM data policy: datos gratuitos, citación requerida; sin licencia CC formal |
| `GL-GOOGLE-FLOOD` | Google Flood Forecasting API / Flood Hub | pronóstico / alertas | Pendiente de solicitud | Solo Flood Hub web público; API requiere lista de espera, aprobación, proyecto y API key | Datos de API CC-BY-4.0; programa piloto sujeto a aprobación |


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
- **Observaciones:** reemplazo aprobado de HydroRIVERS v10 para el Grafo Hidrológico; pendiente descarga/procesamiento/umbral/re-benchmark (`SPIKE-03`). No publicar el dataset crudo completo.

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
- **Observaciones:** portal y licencia verificados, pero **no se descargó un producto público de activación**; permanece condicional y con `include_in_exports=false` hasta verificar un producto descargable y trazable en Fase 1/`SPIKE-04`. No usar para `DP-015` si no hay activación sobre la cuenca; complementar con Sentinel-1/SAOCOM.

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
- **Observaciones:** muy relevante para la cuenca piloto (`DP-001`): solicitar oficialmente capas GeoJSON/PMTiles y autorización de uso/derivación. La app `elnino.ptpchaco.org.ar` es de terceros no oficiales y no se considera fuente.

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
- **Observaciones:** usado en `DP-015` para máscaras OSM/manuales de defensas; **no habilitado para fusión/exportación (`include_in_exports=false`)** hasta resolver diseño legal ODbL/share-alike con base separada; documentar atribución y consultar límites de uso de Overpass en Fase 2.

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
- **Observaciones:** no completar formulario ni crear cuentas sin HITL. No es fuente primaria indispensable; GloFAS cubre pronóstico hidrológico con licencia Copernicus.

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

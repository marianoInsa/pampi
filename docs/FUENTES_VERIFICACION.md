# Verificación de Fuentes de la Lista Blanca — PAMPI

> **Fecha de verificación autónoma:** `2026-12-31` (UTC, ~01:19–01:27). **Alcance:** las 52 fuentes de [FUENTES_LISTA_BLANCA.md](FUENTES_LISTA_BLANCA.md) (9 activas, 17 condicionales, 26 pendientes); `PLAT-GEE` queda fuera por ser plataforma; la lista negra no se modifica. Verificación documental y HTTP anónima; **no sustituye dictamen legal externo**.
>
> **Método:** 109 sondas base + 34 sondas dirigidas y comprobaciones puntuales con `User-Agent: PAMPI-source-verification/0.1 (research; non-commercial)`, timeout, límite de tamaño, sin credenciales/cuentas/solicitudes ni evasión de WAF/rate limits. Evidencia cruda en `/tmp/opencode/verify_sources/` (`results.json`, `results2.json`, `raw/`, `raw2/`).

## 1. Resumen

| Resultado | Fuentes | Qué significa |
| --- | ---: | --- |
| **Núcleo autoverificado** | **17** | 9 activas + 8 condicionales sin bloqueo externo obligatorio; se pueden usar con sus condiciones documentadas y atribución. |
| **Delegado a usuario** | **35** | 9 condicionales con bloqueo de licencia/registro/decisión + 26 pendientes; requieren que hagas una gestión o decisión. |
| **Nuevas a lista negra** | **0** | Ninguna fuente de la whitelist falló de forma definitiva sin canal público; las 4 de lista negra siguen fuera. |

**Núcleo autoverificado (17):** `AR-SNIH`, `GL-COPERNICUS-DEM`, `GL-CHIRPS`, `GL-DFO-FLOODRECORDS`, `GL-HYDROSHEDS-V2`, `CAND-10` (ONS), `CAND-21` (GEOGLOWS), `CAND-27` (NOAA GFS), `CAND-30` (GPCC/DWD), `AR-IGN`*, `GL-OPENMETEO-FLOOD`*, `GL-GLOFAS`*, `GL-MAPZEN-TERRAIN`*, `CAND-04` (CEDEI)*, `CAND-18` (INUMET)*, `CAND-19` (DINAGUA)*, `CAND-24` (JRC GSW)*.

\* Condicionales con condiciones conocidas y sin trámite externo obligatorio (o solo decisión de aceptación). Las 9 activas no tienen bloqueo.

### 1.1 Modo de consumo

> `API/OGC` = consulta directa por endpoint/servicio OGC; `ARCHIVO` = descarga automatizable de archivo/objeto (CSV/TXT/GRIB/GeoTIFF/NetCDF/ZIP/PNG); `HTML/SPA` = scraping o interfaz web sin API/archivo estable. Los catálogos STAC/OData/CMR que solo dan metadatos y obligan a bajar el producto cuentan como `ARCHIVO`.

| Modo | Cantidad | Composición |
| --- | ---: | --- |
| `API/OGC` | 13 | 1 activa + 8 condicionales + 4 pendientes |
| `ARCHIVO` | 27 | 8 activas + 5 condicionales + 14 pendientes |
| `HTML/SPA` | 12 | 4 condicionales + 8 pendientes |

## 2. Orden recomendado de trabajo para vos

1. **Resolver permisos/licencias por correo o formulario** (respuestas por escrito; sirven para pasar a whitelist definitiva o descartar). Prioridad para la cuenca piloto:
   - `AR-INA-SIYAH` → `alerta@ina.gob.ar`
   - `AR-PNA-ALTURAS` → `info@prefecturanaval.gob.ar`
   - `AR-SMN-DATOS` → `smn@smn.gob.ar` (+ bajar `PAD_legales.pdf` desde tu navegador)
   - `AR-APA-CHACO` → `apa@chaco.gob.ar` / `apa.presidente@chaco.gob.ar` / transparencia Chaco
   - `AR-AIC` → formulario `https://www.aic.gob.ar/sitio/contacto.aspx`
   - `AR-SMN-SINARAME` → `smn@smn.gob.ar` / SSRH
   - `AR-SMN-SAT` → `smn@smn.gob.ar` (feed CAP operativo + licencia)
   - `AR-CONAE-SAOCOM` → `atencion.usuario@conae.gov.ar` (texto de licencia)
   - `CAND-02` ICAA → `mesadeentradas@icaa.gov.ar`
   - `CAND-03` IDESF → `idesf@santafe.gov.ar`
   - `CAND-05` INTA → `https://www.argentina.gob.ar/inta/contacto`
   - `CAND-06` Defensa Civil Chaco → portal de acceso a información pública Ley 2486-A
   - `CAND-08` INMET → `inmet@inmet.gov.br` / `api@inmet.gov.br` / Fala.BR
   - `CAND-09` CEMADEN → registro PED + consulta LAI
   - `CAND-12` DMH Paraguay, `CAND-13` SIAGUAPY, `CAND-14` SENAMHI Bolivia, `CAND-15` EBY, `CAND-16` Itaipú, `CAND-17` Pilcomayo → canales de la tabla.
2. **Crear cuentas o pedir accesos** (sin compartir contraseñas/tokens):
   - `GL-SENTINEL-1`/`GL-SENTINEL-2`: cuenta CDSE; `GL-NASA-GPM-IMERG`, `CAND-32` NASADEM y `CAND-34` VIIRS: Earthdata Login.
   - `CAND-29` ERA5: cuenta CDS; `CAND-31` Landsat: cuenta USGS ERS; `CAND-33` ALOS: registro JAXA.
   - `CAND-23` GFM: registro gratuito/token; `CAND-25` MERIT: registro + elección de licencia; `CAND-07` ANA API: solicitud con CPF/CNPJ o consulta a `hidro@ana.gov.br`; `GL-GLOFAS` raw: cuenta EWDS; `CAND-04` CEDEI históricos: registro gratuito.
   - `GL-GOOGLE-FLOOD`: formulario de lista de espera + proyecto Google Cloud.
3. **Pruebas manuales en navegador** donde `curl` fue bloqueado o hubo timeout:
   - `GL-CEMS-EMS`: descargar un producto público de una activación; si no hay producto público operativo, descartar.
   - `AR-SMN-DATOS`: abrir y guardar `PAD_legales.pdf` (Cloudflare 403 a curl).
   - `CAND-12` DMH: abrir página de niveles (timeout en esta corrida).
   - `CAND-28` NOAA CPC: reintentar descarga THREDDS/PSL desde tu red.
   - `CAND-32` NASADEM y `CAND-34` VIIRS: abrir ficha NASA en navegador (403/503 a curl).
   - `CAND-33` ALOS: verificar página JAXA cuando salga de mantenimiento.
   - `AR-SNIH`: si automatizamos, descargar manualmente una serie de estación desde `filtros.aspx`.
4. **Decisiones de política/negocio tuyas:**
   - `GL-OSM`: aceptar base ODbL separada y excluida de exportaciones CC-BY-4.0, o quitar OSM.
   - `CAND-25` MERIT: aceptar CC BY-NC 4.0 (no comercial) u ODbL share-alike, o descartar.
   - `GL-OPENMETEO-FLOOD`: confirmar uso no comercial; si no, migrar a GloFAS.
   - `AR-IGN`: aceptar términos (atribución, no alterar, compartir libre; comercial solo derivados) o pedir confirmación a `contacto@ign.gob.ar`.
   - `GL-MAPZEN-TERRAIN`: aceptar atribución por fuente o mantener solo como fallback.
   - `CAND-14` SENAMHI y `CAND-12` DMH: decidir si se pagan solicitudes; si no, descartar.
   - `CAND-02`, `CAND-03`, `CAND-05`, `CAND-06`, `CAND-13`, `CAND-28`: si no responden/niegan licencia, descartar.

## 3. Lista blanca activa (9)

| ID | Fuente | Modo consumo | Verificación autónoma | Resultado | Paso para vos |
| --- | --- | --- | --- | --- | --- |
| `AR-SNIH` | Sistema Nacional de Información Hídrica (SNIH) | `ARCHIVO` | Web 200; Términos 200; filtros.aspx 200. | OK — activa, sin API. | Ninguna obligatoria. Sin API: decidir si aceptás extracción por formulario web (probar una descarga manual de estación). |
| `GL-COPERNICUS-DEM` | Copernicus DEM GLO-30 (AWS Open Data / Copernicus) | `ARCHIVO` | Registry 200; bucket S3 200; tesela S27_00_W059_00 rango 206; licencia PDF 200. | OK — activa. | Ninguna. |
| `GL-CHIRPS` | CHIRPS v2 / v3 (Climate Hazards Center) | `ARCHIVO` | Página 200; directorio 2026 200; muestra chirps-v2.0.2026.11.30.tif.gz rango 206. | OK — activa. | Ninguna. |
| `GL-DFO-FLOODRECORDS` | DFO Global Flood Records (Dartmouth Flood Observatory) | `ARCHIVO` | Wiki 200; API Zenodo 200. | OK — activa. | Ninguna. |
| `GL-HYDROSHEDS-V2` | HydroSHEDS v2 Core | `ARCHIVO` | Página 200; índice JSON 200; TechDoc 200. | OK — activa. | Ninguna; descarga completa queda para Fase 2 por tamaño. |
| `CAND-10` | ONS Brasil — Dados Hidráulicos por Reservatório | `ARCHIVO` | Dataset 200; CSV rango 206; portal AWS 200. | OK — activa. | Ninguna. |
| `CAND-21` | GEOGLOWS v2 — Pronóstico global de caudal | `API/OGC` | Licencia 200; documentación 200; API /api/v2/dates 200. | OK — activa. | Ninguna. |
| `CAND-27` | NOAA GFS — Global Forecast System | `ARCHIVO` | NOMADS 200; AWS registry 200; listado S3 200. | OK — activa. | Ninguna. |
| `CAND-30` | GPCC / DWD — Precipitación grillada global | `ARCHIVO` | Download gate 200; aviso legal 200; directorio 200. | OK — activa. | Ninguna. |

## 4. Lista blanca condicional (17)

| ID | Fuente | Modo consumo | Verificación autónoma | Resultado | Paso para vos |
| --- | --- | --- | --- | --- | --- |
| `GL-CEMS-EMS` | Copernicus Emergency Management Service (On-Demand Mapping) | `ARCHIVO` | Portal 200; términos 200; API pública 200 pero exige Activation code; sin producto descargado. | BLOQUEADA — verificar producto público. | Entrar a https://emergency.copernicus.eu/, abrir una activación pública y descargar un producto; si no hay producto público para la cuenca, descartar o mantener solo como referencia. |
| `AR-INA-SIYAH` | Instituto Nacional del Agua (INA) — SIyAH y GeoServer | `API/OGC` | Argentina.gob.ar 200; /pub/datos/capabilities 200; estaciones y series JSON 200; WMS GetCapabilities 200. | BLOQUEADA — alcance de licencia. | Enviar email a alerta@ina.gob.ar confirmando por escrito si datos/API/GeoServer de alerta.ina.gob.ar están bajo CC-BY-4.0 y si permiten derivados y redistribución. |
| `AR-PNA-ALTURAS` | Prefectura Naval Argentina — Alturas de ríos | `HTML/SPA` | Actual 200; histórico 200; solo HTML. | BLOQUEADA — sin licencia. | Enviar email a info@prefecturanaval.gob.ar pidiendo autorización/licencia de uso, redistribución y derivados. |
| `AR-SMN-DATOS` | Servicio Meteorológico Nacional — Datos Abiertos | `ARCHIVO` | Catálogo 200; pronóstico 200; observación 20261229 200 (20261230 aún no publicado); www y PAD 403; licencia contradictoria. | BLOQUEADA — licencia + PDF 403. | Abrir y guardar PAD_legales.pdf en navegador; enviar email a smn@smn.gob.ar pidiendo licencia única (CC-BY-2.5-AR vs ODbL vs CC-BY-4.0) y confirmación de uso/derivados. |
| `AR-SMN-SINARAME` | SMN/SINARAME — Imágenes de radar | `HTML/SPA` | Página SSRH 200; radares.hidricosargentina.gob.ar 200; www.smn.gob.ar/radar 403; sin API verificada. | BLOQUEADA — licencia/API. | Enviar email a smn@smn.gob.ar/SSRH pidiendo licencia del visor y confirmar si hay acceso programático a imágenes. |
| `AR-AIC` | Autoridad Interjurisdiccional de las Cuencas (AIC) | `HTML/SPA` | Home 200; términos 200; permiten copiar sin alterar, no autorizan derivados explícitamente. | BLOQUEADA — permiso de derivados. | Enviar consulta por https://www.aic.gob.ar/sitio/contacto.aspx pidiendo autorización de derivados/redistribución; si no autorizan, quitar de la whitelist. |
| `AR-APA-CHACO` | Administración Provincial del Agua (Chaco) — Mapa Hidrometeorológico | `API/OGC` | Visor 200; JSON estaciones, pronóstico, alertas y precipitación 200; sin licencia. | BLOQUEADA — licencia. | Solicitar licencia y autorización a APA Chaco: apa@chaco.gob.ar / apa.presidente@chaco.gob.ar o portal de acceso a la información de Chaco. |
| `AR-IGN` | Instituto Geográfico Nacional (IGN) — MDE, geoide y geoservicios | `API/OGC` | Home 200; WMS/WFS 200; términos PDF 200 (atribución, no alterar, compartir libre, comercial solo derivados). | OK con condiciones — falta confirmar alcance. | Decidir si aceptás condiciones o enviar consulta a contacto@ign.gob.ar confirmando que cubren MDE-Ar y GEOIDE-Ar16. |
| `GL-OPENMETEO-FLOOD` | Open-Meteo Flood API | `API/OGC` | Términos 200; Flood API muestra 200 JSON. | OK con condiciones — uso no comercial. | Confirmar uso no comercial en v1.0; si habrá uso comercial, reemplazar por GloFAS directo. |
| `GL-GLOFAS` | Global Flood Awareness System (GloFAS) / CEMS-Flood | `API/OGC` | WMS GetCapabilities 200; licencia EWDS 200; descarga raw requiere registro gratuito. | OK parcial — WMS público; raw con registro. | Si necesitás datos raw/EWDS, crear cuenta gratuita ECMWF y aceptar licencia; WMS ya funciona. |
| `GL-MAPZEN-TERRAIN` | Mapzen Terrain Tiles / Terrarium (AWS Open Data) | `ARCHIVO` | Registry 200; attribution.md 200; tesela Terrarium 200 PNG. | OK con condiciones — atribución por fuente. | Aceptar créditos por fuente (USGS/NOAA/etc.) o mantener solo como fallback de DEM. |
| `GL-OSM` | OpenStreetMap / Overpass API (defensas y elementos urbanos) | `API/OGC` | Copyright 200; Overpass status 200; consulta mínima 200. | BLOQUEADA — decisión ODbL. | Decidir si mantenés base ODbL separada y excluida de exportaciones CC-BY-4.0; si no, quitar OSM de la whitelist. |
| `CAND-04` | CEDEI Chaco — Estaciones Meteorológicas del Chaco | `HTML/SPA` | Sitio 200; JSON-LD CC-BY-4.0 verificado; actuales públicos; históricos requieren registro gratuito. | OK actuales; históricos con registro. | Si necesitás históricos, crear registro gratuito y aceptar términos; actuales ya usables con atribución. |
| `CAND-07` | ANA Brasil — HidroWeb y API HidroWebService | `API/OGC` | Portal SNIRH 200; dados abertos 200; Swagger 200; API requiere CPF/CNPJ + token; endpoint CKAN probado 404. | BLOQUEADA — API con solicitud. | Definir si alcanza el portal abierto; si necesitás API, enviar email a hidro@ana.gov.br con nombre, CPF/CNPJ (o consultar si aceptan institución extranjera) y email; validar descarga del portal. |
| `CAND-18` | INUMET Uruguay — Catálogo de Datos Abiertos | `ARCHIVO` | Catálogo 200; CKAN package_show 200; CSV 200 (muestra >256 KB); licencia DAG PDF 200. | OK con condiciones — licencia DAG. | Ninguna; usar con atribución/licencia DAG o revisar compatibilidad legal. |
| `CAND-19` | DINAGUA Uruguay — Observatorio Hidrológico Nacional | `ARCHIVO` | Página 200; CKAN 200; CSV muestra 206; licencia DAG PDF 200; WFS/visor timeout. | OK históricos; actuales bloqueados. | Si necesitás datos actuales, abrir visor/WFS desde tu navegador o contactar DINAGUA; históricos ya verificados. |
| `CAND-24` | JRC Global Surface Water | `API/OGC` | Download 200; FAQ 200; tile WMTS 206 PNG. | OK con condiciones — citación. | Aceptar citación EC JRC/Google; sin cuenta. |

## 5. Pendientes de solicitud (26)

| ID | Fuente | Modo consumo | Verificación autónoma | Resultado | Paso para vos |
| --- | --- | --- | --- | --- | --- |
| `AR-SMN-SAT` | SMN — Sistema de Alerta Temprana (CAP) | `API/OGC` | RSS CAP 200 pero lastBuildDate 2026-09-29 e ítems 404; web 403; API con JWT. | BLOQUEADA — feed no operativo. | Enviar email a smn@smn.gob.ar pidiendo feed CAP operativo/API pública sin JWT y licencia. |
| `AR-CONAE-SAOCOM` | CONAE — Productos SAOCOM | `ARCHIVO` | Portada 200; catálogo 200; descarga con registro; PDF de licencia 404. | BLOQUEADA — registro + licencia. | Pedir texto de licencia a atencion.usuario@conae.gov.ar; si aceptás, crear cuenta en registro.conae.gov.ar y avisar. |
| `GL-SENTINEL-1` | Copernicus Sentinel-1 (CDSE) | `ARCHIVO` | Portal 200; STAC 200; metadatos anónimos; descarga con cuenta CDSE. | BLOQUEADA — cuenta CDSE. | Crear cuenta gratuita CDSE (https://documentation.dataspace.copernicus.eu/Registration.html) y aceptar términos; avisar. |
| `GL-SENTINEL-2` | Copernicus Sentinel-2 (CDSE) | `ARCHIVO` | Portal 200; mismos catálogos STAC/OData que Sentinel-1; descarga con cuenta CDSE. | BLOQUEADA — cuenta CDSE. | Usar la misma cuenta CDSE de Sentinel-1. |
| `GL-NASA-GPM-IMERG` | NASA GPM / IMERG (GES DISC, Giovanni) | `ARCHIVO` | Portada 200; política 200; CMR metadatos 200; datos con Earthdata Login. | BLOQUEADA — Earthdata Login. | Crear Earthdata Login (https://urs.earthdata.nasa.gov/users/new) y aceptar política/cita; avisar. |
| `GL-GOOGLE-FLOOD` | Google Flood Forecasting API / Flood Hub | `API/OGC` | Página desarrollador 200; Flood Hub 200; API solo lista de espera. | BLOQUEADA — lista de espera. | Completar formulario de waitlist (enlace en ficha) con cuenta Google/proyecto Cloud; avisar aprobación. |
| `CAND-02` | ICAA Corrientes — Estaciones hidro-meteorológicas | `HTML/SPA` | Página 200; instructivo 200; sin licencia explícita. | BLOQUEADA — licencia. | Enviar email a mesadeentradas@icaa.gov.ar pidiendo licencia/reutilización; si no responde o niega, descartar (datos ya vienen de SNIH/SMN). |
| `CAND-03` | IDESF Santa Fe — Situación hídrica, WMS y partes de altura | `API/OGC` | Página 200; WMS 200; página de restricciones con error. | BLOQUEADA — términos. | Enviar email a idesf@santafe.gov.ar pidiendo términos/licencia; si no, descartar. |
| `CAND-05` | INTA — SIGA (Sistema de Información y Gestión Agrometeorológica) | `HTML/SPA` | Portal 200; página info 200; contacto 200; sin licencia explícita. | BLOQUEADA — licencia. | Enviar consulta por https://www.argentina.gob.ar/inta/contacto pidiendo licencia y condiciones de descarga; si no, descartar. |
| `CAND-06` | Defensa Civil Chaco | `HTML/SPA` | Página institucional 200; portal transparencia 200; sin datos estructurados. | BLOQUEADA — sin feed/licencia. | Pedido por acceso a información pública de Chaco (Ley 2486-A) pidiendo feed/datos de alertas y licencia; si no existe, descartar. |
| `CAND-08` | INMET Brasil — Dados Históricos y WIS2 | `ARCHIVO` | Portal 200; Fale Conosco 200; WIS2 timeout; pie CC BY-ND 3.0 ambiguo. | BLOQUEADA — licencia/WIS2. | Enviar email a inmet@inmet.gov.br/api@inmet.gov.br o Fala.BR pidiendo licencia de datos y acceso WIS2/API; aclarar si BY-ND cubre datos. |
| `CAND-09` | CEMADEN Brasil — Plataforma de Entrega de Dados (PED) | `API/OGC` | Sitio 200; Swagger UI 200; API requiere registro/token; pie CC BY-ND 3.0 ambiguo. | BLOQUEADA — token/licencia. | Registrarse en PED y consultar licencia de datos por LAI CEMADEN; aclarar si BY-ND aplica a datos. |
| `CAND-12` | DMH Paraguay — Nivel del Río | `HTML/SPA` | Servicio público 200; página nivel-río timeout en esta corrida; históricos pagos. | BLOQUEADA — acceso histórico/pago. | Abrir página de niveles en navegador; si necesitás históricos, contactar servicios.meteorologicos@meteorologia.gov.py y evaluar costo/licencia. |
| `CAND-13` | SIAGUAPY / MADES Paraguay — Monitoreo de cuencas y alertas | `HTML/SPA` | Portal SIAGUAPY 200; licencia SPA sin texto; sin API documentada. | BLOQUEADA — licencia. | Presentar solicitud en Portal Unificado/MADES pidiendo licencia y permisos de derivados; si no confirman, descartar. |
| `CAND-14` | SENAMHI Bolivia — Niveles y datos hidrometeorológicos | `HTML/SPA` | Portal 200; contacto 200; históricos con carta/proforma/pago. | BLOQUEADA — pago/licencia. | Decidir si se gestiona solicitud paga; si no, descartar. |
| `CAND-15` | EBY — Entidad Binacional Yacyretá | `HTML/SPA` | Página 200; OAIP 200; sin licencia explícita. | BLOQUEADA — licencia. | Solicitud OAIP EBY pidiendo datos estructurados/licencia. |
| `CAND-16` | Itaipú Binacional — Hidrología y estaciones | `HTML/SPA` | Página 200; estaciones 200; sin licencia explícita. | BLOQUEADA — licencia. | Enviar pedido por Ouvidoria/formulario de datos técnicos o ouvidoriageral@itaipu.gov.br pidiendo licencia. |
| `CAND-17` | Comisión Trinacional para el Desarrollo de la Cuenca del Río Pilcomayo | `ARCHIVO` | Página 200; descargas 200 con login; sin licencia explícita. | BLOQUEADA — login/licencia. | Registrarse/loguearse, leer términos y pedir licencia a dectn@pilcomayo.net; sin autorización no usar. |
| `CAND-23` | Copernicus GFM — Global Flood Monitoring | `ARCHIVO` | Portal 200; wiki 200; STAC 200; API requiere token/registro. | BLOQUEADA — registro/token. | Crear registro gratuito GFM, confirmar términos CEMS y generar token; avisar para probar muestra. |
| `CAND-25` | MERIT DEM / MERIT Hydro | `ARCHIVO` | Página 200; registro Google Form; licencia CC BY-NC 4.0 u ODbL 1.0. | BLOQUEADA — licencia/registro. | Decidir si aceptás CC BY-NC (no comercial) u ODbL (share-alike); si no encaja con CC-BY-4.0, descartar; si sí, registrarse y avisar. |
| `CAND-28` | NOAA CPC — Global Unified Gauge-Based Analysis of Daily Precipitation | `ARCHIVO` | Página 200; descarga THREDDS/PSL timeout; términos no verificados. | BLOQUEADA — acceso/licencia. | Reintentar descarga desde tu navegador/red; consultar a NOAA PSL por licencia; si no se aclara, descartar. |
| `CAND-29` | ECMWF ERA5 / Climate Data Store (CDS) | `ARCHIVO` | Página 200; términos 200; descarga con registro CDS. | BLOQUEADA — cuenta CDS. | Crear cuenta gratuita CDS/ECMWF y aceptar licencia CC-BY-4.0; avisar. |
| `CAND-31` | Landsat / USGS | `ARCHIVO` | Página 200; EarthExplorer 200; descarga con cuenta ERS. | BLOQUEADA — cuenta ERS. | Crear cuenta USGS ERS y aceptar términos; avisar. |
| `CAND-32` | NASADEM | `ARCHIVO` | Búsqueda Earthdata 200; ficha 403; LP DAAC 503; requiere Earthdata Login. | BLOQUEADA — cuenta + sitio 403/503. | Crear Earthdata Login; abrir ficha en navegador y confirmar producto/licencia CC0; avisar. |
| `CAND-33` | ALOS World 3D — AW3D30 | `ARCHIVO` | DOI/policy 200; página principal redirige a mantenimiento; registro JAXA obligatorio. | BLOQUEADA — registro + sitio mantenimiento. | Registrarse en JAXA cuando el sitio esté operativo; confirmar términos comerciales/atribución. |
| `CAND-34` | NASA VIIRS NRT Flood Product (VCDWD) | `ARCHIVO` | Archivo NRT 200; ficha producto 403; requiere Earthdata token. | BLOQUEADA — cuenta + ficha 403. | Crear Earthdata Login; abrir ficha en navegador; confirmar licencia NASA y bajar muestra. |

## 6. Plantilla para consultas de licencia

```text
Asunto: Consulta sobre licencia y reutilización de datos — PAMPI

Hola, escribo por PAMPI, proyecto abierto de monitoreo y predicción de crecimientos
fluviales e inundaciones. Estamos evaluando usar los datos de [FUENTE/URL] y queremos
confirmar por escrito:
1. Qué licencia o términos aplican a los datos, API y metadatos.
2. Si se permite uso no comercial y comercial, redistribución y creación de obras derivadas
   (por ejemplo, datos derivados publicados bajo CC-BY-4.0 con atribución).
3. Si el uso requiere registro, solicitud previa o algún acuerdo adicional.
4. Texto de atribución exigido y contacto de referencia.

Gracias.
```

## 7. Evidencia y método

- **Consulta:** HTTP anónima con `curl -L`, `User-Agent: PAMPI-source-verification/0.1 (research; non-commercial)`, `--max-time 15–25`, `--max-filesize` y rango parcial para archivos grandes; sin login, tokens, cuentas, formularios enviados ni bypass de Cloudflare/WAF.
- **Evidencia cruda:** `/tmp/opencode/verify_sources/` (`results.json`, `results2.json`, `raw/`, `raw2/`); no versionada. Fecha/hora UTC de sondas: `2026-12-31T01:19Z–01:27Z`.
- **Listas canónicas:** [FUENTES_LISTA_BLANCA.md](FUENTES_LISTA_BLANCA.md) / [FUENTES_LISTA_NEGRA.md](FUENTES_LISTA_NEGRA.md). Esta verificación no modifica por sí sola estados canónicos ni cierra `KB-043`/`KB-044`; requiere que completes o decidas los pasos de arriba y luego aprobación HITL.
- **Nota legal:** auditoría documental; no es dictamen jurídico externo.

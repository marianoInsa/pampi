# Lista Negra de Fuentes — PAMPI

> Fuentes descartadas para PAMPI. Toda inclusión requiere motivo verificable y condición de reevaluación. Consolidado de `SPIKE-08` (`KB-043`) + `SPIKE-09` (`KB-044`) al `2026-12-31 UTC`; QA `APROBADO` y `security-governance-auditor` `NO BLOQUEA`; **pendiente aprobación HITL**. Clasificación documental; no constituye dictamen legal externo. Evidencia cruda no versionada en `/tmp/opencode/spike-08/` y `/tmp/opencode/spike-09/`.

## Criterios de ingreso

- Claramente no accesible al público.
- Sin canal público de solicitud de acceso (registro, formulario, contacto institucional o acceso a la información pública).
- Licencia o términos explícitamente incompatibles con el uso/redistribución de PAMPI (`Apache-2.0` + `CC-BY-4.0`).
- Acceso pago/cerrado sin vía pública de solicitud.

## Índice

| ID | Fuente | Motivo | Evidencia | Reevaluación |
| --- | --- | --- | --- | --- |
| `BL-HYDRORIVERS-V10` | HydroRIVERS v10 / HydroSHEDS v1 (WWF/HydroSHEDS) | Licencia incompatible (License Agreement v1: prohíbe distribuir como producto *stand-alone*, EULA restrictivo, no CC-BY-4.0) | Producto `00:41:12Z`; TechDoc v10 `00:43:24Z`; TechDoc v1.4/Apéndice A `00:58:10Z` (`2026-12-31 UTC`) | Nueva licencia compatible con CC-BY-4.0 o permiso escrito; usar HydroSHEDS v2 (lista blanca activa) |
| `BL-DFO-FLOODMAPS` | DFO — Flood Event Maps / Active Archive GIS (Dartmouth Flood Observatory) | **Acceso público actual inexistente** (HTTP 404 en `/Events/`, `/Archives/` y evento de ejemplo) **y licencia histórica indexada no verificable en vivo** (CC-BY-NC-SA-4.0: no comercial, share-alike). Existe canal público de contacto (`Kettner@Colorado.edu`), pero no otorga licencia compatible ni acceso actual | Sondas 404 `00:57:46Z–00:57:47Z` (`evidence_qa.json`); wiki `00:41:05Z–00:45:31Z` (`2026-12-31 UTC`) | DFO restaura acceso público a mapas con licencia compatible o concede permiso escrito; usar solo `GL-DFO-FLOODRECORDS` (CC0) mientras tanto |
| `CAND-11` | CPTEC/INPE — Previsión de Tiempo XML | Licencia explícita prohíbe uso comercial y reproducción total/parcial sin autorización expresa | `https://servicos.cptec.inpe.br/XML/` 200 `2026-12-31T00:42:14Z` (`sha256:e6acff56a667`); ejemplo XML 200 `00:42:15Z` (`sha256:5324d912f751`) | Autorización escrita compatible con `CC-BY-4.0` o publicación oficial bajo licencia abierta |
| `CAND-20` | GRDC — Global Runoff Data Centre | Política general restringe uso a no comercial y prohíbe redistribución sin autorización previa; descarga identificada y sujeta a aprobación | Data portal 200 `00:43:01Z` (`sha256:6a5ade0b2ec1`); política 200 `00:43:02Z` (`sha256:ca2f401ade0e`); guía 200 `00:49:47Z` (`sha256:e43ce7bb75e4`) | Licencia específica del proveedor/país compatible o autorización escrita de GRDC/proveedor |

## Fichas

### `BL-HYDRORIVERS-V10` — HydroRIVERS v10 / HydroSHEDS v1

- **Motivo de rechazo:** licencia incompatible con `DP-003`/`RNF-18` (no es CC-BY-4.0; prohíbe distribución *stand-alone* y exige EULA restrictivo a usuarios finales).
- **Origen / institución:** WWF / HydroSHEDS (Lehner, Grill; datos derivados de HydroSHEDS v1).
- **Página web:** https://www.hydrosheds.org/products/hydrorivers ; https://www.hydrosheds.org/products/hydrosheds-v2
- **Acceso / medio de solicitud:** los productos se descargan públicamente desde el sitio HydroSHEDS (acceso anónimo); la restricción es de licencia, no de acceso. Contacto: https://www.hydrosheds.org/ (Contacto).
- **Licencia / términos:** HydroRIVERS se rige por el mismo *HydroSHEDS Version 1 License Agreement* (TechDoc v1.4, Apéndice A / citado como Exhibit B en `SPIKE-03`). Aunque permite uso comercial/no comercial, establece: "In no event shall Licensee license or distribute the Licensed Materials as a stand-alone product"; requiere EULA con términos al menos tan protectores y reclama propiedad sobre mejoras. No es CC-BY-4.0.
- **Evidencia:** página del producto `https://www.hydrosheds.org/products/hydrorivers` — `2026-12-31T00:41:12Z`, HTTP `200`, SHA-256 `58c27e1beb8a80646a5e5d767c739d19ca09f7946e03d36c5d916813d96fa71a` ("The data are distributed under the same license agreement as the HydroSHEDS core products"). TechDoc v10 `https://data.hydrosheds.org/file/technical-documentation/HydroRIVERS_TechDoc_v10.pdf` — `2026-12-31T00:43:24Z`, HTTP `200`, SHA-256 `4afcdb2b54b93793a0196c2795ffe8ba6e7364a2ef31ecc2f783a7dd3b5df573` (§4.1 remite al License Agreement de HydroSHEDS). TechDoc HydroSHEDS v1.4 (Apéndice A, License Agreement) `https://data.hydrosheds.org/file/technical-documentation/HydroSHEDS_TechDoc_v1_4.pdf` — `2026-12-31T00:58:10Z`, HTTP `200`, SHA-256 `66d20ae9365c9c4a410a5af4bd27954ae6a736dce8f45f2fd1475f0fdfa407e4` (sonda `HS1-TECHDOC-01` en `evidence_qa.json`; raw `raw/data.hydrosheds.org_file_technical-documentation_HydroSHEDS_TechDoc_v1_4.pdf`); cita: "In no event shall Licensee license or distribute the Licensed Materials as a stand-alone product."
- **Condición de reevaluación:** que WWF/HydroSHEDS publique una licencia compatible con `CC-BY-4.0` o conceda permiso escrito a PAMPI para redistribución/derivados. Mientras tanto, usar **HydroSHEDS v2 Core** (`GL-HYDROSHEDS-V2`, CC-BY-4.0, lista blanca activa); no publicar derivados de HydroRIVERS v10.

### `BL-DFO-FLOODMAPS` — DFO — Flood Event Maps / Active Archive GIS

- **Motivo de rechazo:** **acceso público actual no disponible** (rutas legacy y evento de ejemplo devuelven HTTP 404) **y licencia histórica indexada no verificable en vivo** (CC-BY-NC-SA-4.0: no comercial y share-alike; permiso comercial por separado). Aunque existe un canal público de contacto (`Kettner@Colorado.edu`), no se verificó una licencia compatible ni un endpoint público vigente; por eso integra lista negra. No confundir con `GL-DFO-FLOODRECORDS` (base tabular CC0, habilitada).
- **Origen / institución:** Dartmouth Flood Observatory (DFO), University of Colorado (G. R. Brakenridge y A. J. Kettner).
- **Página web:** https://floodobservatory.colorado.edu/ (redirige a la wiki `https://floodobservatory.colorado.edu/wiki/Main_Page`).
- **Acceso / medio de solicitud:** las rutas `/Events/`, `/Archives/`, `/Archives/index.html`, `/Events/4964/2020USA4964.html` y `/Events/2017Vietnam4518/2017Vietnam4518.html` devolvieron HTTP 404 el `2026-12-31 UTC`. En la wiki revisada (`Main_Page`, `FloodRecords`, `DischargeFromSpace`) no se localizó página pública de mapas de eventos (AllPages lista 332 páginas, mayormente países; no se crawleó exhaustivamente). Existe canal público de contacto: `Kettner@Colorado.edu` y https://floodobservatory.colorado.edu/wiki/Contact, pero no otorga licencia compatible ni acceso al archivo de mapas.
- **Licencia / términos:** las páginas históricas de eventos indexadas por buscadores indican Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International (uso comercial con permiso), pero no pudieron verificarse en vivo (404); la wiki revisada declara CC0 para `FloodRecords` y no se localizó página pública de mapas de eventos. No hay licencia compatible verificable para los mapas de extensión; el contacto existe pero no consta autorización/licencia compatible.
- **Evidencia:** wiki principal `https://floodobservatory.colorado.edu/wiki/Main_Page` — `2026-12-31T00:41:05Z`, HTTP `200`, SHA-256 `3bc375ae2cdfea478b5235acd4af5daf6eefde3e3aaf702f0716f3163c53b1e2` (y `DFO-04` `00:42:26Z`, HTTP `200`, SHA-256 `14d804104bf8fc4e29fd0b50cc02d51ca50c274f8ea632aaf63535489420d9ed`).
  - Sondas 404 individuales (cuerpo 404 de 236 B, SHA-256 `9448f8a1159c9b14e3e1b9d8eab1a6ddf88d26e1f888a34cef430c756e4e6e1e`, raw propio por URL en `/tmp/opencode/spike-08/raw/` y entradas en `evidence_qa.json`): `https://floodobservatory.colorado.edu/Events/` `2026-12-31T00:57:46Z` HTTP `404` (`raw/floodobservatory.colorado.edu_Events_`); `https://floodobservatory.colorado.edu/Archives/` `00:57:47Z` HTTP `404` (`raw/floodobservatory.colorado.edu_Archives_`); `https://floodobservatory.colorado.edu/Events/4964/2020USA4964.html` `00:57:47Z` HTTP `404` (`raw/floodobservatory.colorado.edu_Events_4964_2020USA4964.html`).
  - Otras sondas 404: `/Archives/index.html` `00:41:09Z` (`DFO-02`), `/CurrentFloodTable.html` `00:41:09Z` (`DFO-03`), `/Events/2017Vietnam4518/2017Vietnam4518.html` `00:44:53Z` (`DFO-08`), todas en `evidence_probes*.json`.
  - `https://floodobservatory.colorado.edu/wiki/FloodRecords` — `2026-12-31T00:43:34Z`, HTTP `200`, SHA-256 `fc23b601c46699ac64eeb58f779bf0e4e667f726ffa0a4598f5712fb7e43080b` (CC0 para FloodRecords). Contacto `https://floodobservatory.colorado.edu/wiki/Contact` — `2026-12-31T00:43:35Z`, HTTP `200` (SHA-256 `67d9ad3ca8ec1e2801f8f8f772c0608c9bd109b7c68e4b8e226df415118c71f8`, `Kettner@Colorado.edu`). Las páginas de evento con la leyenda CC-BY-NC-SA-4.0 constan en índices de búsqueda web, pero devolvieron 404 al verificar en vivo; no se pudo confirmar licencia vigente de mapas.
- **Condición de reevaluación:** que DFO restablezca un endpoint público para los mapas/GIS de eventos con licencia compatible con `CC-BY-4.0` **y** se verifique respuesta/autorización vía `Kettner@Colorado.edu`; ambos requisitos (acceso y licencia) deben cumplirse. Para `DP-015`, usar Sentinel-1/SAOCOM y, si se requiere inventario de eventos, `GL-DFO-FLOODRECORDS` (CC0; sin polígonos).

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
- **Estado:** **Lista negra** — licencia incompatible.
- **Condición de reevaluación:** autorización escrita de CPTEC/INPE que permita uso comercial, redistribución y obras derivadas bajo términos compatibles con `CC-BY-4.0`, o publicación oficial de datos bajo licencia abierta.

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
- **Estado:** **Lista negra** — licencia incompatible/restricción de redistribución y uso comercial.
- **Condición de reevaluación:** que la licencia específica del proveedor/país para las estaciones de la Cuenca del Plata permita explícitamente uso comercial y redistribución bajo términos compatibles con PAMPI, o autorización escrita del GRDC/proveedor.

# Lista Negra de Fuentes — PAMPI

> Fuentes descartadas para PAMPI. Toda inclusión requiere motivo verificable y condición de reevaluación. Entrega de `SPIKE-08` (`KB-043`) al `2026-12-31 UTC`, pendiente de auditoría de `security-governance-auditor` y aprobación HITL. Clasificación documental; no constituye dictamen legal externo. Evidencia cruda (no versionada) en `/tmp/opencode/spike-08/`.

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

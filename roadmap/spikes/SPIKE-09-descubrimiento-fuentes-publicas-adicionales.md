# SPIKE-09: Descubrimiento de Fuentes Públicas Adicionales

| Campo | Valor |
| --- | --- |
| **ID** | `SPIKE-09` |
| **Tarjeta Kanban** | `KB-044` |
| **Título** | Descubrimiento, acceso público y clasificación de nuevas fuentes |
| **Time-box** | `3 días` |
| **Estado** | `En Revisión / QA` (QA aprobado; auditoría `NO BLOQUEA`; pendiente aprobación HITL) |
| **ADRs / salidas** | No genera ADR; entrega `docs/FUENTES_CANDIDATAS.md` para merge a listas canónicas con HITL |

---

## 1. Pregunta de Decisión

> ¿Qué fuentes adicionales de acceso público, con licencia/términos verificables y valor hidrológico o meteorológico para PAMPI existen más allá de las ya incluidas, cuáles tienen canal público de solicitud y cuáles deben descartarse en lista negra?

## 2. Requisitos Vinculados

- **Dominio (`RD`)**: `RD-01`, `RD-02`, `RD-04`
- **Funcionales (`RF`)**: `RF-01`, `RF-02`, `RF-03`, `RF-04`, `RF-09`
- **No Funcionales (`RNF`)**: `RNF-07`, `RNF-10`, `RNF-16`, `RNF-18`
- **Decisiones Pendientes (`DP`)**: `DP-001`, `DP-002`, `DP-003`, `DP-015`

## 3. Restricciones No Negociables

1. Solo fuentes de acceso público anónimo o con canal público documentado de registro/solicitud. Si no hay acceso público ni canal público: **lista negra**.
2. Prohibido usar credenciales, tokens, JWT, crear cuentas o enviar solicitudes sin autorización; prohibido evadir CAPTCHA, Cloudflare, rate limits o términos de uso.
3. Toda ficha requiere evidencia verificable: URL oficial, fecha/hora UTC, HTTP, formato y cita breve; no inventar licencias, APIs ni contenidos.
4. Clasificación documental; no dictamen legal externo. Ambigüedades quedan condicionales/pendientes.
5. No escribir en `docs/FUENTES_LISTA_BLANCA.md`, `docs/FUENTES_LISTA_NEGRA.md` ni `docs/FUENTES_DE_DATOS.md` durante este spike; el merge lo hace el orquestador tras auditoría.
6. Sin código de producción ni dependencias en repo; evidencia cruda solo en `/tmp/opencode/spike-09`.
7. No guardar copias completas de documentos de terceros ni PII en el repo.

## 4. Categorías y Semillas a Explorar

- **Hidrometría:** SNIH, organismos hídricos provinciales, EBY/Yacyretá, Brasil ANA HidroWeb/API, Paraguay DINAC/DMH, Bolivia SENAMHI, Uruguay DINAGUA/INUMET, GRDC.
- **Meteorología/lluvia:** INTA, NOAA GFS/CPC, ECMWF ERA5/Open Data, NASA GPM/IMERG, CHIRPS, radar SINARAME y redes provinciales.
- **Pronóstico/alertas:** GloFAS/EWDS, GEOGLOWS, Google Flood Hub, Copernicus EMS, Defensa Civil/Protección Civil Chaco y organismos provinciales.
- **Satélite/inundación:** Sentinel-1/2, Landsat, MODIS/VIIRS flood, SAOCOM/CONAE, DFO, Copernicus GFM, JRC Global Surface Water.
- **Topografía/hidrografía:** Copernicus DEM, MERIT DEM, HydroSHEDS v2, OpenStreetMap/Overpass y defensas/flood tags.
- **Otras que surjan** de búsqueda dirigida a la Cuenca del Plata y la cuenca piloto.

## 5. Metodología

1. Búsqueda sistemática por categoría y país/proveedor; mantener lista de candidatas y descartar duplicados de fuentes existentes.
2. Para cada candidata: verificar sitio oficial, documentación/API, catálogo, términos/licencia y cobertura.
3. Probar acceso público mínimo (HTTP, formato) sin credenciales.
4. Buscar canal público de solicitud/registro/contacto o vía de acceso a la información pública.
5. Evaluar utilidad para PAMPI (variables, cobertura cuenca piloto, resolución, cadencia, formato) y compatibilidad legal.
6. Volcar propuestas y fichas en `docs/FUENTES_CANDIDATAS.md` con secciones: propuestas lista blanca, pendientes de solicitud, propuestas lista negra.
7. Registrar evidencia cruda en `/tmp/opencode/spike-09` y resumen trazable en el documento.

## 6. Criterios de Evaluación

| Criterio | Cómo se evalúa |
| --- | --- |
| Acceso público | Anónimo, registro gratuito o canal público de solicitud; resultado HTTP verificado. |
| Licencia/términos | Identificador/URL, obligaciones, restricciones comerciales/redistribución/derivados. |
| Utilidad hidrológica | Variable aportada, cobertura espacial/temporal, resolución, cadencia, formato. |
| Compatibilidad PAMPI | Evaluación `Apache-2.0` + `CC-BY-4.0`; restricciones y reemplazabilidad. |
| Viabilidad operativa | Autenticación, rate limits, tamaño, estabilidad, documentación. |

**Meta:** evaluar al menos ~25 fuentes candidatas nuevas, con ficha completa y evidencia para todas las evaluadas; las que no cumplan van a propuestas de lista negra con motivo.

## 7. Entregables y Evidencia

- `docs/FUENTES_CANDIDATAS.md` con resumen, propuestas de clasificación y fichas completas.
- Evidencia cruda en `/tmp/opencode/spike-09` (no versionada).
- Resumen ejecutivo con mejores candidatas, bloqueantes y solicitudes necesarias.
- Revisión de `security-governance-auditor`; merge y aprobación HITL posteriores.

## 8. Checklist de Cierre (DoD del Spike)

- [x] Al menos ~25 candidatas nuevas evaluadas y documentadas (`31` nuevas + `3` duplicados con `SPIKE-08` retirados del conteo; `docs/FUENTES_CANDIDATAS.md`).
- [x] Cada candidata nueva con ficha completa, evidencia, licencia, acceso y medio de solicitud (`31` fichas; correcciones de follow-up aplicadas; revisión QA/auditoría pendiente).
- [x] Propuestas blancas, pendientes y negras separadas con justificación.
- [x] Descartadas con motivo, evidencia y condición de reevaluación.
- [x] Revisión de `security-governance-auditor` y QA completados (`NO BLOQUEA` / `APROBADO`); 31 fuentes y 3 duplicados consolidados en `FUENTES_LISTA_BLANCA.md` / `FUENTES_LISTA_NEGRA.md`.
- [ ] Aprobación HITL del propietario humano de las listas canónicas consolidadas.

---

## 9. Hallazgos y Resultado de la Investigación (`2026-12-31`)

> Borrador de cierre para auditoría y HITL. El spike no editó directamente `docs/FUENTES_DE_DATOS.md`, `docs/FUENTES_LISTA_BLANCA.md`, `docs/FUENTES_LISTA_NEGRA.md`, tablero, decisiones ni ADR; el orquestador consolidó después sus 31 fuentes y 3 duplicados en las listas canónicas. Estado del spike: `En Revisión / QA` hasta aprobación humana.

### 9.1 Resumen de la corrida

- **Ventana:** `2026-12-31T00:41:14Z`–`01:08:55Z` (UTC; incluye sondas de contacto INTA/MADES/INMET del follow-up y la evidencia previa que llegaba a `00:54:21Z`), con User-Agent `PAMPI-SPIKE-09-research/0.1`, timeout `20–30 s`, límite `1 MiB` (salvo manual PDF de ANA, `2 MiB`).
- **Método:** búsqueda documental dirigida + verificación HTTP anónima; sin credenciales/tokens/JWT, sin crear cuentas, sin enviar solicitudes y sin eludir CAPTCHA/WAF/rate limits/ToS. Evidencia cruda en `/tmp/opencode/spike-09/` (no versionada); resumen y hashes en `evidence_http_all.json`.
- **Resultado:** **`31` fuentes nuevas evaluadas**: **`9` propuestas blancas** (4 activas, 5 condicionales), **`20` pendientes de solicitud/confirmación** y **`2` propuestas de lista negra**. Se retiran del conteo **`3` duplicados con `SPIKE-08`** (`AR-APA-CHACO`, `GL-CEMS-EMS`, `GL-OSM`), documentados para merge/HITL.
- **Deduplicación:** fuentes ya presentes en `docs/FUENTES_DE_DATOS.md` (INA SIyAH, SNIH, PNA, SMN/SINARAME, CONAE, Google Flood Hub, GloFAS, GPM/IMERG, CHIRPS, DFO, Open-Meteo, GEE, Copernicus Data Space/Sentinel/DEM, HydroSHEDS v2, HydroRIVERS, Mapzen, visores genéricos) no se contaron como nuevas; las semillas ya cubiertas se sustituyeron por fuentes adicionales no listadas. Además, `AR-APA-CHACO`, `GL-CEMS-EMS` y `GL-OSM` coinciden con `SPIKE-08` y se retiraron del conteo de candidatas nuevas.

### 9.2 Mejores candidatas y bloqueantes

- **Lista blanca activa (propuesta):** `ONS` (reservorios Brasil, `CC-BY 4.0`, CSV/Parquet anónimo), `GEOGLOWS v2` (pronóstico global de caudal, `CC-BY-4.0`, REST/AWS), `NOAA GFS` (pronóstico global 0.25°, abierto), `GPCC/DWD` (precipitación grillada, `CC-BY-4.0`).
- **Lista blanca condicional (propuesta):** `CEDEI Chaco` (datos chaqueños cada 10 min; `CC-BY-4.0` en JSON-LD; histórico con registro gratuito), `INUMET` y `DINAGUA` (catálogo abierto Uruguay, licencia DAG; WFS/observatorio actual con timeout), `ANA` (portal Dados Abertos anónimo; API con CPF/CNPJ/token), `JRC GSW`.
- **Pendientes con mayor valor:** `SIAGUAPY` (niveles/alertas Paraguay; licencia no verificable en URL SPA, confirmar MADES), `EBY` e `Itaipú` (informes diarios de embalse/caudales; sin licencia explícita), `DMH Paraguay` y `SENAMHI Bolivia` (niveles públicos; históricos con solicitud/arancel), `Comisión Trinacional Pilcomayo` (registro para descargas), `Copernicus GFM` (token/registro; muy relevante para manchas SAR), `INMET`/`CEMADEN` (datos públicos, pero sitio `CC BY-ND 3.0` y licencia de datos ambigua), `MERIT DEM/Hydro` (`ODbL`/`CC BY-NC`, no compatible directo), `NOAA CPC` (términos no verificados en HTML crudo; THREDDS con timeout), `ERA5`, `Landsat`, `NASADEM`, `ALOS AW3D30`, `NASA VIIRS NRT Flood`.
- **Lista negra:** `CPTEC/INPE` (términos prohíben uso comercial y reproducción sin autorización expresa) y `GRDC` (política general no comercial y sin redistribución; solicitud identificada). Condiciones de reevaluación: autorización escrita o licencia abierta explícita del proveedor.
- **Duplicados a fusionar con evidencia (no cuentan como nuevas):** `AR-APA-CHACO` (canónico condicional vs candidato pendiente), `GL-CEMS-EMS` (canónico activa vs candidato condicional) y `GL-OSM` (ambos condicionales; ODbL share-alike no es compatible directo con `CC-BY-4.0` para bases derivadas). HITL/merge decide.

### 9.3 Hallazgos clave

- **APA Chaco (coincide con `AR-APA-CHACO`):** el mapa público expone endpoints JSON anónimos (`/public/estaciones/chaco_datos`, `/public/pronostico/reportes/vigente`, `/public/indicadores-alerta/reportes/vigente`, `/public/precipitaciones/reportes/vigente`) además de capas de riesgo/defensas y estaciones de bombeo; licencia no explícita. Discrepancia canónico condicional vs candidato pendiente a resolver en merge/HITL.
- **CEDEI Chaco declara `CC-BY-4.0` en JSON-LD** para datos meteorológicos públicos actualizados cada 10 min; es la única licencia explícita compatible encontrada en el bloque provincial chaqueño. El histórico exige registro gratuito y debe verificarse el alcance legal.
- **Los portales provinciales/upstream revisados no publican licencias abiertas claras:** ICAA, IDESF, INTA, Defensa Civil, EBY, Itaipú y Comisión Trinacional Pilcomayo son accesibles pero requieren confirmación/contacto. La vía de acceso a la información pública o los contactos institucionales existen; por eso quedan pendientes, no negras. APA ya tiene canónico `AR-APA-CHACO` y se trata como duplicado a fusionar.
- **Riesgo `ND` en Brasil:** INMET y CEMADEN publican pie de página `Creative Commons Atribuição-SemDerivações 3.0`; no está claro si cubre datos/observaciones o solo contenido del sitio. Antes de fusionar/exportar, se requiere aclaración legal; la API de INMET/WIS2 no respondió en la ventana (`00:42:08Z`/`00:44:56Z`) y PED/CEMADEN exige token/registro.
- **Registros y tokens frecuentes:** ERA5 (CDS), Landsat (ERS), NASADEM/VIIRS (Earthdata), ALOS (JAXA), MERIT (Google Form + contraseña), Copernicus GFM (registro + token), ANA API (correo con CPF/CNPJ + JWT). No se creó ninguna cuenta ni se usaron credenciales.
- **Copernicus EMS (`GL-CEMS-EMS`, duplicado) y GFM:** los productos de mapeo EMS son públicos con citación, pero las activaciones solo las solicita un usuario autorizado; GFM requiere token/registro para API y ofrece STAC/portal público. Son relevantes para `DP-015`/`RF-14`, no para monitoreo continuo.
- **NASA VIIRS / Terra:** la página NRT advierte el cese de datos Terra el `2026-12-01` y recomienda productos alternativos; `VCDWD` está listado en archivo y requiere Earthdata Login. El estado formal de MODIS no se verificó en esta corrida.
- **Otras advertencias operativas:** varios sitios son SPA/JS (CEDEI, SIAGUAPY, CEMADEN PED, CEDEI/INTA), WMS/WFS pueden ser públicos sin licencia clara, y hubo `403` (NASA Earthdata), timeouts (WIS2 INMET, WFS/visor DINAGUA, THREDDS CPC) y una página principal JAXA redirigida a mantenimiento. Se registraron como limitaciones, sin evasión.
- **Licencias share-alike/no comerciales:** `GL-OSM` (duplicado) y `MERIT` (`ODbL` o `CC BY-NC 4.0`) **no son compatibles directos con `CC-BY-4.0` para bases derivadas**: requieren liberación ODbL separada, revisión legal o exclusión. `INUMET`/`DINAGUA` usan licencia DAG con atribución/cambios; `SIAGUAPY` quedó pendiente porque su URL de licencias es una SPA sin texto verificable. `Copernicus` exige citación/atribución.

### 9.4 Limitaciones

- **Verificación documental y HTTP anónima**, no auditoría legal externa ni prueba de ingesta completa. La compatibilidad con `Apache-2.0` + `CC-BY-4.0` es una evaluación preliminar sujeta a `security-governance-auditor` y asesoría legal/HITL (`RNF-18`, `DP-003`).
- No se descargaron datasets completos ni se procesaron series; se verificaron páginas, metadatos, endpoints pequeños y muestras mínimas. Algunos formatos/cadencias/coberturas exactas quedan para PoC post-Gate o solicitud.
- No se crearon cuentas, no se usaron tokens/API keys, no se enviaron solicitudes ni se levantaron restricciones WAF/Cloudflare; fuentes con `403`/timeout quedaron pendientes o con acceso no verificado.
- Varias páginas son SPA con contenido renderizado por JS (p. ej. licencia Paraguay, CEMADEN PED, INTA SIGA); las citas se limitan a lo observado en HTML/JSON o documentación oficial enlazada.
- La evidencia cruda no se versiona; solo se conservan URL, fecha/hora UTC, HTTP, prefijo/hash y citas breves en `docs/FUENTES_CANDIDATAS.md`.

### 9.5 Pendientes para auditoría, merge y HITL

1. `security-governance-auditor`: revisar las `31` fichas nuevas y los `3` duplicados, en especial las licencias ambiguas (`ICAA`, `IDESF`, `INTA`, `INMET`, `CEMADEN`, `EBY`, `Itaipú`, `Pilcomayo`, `DMH`, `SENAMHI`, `SIAGUAPY`) y condiciones `ND`/`ODbL`.
2. Orquestador/HITL: decidir qué propuestas blancas entran a `FUENTES_LISTA_BLANCA.md` y qué pendientes se tramitan por acceso a la información/contacto institucional; no hacer merge automático.
3. Producto/HITL: priorizar `CEDEI` (condiciones de histórico/registro), `GFM` (calibración SAR `DP-015`) y `ANA`/`INMET` (cuenca alta); resolver `AR-APA-CHACO`/`GL-CEMS-EMS`/`GL-OSM` en merge/HITL.
4. Reevaluar `NASADEM` vs `Copernicus DEM` ya existente para evitar duplicación; reevaluar `ALOS` por mantenimiento del sitio y `NASA VIIRS` por registro/nubes.
5. No marcar `SPIKE-09` como `Hecho` ni aprobar `ADR`/merge hasta completar auditoría y HITL.

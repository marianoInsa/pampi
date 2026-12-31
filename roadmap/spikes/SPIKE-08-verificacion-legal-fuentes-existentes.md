# SPIKE-08: Verificación Legal y Lista Blanca de Fuentes Existentes

| Campo | Valor |
| --- | --- |
| **ID** | `SPIKE-08` |
| **Tarjeta Kanban** | `KB-043` |
| **Título** | Verificación legal, acceso público y clasificación de fuentes existentes |
| **Time-box** | `2 días` |
| **Estado** | `En Investigación` |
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

## 8. Checklist de Cierre (DoD del Spike)

- [ ] Todas las fuentes existentes inventariadas y clasificadas.
- [ ] Cada fuente tiene ficha completa con evidencia, licencia, acceso y medio de solicitud.
- [ ] Fuentes sin acceso/canal/licencia justificadas en lista negra con condición de reevaluación.
- [ ] `docs/FUENTES_DE_DATOS.md`, lista blanca y lista negra actualizados.
- [ ] Revisión de `security-governance-auditor` y aprobación HITL registradas.

# SPIKE-09: Descubrimiento de Fuentes Públicas Adicionales

| Campo | Valor |
| --- | --- |
| **ID** | `SPIKE-09` |
| **Tarjeta Kanban** | `KB-044` |
| **Título** | Descubrimiento, acceso público y clasificación de nuevas fuentes |
| **Time-box** | `3 días` |
| **Estado** | `En Investigación` |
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

- [ ] Al menos ~25 candidatas nuevas evaluadas y documentadas.
- [ ] Cada candidata con ficha completa, evidencia, licencia, acceso y medio de solicitud.
- [ ] Propuestas blancas, pendientes y negras separadas con justificación.
- [ ] Descartadas con motivo, evidencia y condición de reevaluación.
- [ ] Revisión de `security-governance-auditor` y entrega para merge/HITL.

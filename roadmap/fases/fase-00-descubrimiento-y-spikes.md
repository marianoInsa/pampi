# Fase 0: Descubrimiento, Spikes y Decisiones de Diseño

| Campo | Valor |
| --- | --- |
| **Objetivo** | Resolver toda incertidumbre técnica, hidrológica, cartográfica y de gobernanza mediante Spikes *time-boxed* antes de escribir código de producción. |
| **Prerequisito (Entrada)** | Propuesta [PROPUESTA_PROYECTO_PAMPI.md](../../docs/PROPUESTA_PROYECTO_PAMPI.md), catálogo [FUENTES_DE_DATOS.md](../../docs/FUENTES_DE_DATOS.md), referencia [STACK_EXPLORATORIO.md](../../docs/STACK_EXPLORATORIO.md) y marco [Kanban](../kanban-operativo.md). |
| **Gate de Salida** | **Gate Arquitectónico**: `SPIKE-01..07` cerrados, `ADR-001..008` aprobados y decisiones `DP-*` `Pre-Gate Arquitectónico` cerradas. |

---

## Alcance de la Fase

- **Decisiones Pendientes**: `DP-001` a `DP-016` ([decisiones-pendientes.md](../decisiones-pendientes.md)).
- **Requisitos cubiertos**: `RD-04`, `RNF-03`, `RNF-16`, `RNF-18`, más todos los requisitos que motivan los Spikes.

---

## Tarjetas Kanban de la Fase

| ID | Título | Clase de Servicio | Vínculos | Criterios de Salida |
| --- | --- | --- | --- | --- |
| **KB-001** | Ejecutar `SPIKE-01`: Arquitectura Medallón, almacenamiento columnar/raster y austeridad | `Spike` | [SPIKE-01](../spikes/SPIKE-01-arquitectura-medallon-storage-y-austeridad.md) | 3 alternativas evaluadas, PoC en hardware moderado (`<= 8 GB` RAM) y borrador `ADR-001`. |
| **KB-002** | Ejecutar `SPIKE-02`: Contratos declarativos, fuentes reales, orquestación y fusión | `Spike` | [SPIKE-02](../spikes/SPIKE-02-contratos-ingesta-fuentes-y-fusion-consenso.md) | PoC sobre 3+ fuentes reales con licencias/latencias documentadas, prueba de aislamiento y borrador `ADR-002`. |
| **KB-003** | Ejecutar `SPIKE-03`: Grafo Hidrológico Maestro, remanso y motor mecánico | `Spike` | [SPIKE-03](../spikes/SPIKE-03-grafo-hidrologico-remanso-y-motor-mecanico.md) | PoC de subgrafo con confluencia y remanso (`< 5 ms`), lags deterministas y borrador `ADR-003`. |
| **KB-004** | Ejecutar `SPIKE-04`: Catálogo topográfico 2D, ceros locales y calibración satelital SAR | `Spike` | [SPIKE-04](../spikes/SPIKE-04-catalogo-topografico-2d-y-calibracion-radar.md) | PoC DEM + manchas históricas SAR con métricas de ajuste y borrador `ADR-004`. |
| **KB-005** | Ejecutar `SPIKE-05`: Predicción bajo demanda, caché hidrológico, explicabilidad y anti-fuga | `Spike` | [SPIKE-05](../spikes/SPIKE-05-prediccion-bajo-demanda-cache-y-anti-fuga.md) | PoC backtesting *point-in-time* en CPU (`< 500 ms` sin caché), cero fuga temporal y borrador `ADR-005`. |
| **KB-006** | Ejecutar `SPIKE-06`: Cartografía progresiva, API, exportación trazable y observabilidad | `Spike` | [SPIKE-06](../spikes/SPIKE-06-cartografia-progresiva-api-export-y-observabilidad.md) | PoC WebGL + hidrograma con bandas en `Slow 4G`, exportación con linaje y borrador `ADR-006`. |
| **KB-007** | Ejecutar `SPIKE-07`: UX cartográfica multinivel, rigor científico y cierre `DP-*` | `Spike` | [SPIKE-07](../spikes/SPIKE-07-ux-cartografica-honestidad-cientifica-y-cierre-dp.md) | Wireframes desktop/móvil, paletas daltonismo, cierre `DP-*` Pre-Gate y borradores `ADR-007..008`. |
| **KB-008** | Aprobación formal de `ADR-001..008` y cierre del Gate Arquitectónico | `Calibración / QA` | [adrs/README.md](../adrs/README.md) | Los 8 ADRs en estado `Aprobado` por el propietario humano. |
| **KB-009** | Definir política de licencias, atribución, privacidad sin PII y gobierno de datos (`RNF-18`) | `Licencias / Seguridad / Privacidad` | `RD-04`, `RNF-18`, `DP-003` | Política de licencias OSS, matriz de compatibilidad con fuentes y reglas de cero PII aprobadas. |
| **KB-043** | Ejecutar `SPIKE-08`: Verificación legal y lista blanca de fuentes existentes | `Spike` | [SPIKE-08](../spikes/SPIKE-08-verificacion-legal-fuentes-existentes.md) | Fuentes existentes clasificadas con evidencia, medio de solicitud y listas blanca/negra; auditoría y HITL. |
| **KB-044** | Ejecutar `SPIKE-09`: Descubrimiento de fuentes públicas adicionales | `Spike` | [SPIKE-09](../spikes/SPIKE-09-descubrimiento-fuentes-publicas-adicionales.md) | ≥~25 candidatas evaluadas, canal público de solicitud, propuestas blancas/negras y auditoría. |

---

## Riesgos de la Fase y Mitigación

- **Riesgo**: Sesgo prematuro hacia el stack exploratorio sin contrastar alternativas. **Mitigación**: exigir al menos 3 alternativas reales y PoCs medibles en cada Spike.
- **Riesgo**: Arrancar implementación sin cerrar cuenca piloto (`DP-001`) ni datum vertical (`DP-007`). **Mitigación**: `KB-007` y `KB-008` bloquean la transición a `Fase 1`.

## Gate de Salida Verificable

- [ ] `KB-001` a `KB-009` en columna `Hecho`.
- [ ] `ADR-001` a `ADR-008` en estado `Aprobado`.
- [ ] Decisiones `DP-*` marcadas como `Pre-Gate Arquitectónico` cerradas.

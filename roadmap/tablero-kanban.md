# Tablero Kanban Maestro — PAMPI

> Reglas de flujo, límites WIP y políticas DoR/DoD en [kanban-operativo.md](kanban-operativo.md).  
> **Gate Arquitectónico activo**: ninguna tarjeta de `Fase 1+` puede pasar a `En Progreso` hasta cerrar `KB-001`..`KB-008` (`SPIKE-01..07` + `ADR-001..008`).

---

## Resumen de WIP Actual

| Columna | WIP Actual | WIP Máximo | Estado |
| --- | ---: | ---: | --- |
| **Ready / Refinado** | 0 | 4 | Disponible |
| **En Investigación (Spikes)** | 0 | 2 | Disponible |
| **En Progreso** | 0 | 2 | Disponible (bloqueado hasta Gate Arquitectónico para Fase 1+) |
| **En Revisión / QA** | 2 | 2 | Ocupado (`KB-043`, `KB-044`; pendiente HITL) |
| **Bloqueado** | 0 | Alerta >48h | Limpio |
| **Hecho (Done)** | 4 | — | `KB-001`, `KB-002`, `KB-003`, `KB-007` |

---

## Ready / Refinado (WIP: 0/4)

| ID | Título | Fase | Clase | Referencia |
| --- | --- | --- | --- | --- |
| — | *(Vacío)* | — | — | — |

---

## En Investigación (Spikes) (WIP: 0/2)

| ID | Título | Fase | Clase | Referencia |
| --- | --- | --- | --- | --- |
| — | *(Vacío)* | — | — | — |

---

## En Progreso (WIP: 0/2)

| ID | Título | Fase | Clase | Referencia |
| --- | --- | --- | --- | --- |
| — | *(Vacío)* | — | — | — |

---

## En Revisión / QA (WIP: 2/2)

| ID | Título | Fase | Clase | Referencia |
| --- | --- | --- | --- | --- |
| **KB-043** | Ejecutar `SPIKE-08`: Verificación legal y lista blanca de fuentes existentes | Fase 0 | `Spike` | [SPIKE-08](spikes/SPIKE-08-verificacion-legal-fuentes-existentes.md) |
| **KB-044** | Ejecutar `SPIKE-09`: Descubrimiento de fuentes públicas adicionales | Fase 0 | `Spike` | [SPIKE-09](spikes/SPIKE-09-descubrimiento-fuentes-publicas-adicionales.md) |

---

## Bloqueado

| ID | Título | Motivo de Bloqueo | Referencia |
| --- | --- | --- | --- |
| — | *(Sin bloqueos)* | — | — |

---

## Hecho (Done)

| ID | Título | Fase | Fecha Cierre | Referencia |
| --- | --- | --- | --- | --- |
| **KB-001** | Ejecutar `SPIKE-01`: Arquitectura Medallón, almacenamiento columnar/raster y austeridad | Fase 0 | `2026-12-30` | [SPIKE-01](spikes/SPIKE-01-arquitectura-medallon-storage-y-austeridad.md) (`ADR-001` Aprobado) |
| **KB-002** | Ejecutar `SPIKE-02`: Contratos declarativos, fuentes reales, orquestación y fusión | Fase 0 | `2026-12-31` | [SPIKE-02](spikes/SPIKE-02-contratos-ingesta-fuentes-y-fusion-consenso.md) (`ADR-002` Aprobado) |
| **KB-003** | Ejecutar `SPIKE-03`: Grafo Hidrológico Maestro, remanso y motor mecánico | Fase 0 | `2026-12-31` | [SPIKE-03](spikes/SPIKE-03-grafo-hidrologico-remanso-y-motor-mecanico.md) (`ADR-003` Aprobado) |
| **KB-007** | Ejecutar `SPIKE-07`: UX cartográfica multinivel, rigor científico y cierre `DP-*` | Fase 0 | `2026-12-30` | [SPIKE-07](spikes/SPIKE-07-ux-cartografica-honestidad-cientifica-y-cierre-dp.md) (`ADR-007`, `ADR-008` Aprobados) |

---

## Backlog Priorizado por Fase

### Fase 0 — Descubrimiento y Spikes (Pendiente de Refinado)
| ID | Título | Clase | Referencia |
| --- | --- | --- | --- |
| **KB-004** | Ejecutar `SPIKE-04`: Catálogo topográfico 2D, ceros locales y calibración satelital SAR | `Spike` | [SPIKE-04](spikes/SPIKE-04-catalogo-topografico-2d-y-calibracion-radar.md) |
| **KB-005** | Ejecutar `SPIKE-05`: Predicción bajo demanda, caché hidrológico, explicabilidad y anti-fuga | `Spike` | [SPIKE-05](spikes/SPIKE-05-prediccion-bajo-demanda-cache-y-anti-fuga.md) |
| **KB-006** | Ejecutar `SPIKE-06`: Cartografía progresiva, API, exportación trazable y observabilidad | `Spike` | [SPIKE-06](spikes/SPIKE-06-cartografia-progresiva-api-export-y-observabilidad.md) |
| **KB-008** | Aprobación formal de `ADR-001..008` y cierre del Gate Arquitectónico | `Calibración / QA` | [Fase 0](fases/fase-00-descubrimiento-y-spikes.md) |
| **KB-009** | Definir política de licencias, atribución, privacidad sin PII y gobierno de datos (`RNF-18`) | `Licencias / Seguridad / Privacidad` | [Fase 0](fases/fase-00-descubrimiento-y-spikes.md) |

### Fase 1 — Fundaciones, Medallón e Ingesta Contractual
| ID | Título | Clase | Referencia |
| --- | --- | --- | --- |
| **KB-010** | Scaffolding del repositorio, entorno reproducible, CI/CD y observabilidad base | `Calibración / QA` | [Fase 1](fases/fase-01-fundaciones-medallon-e-ingesta.md) |
| **KB-011** | Contratos declarativos de 5 entidades canónicas y registro *plug-and-play* de conectores | `Feature P0` | [Fase 1](fases/fase-01-fundaciones-medallon-e-ingesta.md) |
| **KB-012** | Capa Bronce inmutable con particionamiento, linaje y reingesta histórica | `Feature P0` | [Fase 1](fases/fase-01-fundaciones-medallon-e-ingesta.md) |
| **KB-013** | Conectores iniciales desacoplados por cadencia para cuenca piloto (`DP-002`) | `Feature P0` | [Fase 1](fases/fase-01-fundaciones-medallon-e-ingesta.md) |
| **KB-014** | Capa Plata: armonización UTC/espacial/vertical, anti-fuga temporal y control de calidad físico | `Rigor Científico / Fuga Temporal` | [Fase 1](fases/fase-01-fundaciones-medallon-e-ingesta.md) |
| **KB-015** | Capa Plata: fusión multi-fuente por consenso dinámico e índice de confianza | `Feature P0` | [Fase 1](fases/fase-01-fundaciones-medallon-e-ingesta.md) |
| **KB-016** | Suite de resiliencia ante fallas externas, idempotencia y auditoría de licencias de fuentes | `Calibración / QA` | [Fase 1](fases/fase-01-fundaciones-medallon-e-ingesta.md) |

### Fase 2 — Grafo Hidrológico, Motor Mecánico y Catálogo 2D
| ID | Título | Clase | Referencia |
| --- | --- | --- | --- |
| **KB-017** | Grafo Hidrológico Maestro: subcuencas, cauces, aguas arriba, drenaje local y remanso | `Feature P0` | [Fase 2](fases/fase-02-grafo-hidrologico-y-motor-mecanico.md) |
| **KB-018** | Motor de delimitación mecánica por localidad, división administrativa o coordenada | `Feature P0` | [Fase 2](fases/fase-02-grafo-hidrologico-y-motor-mecanico.md) |
| **KB-019** | Alineación temporal determinista por tiempos de tránsito de onda de crecida | `Feature P0` | [Fase 2](fases/fase-02-grafo-hidrologico-y-motor-mecanico.md) |
| **KB-020** | Cálculo continuo de indicadores físicos (lluvia acumulada, gradientes, anomalías, umbrales) | `Feature P0` | [Fase 2](fases/fase-02-grafo-hidrologico-y-motor-mecanico.md) |
| **KB-021** | Catálogo topográfico 2D por incrementos de nivel calibrable con manchas satelitales SAR | `Calibración / QA` | [Fase 2](fases/fase-02-grafo-hidrologico-y-motor-mecanico.md) |
| **KB-022** | Vistas de Capa Oro optimizadas y validación de pertinencia hidrológica (`CE-02`) | `Feature P0` | [Fase 2](fases/fase-02-grafo-hidrologico-y-motor-mecanico.md) |

### Fase 3 — Mapa Interactivo *Near Real-Time* (0–24 h)
| ID | Título | Clase | Referencia |
| --- | --- | --- | --- |
| **KB-023** | Entrega cartográfica progresiva y API de estado actual consolidado (0–24 h) | `Feature P0` | [Fase 3](fases/fase-03-mapa-interactivo-near-real-time.md) |
| **KB-024** | Mapa interactivo base y capas temáticas independientes con paletas accesibles (`RNF-13`) | `Feature P0` | [Fase 3](fases/fase-03-mapa-interactivo-near-real-time.md) |
| **KB-025** | Inspector de estación/tramo: series temporales, umbrales, fuentes y nivel de confianza | `Feature P0` | [Fase 3](fases/fase-03-mapa-interactivo-near-real-time.md) |
| **KB-026** | Línea de tiempo reciente, atribución persistente de fuentes y aviso oficial (`RF-26`) | `Feature P0` | [Fase 3](fases/fase-03-mapa-interactivo-near-real-time.md) |
| **KB-027** | Diseño responsivo móvil y verificación de fluidez cartográfica (`RNF-01`, `RNF-14`) | `Calibración / QA` | [Fase 3](fases/fase-03-mapa-interactivo-near-real-time.md) |

### Fase 4 — Predicción Localizada Bajo Demanda y Explicabilidad
| ID | Título | Clase | Referencia |
| --- | --- | --- | --- |
| **KB-028** | Caché por unidad hidrológica y extractor acotado con prevención estructural de fuga temporal | `Rigor Científico / Fuga Temporal` | [Fase 4](fases/fase-04-prediccion-bajo-demanda-y-explicabilidad.md) |
| **KB-029** | Etapa 1D corto plazo (1–15 días) con bandas de incertidumbre (bajo, esperado, severo) | `Feature P0` | [Fase 4](fases/fase-04-prediccion-bajo-demanda-y-explicabilidad.md) |
| **KB-030** | Calibrador probabilístico de mediano/largo plazo (hasta 4 meses) y simulador condicional | `Feature P0` | [Fase 4](fases/fase-04-prediccion-bajo-demanda-y-explicabilidad.md) |
| **KB-031** | Proyección cartográfica 2D en mapa y deslizador temporal día a día con bandas | `Feature P0` | [Fase 4](fases/fase-04-prediccion-bajo-demanda-y-explicabilidad.md) |
| **KB-032** | Panel de explicabilidad causal (lluvia local vs. crecida aguas arriba vs. remanso) | `Feature P0` | [Fase 4](fases/fase-04-prediccion-bajo-demanda-y-explicabilidad.md) |
| **KB-033** | Integración E2E de predicción bajo demanda y verificación de latencia interactiva (`RNF-02`) | `Calibración / QA` | [Fase 4](fases/fase-04-prediccion-bajo-demanda-y-explicabilidad.md) |

### Fase 5 — Auditoría, Backtesting y Validación en Cuenca Piloto
| ID | Título | Clase | Referencia |
| --- | --- | --- | --- |
| **KB-034** | Archivo inmutable de predicciones y backtesting automático continuo con métricas públicas | `Calibración / QA` | [Fase 5](fases/fase-05-auditoria-validacion-y-piloto-cuenca.md) |
| **KB-035** | Exportación abierta y trazable de series, indicadores y predicciones con metadatos de linaje | `Feature P0` | [Fase 5](fases/fase-05-auditoria-validacion-y-piloto-cuenca.md) |
| **KB-036** | Auditoría integral de seguridad, licencias (`RNF-18`), privacidad sin PII y cero fuga temporal | `Licencias / Seguridad / Privacidad` | [Fase 5](fases/fase-05-auditoria-validacion-y-piloto-cuenca.md) |
| **KB-037** | Pruebas de concurrencia de caché, austeridad operativa y degradación controlada | `Calibración / QA` | [Fase 5](fases/fase-05-auditoria-validacion-y-piloto-cuenca.md) |
| **KB-038** | Validación integral en cuenca piloto (`CE-01..04`) y decisión Go/No-Go Release v1.0 | `Calibración / QA` | [Fase 5](fases/fase-05-auditoria-validacion-y-piloto-cuenca.md) |

### Fase 6 — Escalabilidad Comunitaria y Nuevas Cuencas (`Post-Release v1.0`)
| ID | Título | Clase | Referencia |
| --- | --- | --- | --- |
| **KB-039** | Kit y guía de contribución *Plug-and-Play* con validación automatizada en PRs (`RD-04`) | `Evolución Comunitaria` | [Fase 6](fases/fase-06-escalabilidad-comunitaria-y-nuevas-cuencas.md) |
| **KB-040** | Incorporación de segunda cuenca/región sin cambios en el núcleo (`RNF-04`) | `Evolución Comunitaria` | [Fase 6](fases/fase-06-escalabilidad-comunitaria-y-nuevas-cuencas.md) |
| **KB-041** | Internacionalización completa multi-idioma y múltiples sistemas de unidades (`RNF-15`) | `Evolución Comunitaria` | [Fase 6](fases/fase-06-escalabilidad-comunitaria-y-nuevas-cuencas.md) |
| **KB-042** | Despliegue y evaluación comparativa en paralelo de modelos predictivos alternativos (`RNF-05`) | `Evolución Comunitaria` | [Fase 6](fases/fase-06-escalabilidad-comunitaria-y-nuevas-cuencas.md) |

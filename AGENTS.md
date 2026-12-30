# AGENTS.md — PAMPI (Plataforma Abierta de Monitoreo y Predicción de Inundaciones)

Plataforma abierta, orientada a los datos (*Data-Centric*), para monitoreo hidrológico casi en tiempo real y predicción localizada bajo demanda de crecidas fluviales e inundaciones.

> **Estado actual**: `Fase 0 (Descubrimiento y Spikes)`. Aún **no** existe stack definitivo aprobado ni código de producción.

---

## Fuentes de Verdad

- Propuesta y especificación fundacional (inmutable): [docs/PROPUESTA_PROYECTO_PAMPI.md](docs/PROPUESTA_PROYECTO_PAMPI.md)
- Catálogo exploratorio de fuentes de datos (vivo): [docs/FUENTES_DE_DATOS.md](docs/FUENTES_DE_DATOS.md)
- Análisis exploratorio de stack técnico (hipótesis inicial para Spikes): [docs/STACK_EXPLORATORIO.md](docs/STACK_EXPLORATORIO.md)
- Roadmap por fases y marco Kanban: [roadmap/README.md](roadmap/README.md) y [roadmap/kanban-operativo.md](roadmap/kanban-operativo.md)
- Tablero vivo y decisiones pendientes: [roadmap/tablero-kanban.md](roadmap/tablero-kanban.md) y [roadmap/decisiones-pendientes.md](roadmap/decisiones-pendientes.md)
- Manual y enrutamiento de agentes: [.agents/README.md](.agents/README.md)

---

## Comandos del Proyecto

> Sección viva: en `Fase 0` no hay stack definitivo ni código de producción. Completar comandos exactos de entorno, lint, tipado, tests y despliegue en `KB-010` tras superar el Gate Arquitectónico (`ADR-001..008`).

---

## Flujo Kanban y Orquestación (1 Dev + Agentes)

- **Límites WIP obligatorios**: `Ready: 4` | `En Investigación (Spikes): 2` | `En Progreso: 2` | `En Revisión / QA: 2`.
- **Regla de Pull**: si `En Revisión / QA` está en `2/2`, no jalar trabajo nuevo a `En Progreso` hasta liberar espacio.
- **Patrón Orquestador-Especialistas**:
  1. El agente principal actúa como **Orquestador**: lee `KB-XXX`, verifica Gate y WIP, delega al especialista adecuado y sintetiza resultados para el humano.
  2. Los subagentes en [.agents/agents/](.agents/agents/) operan en **contexto aislado**: entregar siempre `KB-XXX`, IDs (`RD-*`, `RF-*`, `RNF-*`, `CE-*`), rutas exactas y criterio de salida; exigir respuestas resumidas (sin logs crudos).
  3. Toda tarjeta que toque fuentes/licencias, privacidad, prevención de fuga temporal, contratos externos o seguridad requiere revisión obligatoria de `security-governance-auditor` antes de pasar a `Hecho`.

### Enrutamiento Rápido de Especialistas

| Rol (`name`) | Cuándo delegar | Acceso |
| --- | --- | --- |
| `architect-researcher` | Spikes técnicos (`SPIKE-01..06`), evaluación de `STACK_EXPLORATORIO.md`, austeridad operativa y borradores `ADR-001..006` | Solo lectura / docs Spike-ADR |
| `cartography-ux-specialist` | `SPIKE-07`, UX cartográfica progresiva, paletas daltonismo (`RNF-13`), móvil (`RNF-14`), incertidumbre/confianza y cierre `DP-*` | Solo lectura / docs UX |
| `data-ingestion-engineer` | Contratos declarativos, conectores desacoplados, Capa Bronce/Plata, armonización temporal/vertical, QC y fusión por consenso (`RF-01..09`) | Código ingesta/datos (post-Gate) |
| `hydrology-gis-engineer` | Grafo Hidrológico Maestro (incl. remanso `RD-01`), alineación temporal, indicadores mecánicos, catálogo 2D SAR y Capa Oro (`RF-10..14`) | Código hidrología/GIS (post-Gate) |
| `ml-forecasting-engineer` | Inferencia 1D corto plazo (1–15d con bandas), calibrador estacional + escenarios, caché, explicabilidad causal y backtesting (`RF-19..24`) | Código predictivo/ML (post-Gate) |
| `frontend-gis-engineer` | Mapa interactivo progresivo, capas temáticas, inspección, timelines, sliders, exportación trazable, atribución e i18n (`RF-15..18`, `RF-25..26`) | Código frontend/API entrega (post-Gate) |
| `qa-validation-engineer` | Pruebas de contrato, idempotencia, property-based testing hidrológico, anti-fuga temporal (`RNF-11`), backtesting y verificación `CE-01..04` | Tests, fixtures y benchmarks |
| `security-governance-auditor` | Auditoría de licencias/atribución (`RNF-18`), privacidad sin PII, aislamiento de fallas, secretos/OPSEC, fuga temporal y rigor científico | **Estrictamente solo lectura** |

---

## Guardrails y Límites (No Negociables)

1. **Gate Arquitectónico**: prohibido comprometer stack definitivo, instalar dependencias de producción o escribir código de aplicación antes de cerrar `SPIKE-01..07` y aprobar `ADR-001..008`.
2. **Gate Release v1.0**: prohibido iniciar `Fase 6` antes de validar `CE-01..04` y las auditorías integrales de `Fase 5`.
3. **Inmutabilidad de la propuesta fundacional**: nunca modificar [docs/PROPUESTA_PROYECTO_PAMPI.md](docs/PROPUESTA_PROYECTO_PAMPI.md) salvo instrucción explícita del propietario.
4. **Prevención de fuga temporal y rigor científico (`RNF-11`, `RNF-12`)**: separar estrictamente fecha de ocurrencia, fecha de emisión y fecha objetivo; exponer siempre bandas de incertidumbre e índice de confianza; prohibido emitir determinismo fuera de límites físicos.
5. **Austeridad operativa (`RNF-03`, `RNF-06`)**: prohibido introducir simulación hidráulica global continua; toda inferencia predictiva opera bajo demanda acotada por Grafo Hidrológico con caché por unidad hidrológica.
6. **Licencias, atribución, privacidad y secretos (`RNF-18`)**: preservar y atribuir licencias de fuentes abiertas, abstenerse de recolectar PII innecesaria de ciudadanos y nunca versionar credenciales, `.env` ni detalles OPSEC.
7. **Human-in-the-Loop (HITL)**: solo el propietario humano aprueba `ADR-XXX`, cierra `DP-XXX`, mueve tarjetas a `Hecho`, ejecuta `git push` o despliega en producción.

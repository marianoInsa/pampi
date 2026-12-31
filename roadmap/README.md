# Roadmap de Ejecución — PAMPI

Este directorio contiene la planificación por fases bajo el framework **Kanban** para diseñar, construir y validar **PAMPI**, tomando como base [docs/PROPUESTA_PROYECTO_PAMPI.md](../docs/PROPUESTA_PROYECTO_PAMPI.md), [docs/FUENTES_DE_DATOS.md](../docs/FUENTES_DE_DATOS.md) y la hipótesis exploratoria de [docs/STACK_EXPLORATORIO.md](../docs/STACK_EXPLORATORIO.md).

> **Principio de diseño del roadmap**: ningún motor de almacenamiento, orquestador, modelo predictivo o framework visual se asume por adelantado. Toda decisión técnica clave pasa primero por **Spikes de Investigación** en `Fase 0` hasta aprobar los `ADR-001` a `ADR-008`.

---

## Restricciones Rectoras del Proyecto

1. **Arquitectura Centrada en los Datos (*Data-Centric*)**: contratos declarativos en los bordes, Capa Bronce inmutable con linaje, Capa Plata armonizada y fusionada con índice de confianza, Capa Oro para consumo analítico y cartográfico.
2. **Conectividad Hidrológica Real (`RD-01`, `RF-10..11`)**: el recorte territorial se resuelve por Grafo Hidrológico (aportes aguas arriba, drenaje local y efectos de remanso aguas abajo), no por proximidad geográfica.
3. **Determinismo Mecánico Primero, ML Acotado**: limpieza, alineación temporal por tiempos de tránsito, indicadores físicos y traducción 1D→2D se resuelven mecánicamente; los modelos predictivos operan solo bajo demanda sobre la unidad hidrológica solicitada.
4. **Austeridad Operativa y Caché (`RNF-03`, `RNF-06`)**: cero simulación global continua; cómputo de inferencia acotado y reutilizado por caché de unidad hidrológica.
5. **Rigor Científico, Anti-Fuga y Transparencia (`RF-09`, `RF-26`, `RNF-11..12`, `RNF-18`)**: separación estricta de fechas de ocurrencia/emisión/objetivo, bandas de incertidumbre obligatorias, preservación de licencias/atribución y aviso orientativo frente a alertas oficiales.

---

## Mapa de Fases y Gates

```mermaid
flowchart LR
    F0["Fase 0: Descubrimiento,\nSpikes 01..07 y Cierre DP"]
    G1{"Gate Arquitectónico:\nADR-001..008 + DP Pre-Gate"}
    F1["Fase 1: Fundaciones,\nMedallón e Ingesta Contractual"]
    F2["Fase 2: Grafo Hidrológico,\nMotor Mecánico y Catálogo 2D"]
    F3["Fase 3: Mapa Interactivo\nNear Real-Time (0-24h)"]
    F4["Fase 4: Predicción Bajo\nDemanda y Explicabilidad"]
    F5["Fase 5: Auditoría, Backtesting\ny Validación Cuenca Piloto"]
    G2{"Gate Release v1.0:\nCE-01..04 + Auditoría Integral"}
    F6["Fase 6: Escalabilidad Comunitaria\ny Nuevas Cuencas"]

    F0 --> G1 --> F1 --> F2 --> F3 --> F4 --> F5 --> G2 --> F6
```

---

## Índice de Documentación del Roadmap

### Gobernanza y Tablero Kanban
| Documento | Propósito |
| --- | --- |
| [kanban-operativo.md](kanban-operativo.md) | Columnas, límites WIP para 1 dev + agentes, clases de servicio, DoR/DoD y Gates |
| [tablero-kanban.md](tablero-kanban.md) | Tablero vivo con todas las tarjetas (`KB-001` a `KB-042`) |
| [decisiones-pendientes.md](decisiones-pendientes.md) | Registro y cierre de `DP-001` a `DP-016` |
| [trazabilidad-requisitos.md](trazabilidad-requisitos.md) | Cobertura 100% de `RD-01..04`, `RF-01..26`, `RNF-01..18` y `CE-01..04` |
| [adrs/README.md](adrs/README.md) | Índice de *Architecture Decision Records* (`ADR-001` a `ADR-008`) |

### Spikes de Investigación (`Fase 0`)
| Documento | Pregunta central | ADRs |
| --- | --- | --- |
| [spikes/README.md](spikes/README.md) | Orden de ejecución, oleadas (`WIP = 2`) y criterios transversales | `ADR-001..008` |
| [SPIKE-01](spikes/SPIKE-01-arquitectura-medallon-storage-y-austeridad.md) | Almacenamiento Medallón, motores vectorizados y austeridad operativa | `ADR-001` |
| [SPIKE-02](spikes/SPIKE-02-contratos-ingesta-fuentes-y-fusion-consenso.md) | Contratos declarativos, conectores, orquestación y fusión multi-fuente | `ADR-002` |
| [SPIKE-03](spikes/SPIKE-03-grafo-hidrologico-remanso-y-motor-mecanico.md) | Grafo Hidrológico Maestro, efecto remanso y preprocesamiento mecánico | `ADR-003` |
| [SPIKE-04](spikes/SPIKE-04-catalogo-topografico-2d-y-calibracion-radar.md) | Catálogo topográfico 2D, equivalencia vertical y calibración satelital SAR | `ADR-004` |
| [SPIKE-05](spikes/SPIKE-05-prediccion-bajo-demanda-cache-y-anti-fuga.md) | Inferencia 1D bajo demanda, bandas, explicabilidad, caché y anti-fuga temporal | `ADR-005` |
| [SPIKE-06](spikes/SPIKE-06-cartografia-progresiva-api-export-y-observabilidad.md) | Entrega cartográfica progresiva, API, exportación trazable y observabilidad | `ADR-006` |
| [SPIKE-07](spikes/SPIKE-07-ux-cartografica-honestidad-cientifica-y-cierre-dp.md) | UX cartográfica multinivel, daltonismo, rigor científico y cierre de `DP-*` | `ADR-007`, `ADR-008` |

### Fases de Ejecución
| Fase | Documento | Foco principal |
| --- | --- | --- |
| **Fase 0** | [fase-00-descubrimiento-y-spikes.md](fases/fase-00-descubrimiento-y-spikes.md) | Spikes técnicos/UX, `ADR-001..008`, política de licencias/privacidad y cierre `DP-*` |
| **Fase 1** | [fase-01-fundaciones-medallon-e-ingesta.md](fases/fase-01-fundaciones-medallon-e-ingesta.md) | Scaffolding/CI, contratos declarativos, Bronce inmutable, conectores y Plata fusionada |
| **Fase 2** | [fase-02-grafo-hidrologico-y-motor-mecanico.md](fases/fase-02-grafo-hidrologico-y-motor-mecanico.md) | Grafo Hidrológico Maestro, alineación temporal, indicadores, catálogo 2D SAR y Oro |
| **Fase 3** | [fase-03-mapa-interactivo-near-real-time.md](fases/fase-03-mapa-interactivo-near-real-time.md) | Entrega progresiva, mapa interactivo (0–24h), inspector, timeline y móvil |
| **Fase 4** | [fase-04-prediccion-bajo-demanda-y-explicabilidad.md](fases/fase-04-prediccion-bajo-demanda-y-explicabilidad.md) | Caché por unidad hidrológica, modelos 1D corto/largo plazo, proyección 2D y explicabilidad |
| **Fase 5** | [fase-05-auditoria-validacion-y-piloto-cuenca.md](fases/fase-05-auditoria-validacion-y-piloto-cuenca.md) | Backtesting continuo, exportación trazable, auditoría integral y piloto (`CE-01..04`) |
| **Fase 6** | [fase-06-escalabilidad-comunitaria-y-nuevas-cuencas.md](fases/fase-06-escalabilidad-comunitaria-y-nuevas-cuencas.md) | Contribución abierta *Plug-and-Play*, nuevas cuencas, i18n completa y modelos en paralelo |

### Plantillas
- [plantilla-spike.md](plantillas/plantilla-spike.md)
- [plantilla-adr.md](plantillas/plantilla-adr.md)

---

## Cómo Arrancar Hoy

1. Abrir [tablero-kanban.md](tablero-kanban.md) y verificar los ítems en `En Investigación (Spikes)`.
2. Ejecutar la **Oleada de Fuentes** con **`KB-043` (`SPIKE-08`)** y **`KB-044` (`SPIKE-09`)** en `En Investigación (Spikes)` (`WIP = 2/2`).
3. Delegar a `architect-researcher` usando el contrato de [.agents/README.md](../.agents/README.md); verificar legalmente fuentes existentes, descubrir fuentes públicas adicionales y construir `docs/FUENTES_LISTA_BLANCA.md` / `docs/FUENTES_LISTA_NEGRA.md` con auditoría de `security-governance-auditor`.
4. Completar las Oleadas 3 y 4 (`SPIKE-04..06`) hasta superar el **Gate Arquitectónico** antes de crear código de producción en `Fase 1`.

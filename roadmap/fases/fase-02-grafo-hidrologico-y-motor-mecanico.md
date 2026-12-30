# Fase 2: Grafo Hidrológico, Motor Mecánico y Catálogo 2D

| Campo | Valor |
| --- | --- |
| **Objetivo** | Construir el Grafo Hidrológico Maestro, el preprocesamiento mecánico determinista y el catálogo topográfico 2D calibrado con radar satelital en Capa Oro. |
| **Prerequisito (Entrada)** | `Fase 1` completada (`Capa Plata` consolidada) y `ADR-003`, `ADR-004` aprobados. |
| **Gate de Salida** | Recorte hidrológico por localidad/coordenada verificado (`CE-02`), indicadores mecánicos actualizados y catálogo 2D calibrado en Capa Oro. |

---

## Alcance de la Fase

- **Requisitos cubiertos**: `RD-01`, `RF-07`, `RF-10..14`, `RNF-04`, `RNF-10`, `CE-02`.
- **Decisiones Pendientes a cerrar antes de ejecutar**: `DP-011` (representación de remanso), `DP-015` (calibración SAR y defensas urbanas).

---

## Tarjetas Kanban de la Fase

| ID | Título | Clase de Servicio | Vínculos | Criterios de Salida |
| --- | --- | --- | --- | --- |
| **KB-017** | Grafo Hidrológico Maestro: subcuencas, cauces, aguas arriba, drenaje local y remanso | `Feature P0` | `RD-01`, `RF-10`, `RNF-04`, `CE-02` | Topología dirigida cargable por datos declarativos con aristas diferenciadas (aguas arriba, local, remanso). |
| **KB-018** | Motor de delimitación mecánica por localidad, división administrativa o coordenada | `Feature P0` | `RF-11`, `CE-02` | Consulta de cualquier punto en cuenca piloto devuelve unidad hidrológica exacta y estaciones/cauces relevantes. |
| **KB-019** | Alineación temporal determinista por tiempos de tránsito de onda de crecida | `Feature P0` | `RF-13`, `ADR-003` | Series aguas arriba entregadas con desfase físico calculado por longitud y pendiente hacia el punto objetivo. |
| **KB-020** | Cálculo continuo de indicadores físicos (lluvia acumulada, gradientes, anomalías, umbrales) | `Feature P0` | `RF-12`, `ADR-003` | Indicadores actualizados por subcuenca y estación (ventanas múltiples, tasas de ascenso/descenso, proximidad a alerta/evacuación). |
| **KB-021** | Catálogo topográfico 2D por incrementos de nivel calibrable con manchas satelitales SAR | `Calibración / QA` | `RF-07`, `RF-14`, `RNF-04`, `ADR-004` | Biblioteca precomputada por paso discreto (`DP-006`) calibrada contra evidencia histórica Sentinel-1/SAOCOM/DFO. |
| **KB-022** | Vistas de Capa Oro optimizadas y validación de pertinencia hidrológica (`CE-02`) | `Feature P0` | `RNF-10`, `CE-02` | Vistas geoespaciales multinivel listas para entrega rápida y reporte QA verificando recorte realista sin reglas por ciudad. |

---

## Riesgos de la Fase y Mitigación

- **Riesgo**: Llanuras con pendiente mínima donde la dirección de drenaje en DEM 30m presenta ambigüedades. **Mitigación**: quemado de cauces con red hidrográfica verificada y calibración con manchas SAR reales (`KB-021`).

## Gate de Salida Verificable

- [ ] `KB-017` a `KB-022` en columna `Hecho`.
- [ ] `CE-02` validado por `qa-validation-engineer` en localidades con confluencias y efecto remanso.

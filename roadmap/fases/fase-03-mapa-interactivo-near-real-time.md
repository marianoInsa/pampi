# Fase 3: Mapa Interactivo *Near Real-Time* (0–24 h)

| Campo | Valor |
| --- | --- |
| **Objetivo** | Entregar el mapa interactivo progresivo para visualizar el estado consolidado casi en tiempo real (0–24 h), series de estaciones, confianza y alertas oficiales. |
| **Prerequisito (Entrada)** | `Fase 2` completada (`Capa Oro` operativa) y `ADR-006`, `ADR-007`, `ADR-008` aprobados. |
| **Gate de Salida** | Navegación fluida en desktop y móvil (`RNF-01`, `RNF-14`), accesibilidad visual (`RNF-13`) y atribución/aviso oficial persistente (`RF-26`). |

---

## Alcance de la Fase

- **Requisitos cubiertos**: `RD-03`, `RF-09`, `RF-15..18`, `RF-26`, `RNF-01`, `RNF-13..15`.
- **Decisiones Pendientes a cerrar antes de ejecutar**: `DP-005` (idiomas/unidades v1.0), `DP-014` (paletas accesibles).

---

## Tarjetas Kanban de la Fase

| ID | Título | Clase de Servicio | Vínculos | Criterios de Salida |
| --- | --- | --- | --- | --- |
| **KB-023** | Entrega cartográfica progresiva y API de estado actual consolidado (0–24 h) | `Feature P0` | `RF-15`, `RNF-01`, `ADR-006` | Endpoints y teselas progresivas sirviendo estado actual sin cálculos pesados en vivo. |
| **KB-024** | Mapa interactivo base y capas temáticas independientes con paletas accesibles (`RNF-13`) | `Feature P0` | `RD-03`, `RF-16`, `RNF-13`, `RNF-15` | Capas superponibles (lluvia, estaciones, alertas, cuencas, riesgo histórico, confianza) y base i18n lista. |
| **KB-025** | Inspector de estación/tramo: series temporales, umbrales, fuentes y nivel de confianza | `Feature P0` | `RD-03`, `RF-09`, `RF-17` | Despliegue de serie reciente/histórica, umbrales oficiales, fuentes contribuyentes e índice de confianza. |
| **KB-026** | Línea de tiempo reciente, atribución persistente de fuentes y aviso oficial (`RF-26`) | `Feature P0` | `RF-18`, `RF-26`, `RNF-18` | Control temporal de días previos y visibilidad permanente de atribución y aviso frente a organismos oficiales. |
| **KB-027** | Diseño responsivo móvil y verificación de fluidez cartográfica (`RNF-01`, `RNF-14`) | `Calibración / QA` | `RNF-01`, `RNF-14` | Pruebas en viewport móvil bajo throttling de red y verificación de fluidez sin bloqueo de UI. |

---

## Riesgos de la Fase y Mitigación

- **Riesgo**: Sobrecarga visual en móvil al mostrar demasiadas capas o gráficos pesados. **Mitigación**: seguir estrictamente la vista progresiva definida en `SPIKE-07` (`KB-024`, `KB-027`).

## Gate de Salida Verificable

- [ ] `KB-023` a `KB-027` en columna `Hecho`.
- [ ] Verificación de `cartography-ux-specialist` y `qa-validation-engineer` en desktop y móvil.

# Fase 4: Predicción Localizada Bajo Demanda y Explicabilidad

| Campo | Valor |
| --- | --- |
| **Objetivo** | Habilitar la predicción localizada bajo demanda en dos etapas (1D hidrológica + proyección 2D desde catálogo), con caché por unidad hidrológica, bandas de incertidumbre y explicabilidad causal. |
| **Prerequisito (Entrada)** | `Fase 2` y `Fase 3` completadas; `ADR-005` aprobado y `DP-010` cerrada. |
| **Gate de Salida** | Consultas bajo demanda de corto y mediano/largo plazo operativas en el mapa con caché, latencia interactiva (`RNF-02`) y cero fuga temporal (`RNF-11`). |

---

## Alcance de la Fase

- **Requisitos cubiertos**: `RD-01`, `RD-03`, `RF-19..23`, `RNF-02`, `RNF-03`, `RNF-05`, `RNF-06`, `RNF-11`, `RNF-12`, `CE-03`.
- **Decisiones Pendientes a cerrar antes de ejecutar**: `DP-009` (TTL e invalidación de caché).

---

## Tarjetas Kanban de la Fase

| ID | Título | Clase de Servicio | Vínculos | Criterios de Salida |
| --- | --- | --- | --- | --- |
| **KB-028** | Caché por unidad hidrológica y extractor acotado con prevención estructural de fuga temporal | `Rigor Científico / Fuga Temporal` | `RF-20`, `RNF-02..03`, `RNF-06`, `RNF-11..12` | Consulta de caché previa a inferencia, invalidación ligada a Capa Oro y tests negativos anti-fuga en verde. |
| **KB-029** | Etapa 1D corto plazo (1–15 días) con bandas de incertidumbre (bajo, esperado, severo) | `Feature P0` | `RF-19`, `RF-21`, `RNF-05`, `CE-03` | Inferencia desacoplada sobre recorte del grafo devolviendo cuantiles/bandas calibradas en CPU. |
| **KB-030** | Calibrador probabilístico de mediano/largo plazo (hasta 4 meses) y simulador condicional | `Feature P0` | `RF-19`, `RF-22`, `CE-03` | Probabilidades de superación de umbrales críticos y simulación "¿qué áreas se cubren si el río llega a X?". |
| **KB-031** | Proyección cartográfica 2D en mapa y deslizador temporal día a día con bandas | `Feature P0` | `RF-21`, `RF-22` | Activación de geometrías del catálogo 2D únicamente en el recorte consultado con alternancia de escenarios. |
| **KB-032** | Panel de explicabilidad causal (lluvia local vs. crecida aguas arriba vs. remanso) | `Feature P0` | `RD-01`, `RD-03`, `RF-23`, `CE-02` | Listado de ríos/estaciones evaluados por el grafo y desglose porcentual/relativo de factores causales. |
| **KB-033** | Integración E2E de predicción bajo demanda y verificación de latencia interactiva (`RNF-02`) | `Calibración / QA` | `RF-19..23`, `RNF-02` | Flujo completo desde búsqueda de localidad hasta proyección 2D medido en frío (sin caché) y en caliente (caché). |

---

## Riesgos de la Fase y Mitigación

- **Riesgo**: Confundir al usuario presentando escenarios condicionales de largo plazo como pronósticos deterministas. **Mitigación**: separación visual estricta y etiquetas explícitas validadas por `cartography-ux-specialist`.

## Gate de Salida Verificable

- [ ] `KB-028` a `KB-033` en columna `Hecho`.
- [ ] Revisión de `security-governance-auditor` confirmando prevención estructural de fuga temporal (`RNF-11`).

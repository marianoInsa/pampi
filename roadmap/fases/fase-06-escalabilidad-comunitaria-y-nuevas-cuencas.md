# Fase 6: Escalabilidad Comunitaria y Nuevas Cuencas (`Post-Release v1.0`)

| Campo | Valor |
| --- | --- |
| **Objetivo** | Facilitar la adopción abierta por terceros, incorporar nuevas cuencas y regiones sin cambios en el núcleo, completar internacionalización y habilitar experimentación paralela de modelos. |
| **Prerequisito (Entrada)** | **Gate Release v1.0 superado** (`KB-038` en `Hecho`). |
| **Gate de Salida** | Segunda cuenca integrada mediante contribución externa/documentada (`CE-04`) y multi-modelo en paralelo operativo (`RNF-05`). |

---

## Alcance de la Fase

- **Requisitos cubiertos**: `RD-04`, `RNF-04`, `RNF-05`, `RNF-15`, `CE-04`.

---

## Tarjetas Kanban de la Fase

| ID | Título | Clase de Servicio | Vínculos | Criterios de Salida |
| --- | --- | --- | --- | --- |
| **KB-039** | Kit y guía de contribución *Plug-and-Play* con validación automatizada en PRs (`RD-04`) | `Evolución Comunitaria` | `RD-04`, `CE-04` | Plantilla de conector + validador automático en CI para nuevos adaptadores, topologías y catálogos. |
| **KB-040** | Incorporación de segunda cuenca/región sin cambios en el núcleo (`RNF-04`) | `Evolución Comunitaria` | `RNF-04`, `CE-04` | Carga declarativa de grafo, catálogo topográfico y adaptadores regionales verificada E2E sin tocar código core. |
| **KB-041** | Internacionalización completa multi-idioma y múltiples sistemas de unidades (`RNF-15`) | `Evolución Comunitaria` | `RNF-15` | Soporte multi-idioma (p. ej. ES/EN/PT) y conmutación limpia de unidades de medida en UI y exportaciones. |
| **KB-042** | Despliegue y evaluación comparativa en paralelo de modelos predictivos alternativos (`RNF-05`) | `Evolución Comunitaria` | `RNF-05`, `CE-03` | Ejecución en paralelo (*shadow* o seleccionable) de nuevos enfoques predictivos comparados en backtesting. |

---

## Gate de Salida Verificable

- [ ] `KB-039` a `KB-042` en columna `Hecho`.
- [ ] Evidencia de `CE-04` con nueva fuente o cuenca incorporada siguiendo únicamente la documentación pública.

# Marco Operativo Kanban — PAMPI

Este documento define las reglas del sistema **Kanban** para ejecutar el proyecto con **1 desarrollador asistido por agentes**, asegurando flujo continuo, trazabilidad científica y cero decisiones arquitectónicas improvisadas.

---

## 1. Principio Rector del Flujo

El cuello de botella real en un equipo de **1 persona + agentes** no es la velocidad de generación de código o documentación, sino la **capacidad humana de revisión, toma de decisiones de diseño y validación científica/QA**. Por ello, los límites WIP protegen la revisión humana y evitan acumular trabajo semi-terminado.

---

## 2. Columnas del Tablero y Límites WIP

| Columna | WIP Máx. | Propósito | Quién jala/mueve |
| --- | ---: | --- | --- |
| **Backlog** | Sin límite | Trabajo futuro priorizado por Fase (`Fase 0` a `Fase 6`). | Humano |
| **Ready / Refinado** | **4** | Tarjetas con alcance claro, IDs `RD/RF/RNF/CE` vinculados y criterios de salida listos. | Humano |
| **En Investigación (Spikes)** | **2** | Spikes *time-boxed* en ejecución (permite paralelismo con agentes mientras el humano revisa). | Agente / Humano |
| **En Progreso** | **2** | Implementación activa. Máximo 2 frentes desacoplados para evitar conflictos y fatiga de revisión. | Agente / Humano |
| **En Revisión / QA** | **2** | Revisión humana, auditoría de licencias/privacidad/anti-fuga, benchmarks y pruebas. | Humano |
| **Bloqueado** | Alerta >48h | Ítems detenidos por una decisión `DP-*` abierta, fuente externa caída o falla sin resolver. | Humano |
| **Hecho (Done)** | Sin límite | Trabajo verificado contra DoD y aprobado por el humano. | Humano |

> **Regla de oro de Pull**: si `En Revisión / QA` alcanza `2/2`, **no se jala ninguna tarjeta nueva a `En Progreso`** hasta liberar al menos un espacio en revisión.

---

## 3. Clases de Servicio

| Clase de Servicio | Prioridad de Paso | Cuándo se usa |
| --- | --- | --- |
| **Rigor Científico / Fuga Temporal** | Máxima (Expedite) | Cualquier defecto que permita fuga de datos futuros (`RNF-11`), rompa reproducibilidad (`RNF-12`) u oculte incertidumbre/confianza. |
| **Licencias / Seguridad / Privacidad** | Máxima (Expedite) | Brechas de licencias/atribución (`RNF-18`), exposición de secretos/OPSEC, recolección indebida de PII o fallos de aislamiento externo (`RNF-07`). |
| **Spike** | Alta (Time-boxed) | Investigación previa a comprometer tecnologías, formatos, modelos o cerrar `DP-*`. Tiene límite de tiempo estricto. |
| **Feature P0** | Estándar Alta | Capacidades esenciales de v1.0 (`RF-01..26`, `RNF-01..18`). |
| **Calibración / QA** | Estándar Alta | CI, property-based testing, calibración SAR, backtesting y validación en cuenca piloto. |
| **Evolución Comunitaria** | Estándar | Capacidades de `Fase 6` (nuevas cuencas, i18n extendida, modelos paralelos) tras superar el Gate Release v1.0. |

---

## 4. Modelo de Colaboración: Desarrollador Único + Agentes

| Responsabilidad | Desarrollador (Humano) | Agentes Especialistas |
| --- | --- | --- |
| **Definición y Priorización** | Refina `Ready`, prioriza `Backlog` y cierra `DP-001..016`. | Proponen desgloses y detectan ambigüedades contra `PROPUESTA_PROYECTO_PAMPI.md`. |
| **Spikes e Investigación** | Define pesos de evaluación y aprueba `ADR-001..008`. | Comparan alternativas (incl. `STACK_EXPLORATORIO.md`), construyen PoCs mínimas y redactan borradores. |
| **Implementación** | Aprueba diseño acotado y revisa diffs críticos. | Implementan tarjetas `KB-XXX` en entregas pequeñas con pruebas. |
| **QA y Cierre** | Ejecuta revisión final y mueve a `Hecho`. | Ejecutan suites de contrato, anti-fuga, backtesting y auditorías de solo lectura. |

> Ninguna tarjeta pasa a `Hecho` únicamente por reporte de un agente; siempre requiere evidencia verificable de pruebas y aprobación humana.

---

## 5. Políticas Explícitas (DoR, DoD y Gates)

### Definition of Ready (DoR)
- **Para Spikes (`SPIKE-XX`)**: pregunta de decisión clara, requisitos vinculados, al menos 3 alternativas reales a comparar, criterios ponderados definidos y *time-box* asignado.
- **Para Implementación (`KB-XXX`)**: ADRs relacionados en estado `Aprobado`, decisiones `DP-*` bloqueantes cerradas, requisitos exactos listados y criterios de salida verificables.

### Definition of Done (DoD)
- **Para Spikes**: matriz comparativa completada, PoC mínima ejecutada con evidencia, borrador de `ADR-XXX` creado y aprobado por el humano.
- **Para Implementación**: código revisado, criterios de salida cumplidos, pruebas automatizadas en verde, revisión de `security-governance-auditor` cuando aplique y documentación actualizada.

### Gates Obligatorios entre Fases
1. **Gate Arquitectónico (`Fase 0` → `Fase 1`)**: prohibido mover tarjetas de `Fase 1` o posteriores a `En Progreso` mientras no estén cerrados `SPIKE-01` a `SPIKE-07`, aprobados `ADR-001` a `ADR-008` y cerradas las decisiones `DP-*` marcadas como `Pre-Gate Arquitectónico`.
2. **Gate Release v1.0 (`Fase 5` → `Fase 6`)**: prohibido iniciar `Fase 6` sin haber validado `CE-01` a `CE-04` en la cuenca piloto y superado la auditoría integral de licencias, privacidad y rigor científico.

---

## 6. Cadencias y Métricas de Flujo

- **Revisión periódica de tablero**: revisar ítems en `Bloqueado`, envejecimiento de tarjetas, balance de `Ready` y cumplimiento de Gates.
- **Métricas a registrar**:
  - **Lead Time**: tiempo desde que una tarjeta entra a `Ready` hasta `Hecho`.
  - **Cycle Time**: tiempo desde `En Investigación` / `En Progreso` hasta `Hecho`.
  - **Throughput**: tarjetas completadas por semana.
  - **Tasa de bloqueo**: porcentaje de tarjetas que pasan por `Bloqueado` y causa raíz (`DP-*` abierta o indisponibilidad de fuente).

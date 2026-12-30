# Fase 1: Fundaciones, Medallón e Ingesta Contractual

| Campo | Valor |
| --- | --- |
| **Objetivo** | Establecer el repositorio ejecutable con CI, los contratos declarativos de datos, la Capa Bronce inmutable y la Capa Plata armonizada y fusionada con índice de confianza. |
| **Prerequisito (Entrada)** | **Gate Arquitectónico superado**: `ADR-001`, `ADR-002`, `ADR-007` aprobados y `DP-001..004`, `DP-007` cerradas. |
| **Gate de Salida** | Tubería Bronce→Plata operativa sobre la cuenca piloto con resiliencia ante fallas, idempotencia verificada y auditoría de licencias aprobada. |

---

## Alcance de la Fase

- **Requisitos cubiertos**: `RD-02`, `RD-04`, `RF-01..09`, `RNF-03`, `RNF-07..11`, `RNF-16..18`, `CE-01`, `CE-04`.
- **Decisiones Pendientes a cerrar antes de ejecutar**: `DP-008` (pesos de consenso), `DP-012` (retención Bronce/Plata).

---

## Tarjetas Kanban de la Fase

| ID | Título | Clase de Servicio | Vínculos | Criterios de Salida |
| --- | --- | --- | --- | --- |
| **KB-010** | Scaffolding del repositorio, entorno reproducible, CI/CD y observabilidad base | `Calibración / QA` | `RNF-03`, `RNF-16`, `RNF-17`, `ADR-001` | Estructura de proyecto, linters, tipado estricto, tests en CI, logging estructurado y comandos documentados en `AGENTS.md`. |
| **KB-011** | Contratos declarativos de 5 entidades canónicas y registro *plug-and-play* de conectores | `Feature P0` | `RD-04`, `RF-01`, `CE-04`, `ADR-002` | Esquemas validados para las 5 entidades canónicas + ficha obligatoria de metadatos (cobertura, latencia, licencia, confiabilidad). |
| **KB-012** | Capa Bronce inmutable con particionamiento, linaje y reingesta histórica | `Feature P0` | `RF-03`, `RF-04`, `RNF-09`, `RNF-10` | Almacenamiento crudo inmutable por fuente/extracción, metadatos de linaje y comando de reprocesamiento idempotente. |
| **KB-013** | Conectores iniciales desacoplados por cadencia para cuenca piloto (`DP-002`) | `Feature P0` | `RD-02`, `RF-02`, `RNF-07` | Conectores de cadencia alta/media/baja operando independientemente con registro de latencia y volumen. |
| **KB-014** | Capa Plata: armonización UTC/espacial/vertical, anti-fuga temporal y control de calidad físico | `Rigor Científico / Fuga Temporal` | `RF-05..07`, `RNF-09`, `RNF-11` | UTC unificado, separación ocurrencia/emisión/objetivo, tabla de ceros locales y reglas físicas con banderas explícitas. |
| **KB-015** | Capa Plata: fusión multi-fuente por consenso dinámico e índice de confianza | `Feature P0` | `RD-02`, `RF-08`, `RF-09`, `RNF-08`, `CE-01` | Pesos dinámicos calibrables, índice de confianza expuesto y alertas de divergencia entre fuentes. |
| **KB-016** | Suite de resiliencia ante fallas externas, idempotencia y auditoría de licencias de fuentes | `Calibración / QA` | `RD-02`, `RNF-07..09`, `RNF-18`, `CE-01` | Mocks de caídas/timeouts/datos corruptos en verde y aprobación de `security-governance-auditor`. |

---

## Riesgos de la Fase y Mitigación

- **Riesgo**: Mezclar fecha de emisión de pronóstico con fecha de ocurrencia al normalizar Plata. **Mitigación**: pruebas automáticas obligatorias de `RNF-11` en `KB-014`.
- **Riesgo**: Inestabilidad o cambios de formato en APIs públicas locales. **Mitigación**: aislamiento estricto por conector y fixtures grabados para CI (`KB-016`).

## Gate de Salida Verificable

- [ ] `KB-010` a `KB-016` en columna `Hecho`.
- [ ] Revisión de `security-governance-auditor` sin hallazgos críticos en licencias, privacidad ni fuga temporal.
- [ ] Reprocesamiento histórico completo Bronce→Plata probado de forma idempotente.

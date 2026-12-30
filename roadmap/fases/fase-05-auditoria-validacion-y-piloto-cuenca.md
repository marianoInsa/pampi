# Fase 5: Auditoría, Backtesting y Validación en Cuenca Piloto

| Campo | Valor |
| --- | --- |
| **Objetivo** | Cerrar el ciclo de auditoría continua, habilitar exportación trazable, auditar seguridad/licencias/rigor científico y validar integralmente `CE-01..04` para el **Gate Release v1.0**. |
| **Prerequisito (Entrada)** | `Fase 1` a `Fase 4` completadas. |
| **Gate de Salida** | **Gate Release v1.0**: `CE-01..04` validados en cuenca piloto y auditoría integral sin hallazgos críticos. |

---

## Alcance de la Fase

- **Requisitos cubiertos**: `RD-01..04`, `RF-24..26`, `RNF-06..12`, `RNF-17..18`, `CE-01..04`.
- **Decisiones Pendientes a cerrar antes de ejecutar**: `DP-013` (formatos de exportación), `DP-016` (métricas públicas de backtesting).

---

## Tarjetas Kanban de la Fase

| ID | Título | Clase de Servicio | Vínculos | Criterios de Salida |
| --- | --- | --- | --- | --- |
| **KB-034** | Archivo inmutable de predicciones y backtesting automático continuo con métricas públicas | `Calibración / QA` | `RF-24`, `RNF-12`, `CE-03` | Comparación automática contra observaciones reales y manchas satelitales post-evento, con métricas por cuenca y horizonte. |
| **KB-035** | Exportación abierta y trazable de series, indicadores y predicciones con metadatos de linaje | `Feature P0` | `RD-03`, `RF-25`, `RNF-10`, `RNF-18` | Descarga en formatos abiertos (`DP-013`) incluyendo fuentes, licencias, versión de modelo y marca temporal de emisión. |
| **KB-036** | Auditoría integral de seguridad, licencias (`RNF-18`), privacidad sin PII y cero fuga temporal | `Licencias / Seguridad / Privacidad` | `RF-26`, `RNF-07`, `RNF-11`, `RNF-18` | Informe completo de `security-governance-auditor` con `0` hallazgos `🔴 Crítico`. |
| **KB-037** | Pruebas de concurrencia de caché, austeridad operativa y degradación controlada | `Calibración / QA` | `RD-02`, `RNF-03`, `RNF-06..08`, `RNF-17` | Simulación de picos de consulta sobre una misma localidad y caída simultánea de sensores primarios. |
| **KB-038** | Validación integral en cuenca piloto (`CE-01..04`) y decisión Go/No-Go Release v1.0 | `Calibración / QA` | `CE-01..04` | Dossier de evidencia completo firmado por `qa-validation-engineer` y aprobación humana del Release v1.0. |

---

## Riesgos de la Fase y Mitigación

- **Riesgo**: Descalibración de bandas de incertidumbre en eventos extremos raros. **Mitigación**: evaluar explícitamente cobertura de cuantiles y documentar límites conocidos en métricas públicas (`KB-034`, `KB-038`).

## Gate de Salida Verificable

- [ ] `KB-034` a `KB-038` en columna `Hecho`.
- [ ] `CE-01` a `CE-04` verificados con evidencia reproducible.
- [ ] Aprobación humana del **Gate Release v1.0** antes de abrir `Fase 6`.

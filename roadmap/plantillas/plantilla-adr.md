# ADR-XXX: `<Título de la Decisión Arquitectónica>`

| Campo | Valor |
| --- | --- |
| **ID** | `ADR-XXX` |
| **Fecha** | `AAAA-MM-DD` |
| **Estado** | `Propuesto` \| `Aprobado` \| `Reemplazado por ADR-YYY` |
| **Spike origen** | `SPIKE-XX` (`KB-XXX`) |
| **Aprobado por** | `<Propietario / Desarrollador>` |

---

## 1. Contexto y Requisitos

Describir el problema técnico/hidrológico, las restricciones de austeridad operativa y los requisitos de [docs/PROPUESTA_PROYECTO_PAMPI.md](../../docs/PROPUESTA_PROYECTO_PAMPI.md) (`RD-*`, `RF-*`, `RNF-*`, `DP-*`) que motivan esta decisión.

## 2. Decisión Tomada

Declaración clara y directa de la arquitectura, formato, protocolo, modelo o política elegida.

## 3. Alternativas Descartadas

| Alternativa | Motivo principal de descarte |
| --- | --- |
| `<Alternativa 1>` | `<Ej.: Consumo excesivo de RAM o dependencia de servidor pesado>` |
| `<Alternativa 2>` | `<Ej.: Dificulta la prevención estructural de fuga temporal>` |

## 4. Consecuencias

- **Austeridad operativa, latencia y concurrencia (`RNF-01..03`, `RNF-06`)**: `<Impacto medido o proyectado>`
- **Trazabilidad, rigor científico y anti-fuga (`RNF-10..12`)**: `<Garantías estructurales y pruebas asociadas>`
- **Licencias, portabilidad OSS y privacidad (`RNF-16`, `RNF-18`)**: `<Compatibilidad legal y ausencia de lock-in>`
- **Mantenibilidad comunitaria y para 1 dev + agentes (`RD-04`, `RNF-04..05`)**: `<Modularidad, contratos y pruebas>`

## 5. Plan de Reversión o Evolución

¿Bajo qué condiciones se revisaría esta decisión y cuál sería la ruta de migración si cambia un supuesto?

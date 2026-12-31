# Catálogo de Spikes de Investigación (`Fase 0`)

Antes de elegir almacenamiento, orquestadores, motores geoespaciales, modelos predictivos o frameworks visuales, todo riesgo técnico, hidrológico o de experiencia de usuario debe pasar por un **Spike de Investigación** *time-boxed*.

> Ningún spike pre-asume una solución ganadora. El análisis de [docs/STACK_EXPLORATORIO.md](../../docs/STACK_EXPLORATORIO.md) se evalúa como una alternativa candidata más frente a opciones reales respecto a [docs/PROPUESTA_PROYECTO_PAMPI.md](../../docs/PROPUESTA_PROYECTO_PAMPI.md), hasta emitir los *Architecture Decision Records* (`ADR-001` a `ADR-008`).

---

## 1. Mapa de Spikes y Orden de Ejecución (`WIP = 2`)

```mermaid
flowchart TD
    S1["SPIKE-01: Medallón, Storage y Austeridad (2-3d)"]
    S7["SPIKE-07: UX Cartográfica, Rigor y Cierre DP-* (2d)"]
    S2["SPIKE-02: Contratos, Fuentes Reales y Fusión (2-3d)"]
    S3["SPIKE-03: Grafo Hidrológico, Remanso y Mecánico (2d)"]
    S4["SPIKE-04: Catálogo 2D, Ceros Locales y SAR (2d)"]
    S5["SPIKE-05: Predicción Bajo Demanda, Caché y Anti-Fuga (2d)"]
    S6["SPIKE-06: Cartografía Progresiva, API y Exportación (2d)"]
    G["Gate Arquitectónico: ADR-001..008 Aprobados"]

    S1 --> S2
    S1 --> S3
    S1 --> S4
    S1 --> S5
    S7 --> S5
    S7 --> S6
    S2 --> G
    S3 --> G
    S4 --> G
    S5 --> G
    S6 --> G
```

### Oleadas Recomendadas (respetando `WIP = 2` en `En Investigación`)
1. **Oleada 1**: [SPIKE-01](SPIKE-01-arquitectura-medallon-storage-y-austeridad.md) + [SPIKE-07](SPIKE-07-ux-cartografica-honestidad-cientifica-y-cierre-dp.md) — fijan la base de almacenamiento/procesamiento austero y cierran la cuenca piloto y criterios UX/científicos (`DP-001`, `DP-003`, `DP-004`, `DP-014`).
2. **Oleada 2**: [SPIKE-02](SPIKE-02-contratos-ingesta-fuentes-y-fusion-consenso.md) + [SPIKE-03](SPIKE-03-grafo-hidrologico-remanso-y-motor-mecanico.md) — validan contratos/conectores reales, licencias y el Grafo Hidrológico Maestro con remanso.
3. **Oleada de Fuentes**: [SPIKE-08](SPIKE-08-verificacion-legal-fuentes-existentes.md) + [SPIKE-09](SPIKE-09-descubrimiento-fuentes-publicas-adicionales.md) — verifican legalmente fuentes existentes, descubren fuentes públicas adicionales y construyen lista blanca/negra.
4. **Oleada 3**: [SPIKE-04](SPIKE-04-catalogo-topografico-2d-y-calibracion-radar.md) + [SPIKE-05](SPIKE-05-prediccion-bajo-demanda-cache-y-anti-fuga.md) — resuelven el catálogo 2D calibrado con radar y el motor predictivo bajo demanda sin fuga temporal.
5. **Oleada 4**: [SPIKE-06](SPIKE-06-cartografia-progresiva-api-export-y-observabilidad.md) — cierra la entrega cartográfica progresiva, API, exportación trazable y observabilidad.

---

## 2. Índice de Spikes y ADRs Generados

| ID | Tarjeta | Título | Time-box | ADRs / Salida |
| --- | --- | --- | --- | --- |
| [SPIKE-01](SPIKE-01-arquitectura-medallon-storage-y-austeridad.md) | `KB-001` | Arquitectura Medallón, almacenamiento y austeridad operativa | 2–3 días | `ADR-001` |
| [SPIKE-02](SPIKE-02-contratos-ingesta-fuentes-y-fusion-consenso.md) | `KB-002` | Contratos declarativos, fuentes reales, orquestación y fusión | 2–3 días | `ADR-002` |
| [SPIKE-03](SPIKE-03-grafo-hidrologico-remanso-y-motor-mecanico.md) | `KB-003` | Grafo Hidrológico Maestro, remanso y motor mecánico | 2 días | `ADR-003` |
| [SPIKE-04](SPIKE-04-catalogo-topografico-2d-y-calibracion-radar.md) | `KB-004` | Catálogo topográfico 2D, ceros locales y calibración SAR | 2 días | `ADR-004` |
| [SPIKE-05](SPIKE-05-prediccion-bajo-demanda-cache-y-anti-fuga.md) | `KB-005` | Predicción bajo demanda, caché hidrológico y anti-fuga | 2 días | `ADR-005` |
| [SPIKE-06](SPIKE-06-cartografia-progresiva-api-export-y-observabilidad.md) | `KB-006` | Cartografía progresiva, API, exportación y observabilidad | 2 días | `ADR-006` |
| [SPIKE-07](SPIKE-07-ux-cartografica-honestidad-cientifica-y-cierre-dp.md) | `KB-007` | UX cartográfica multinivel, rigor científico y cierre `DP-*` | 2 días | `ADR-007`, `ADR-008` + cierre `DP-*` |
| [SPIKE-08](SPIKE-08-verificacion-legal-fuentes-existentes.md) | `KB-043` | Verificación legal, acceso público y lista blanca de fuentes existentes | 2 días | Lista blanca/negra + actualización `KB-009`/`DP-002` |
| [SPIKE-09](SPIKE-09-descubrimiento-fuentes-publicas-adicionales.md) | `KB-044` | Descubrimiento, acceso público y clasificación de fuentes adicionales | 3 días | `docs/FUENTES_CANDIDATAS.md` para merge a listas |

---

## 3. Reglas de Cierre de Spikes

- Todo spike sigue la estructura de [plantilla-spike.md](../plantillas/plantilla-spike.md).
- Ningún spike cierra sin una **PoC mínima verificable** (mediciones de RAM/latencia, pruebas con datos reales de fuentes abiertas, recorridos de grafo o validación UX).
- Los ADRs resultantes se redactan con [plantilla-adr.md](../plantillas/plantilla-adr.md) y deben ser aprobados por el propietario humano antes de abrir `Fase 1`.

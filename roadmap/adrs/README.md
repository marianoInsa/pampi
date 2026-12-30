# Registro de Decisiones Arquitectónicas (`ADR-001` a `ADR-008`)

Los *Architecture Decision Records* se redactan al concluir cada Spike de `Fase 0` usando [plantilla-adr.md](../plantillas/plantilla-adr.md) y deben pasar a estado **`Aprobado`** por el propietario humano para superar el **Gate Arquitectónico** y habilitar la implementación en `Fase 1`.

| ID | Título tentativo | Spike Origen | Estado |
| --- | --- | --- | --- |
| [`ADR-001`](ADR-001-arquitectura-medallon-storage-y-contenedores.md) | Arquitectura de datos Medallón, formatos y contenedores austero | [SPIKE-01](../spikes/SPIKE-01-arquitectura-medallon-storage-y-austeridad.md) | `Aprobado` |
| [`ADR-002`](ADR-002-contratos-ingesta-orquestacion-y-fusion.md) | Contratos declarativos de ingesta, orquestación y algoritmo de fusión multi-fuente | [SPIKE-02](../spikes/SPIKE-02-contratos-ingesta-fuentes-y-fusion-consenso.md) | `Borrador (pendiente HITL)` |
| [`ADR-003`](ADR-003-grafo-hidrologico-en-memoria-motor-mecanico-y-remanso.md) | Grafo Hidrológico Maestro, modelado de remanso y preprocesamiento mecánico | [SPIKE-03](../spikes/SPIKE-03-grafo-hidrologico-remanso-y-motor-mecanico.md) | `Borrador (pendiente HITL)` |
| `ADR-004` | Catálogo topográfico 2D, equivalencia vertical y calibración con radar satelital | [SPIKE-04](../spikes/SPIKE-04-catalogo-topografico-2d-y-calibracion-radar.md) | `Pendiente (Fase 0)` |
| `ADR-005` | Motor predictivo 1D bajo demanda, caché hidrológico, explicabilidad y anti-fuga | [SPIKE-05](../spikes/SPIKE-05-prediccion-bajo-demanda-cache-y-anti-fuga.md) | `Pendiente (Fase 0)` |
| `ADR-006` | Entrega cartográfica progresiva, API backend, exportación trazable y observabilidad | [SPIKE-06](../spikes/SPIKE-06-cartografia-progresiva-api-export-y-observabilidad.md) | `Pendiente (Fase 0)` |
| [`ADR-007`](ADR-007-licencias-atribucion-privacidad-y-avisos.md) | Gobernanza de licencias, atribución automática, privacidad y avisos oficiales | [SPIKE-07](../spikes/SPIKE-07-ux-cartografica-honestidad-cientifica-y-cierre-dp.md) | `Aprobado` |
| [`ADR-008`](ADR-008-ux-cartografica-vista-unica-y-decisiones-mvp.md) | Convenciones UX cartográfica en vista única, accesibilidad y cierre `DP-*` Pre-Gate | [SPIKE-07](../spikes/SPIKE-07-ux-cartografica-honestidad-cientifica-y-cierre-dp.md) | `Aprobado` |

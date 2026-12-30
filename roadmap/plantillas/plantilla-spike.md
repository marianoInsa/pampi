# Plantilla de Spike de Investigación (`SPIKE-XX`)

> Usar esta plantilla para toda investigación técnica, hidrológica o de UX antes de comprometer tecnologías, formatos o contratos irreversibles.

| Campo | Valor |
| --- | --- |
| **ID** | `SPIKE-XX` |
| **Tarjeta Kanban** | `KB-XXX` |
| **Título** | `<Nombre corto orientado a decisión>` |
| **Time-box** | `<X días>` |
| **Estado** | `Backlog` \| `Ready` \| `En Investigación` \| `En Revisión` \| `Cerrado` |
| **ADRs que desbloquea** | `ADR-XXX` |

---

## 1. Pregunta de Decisión

> Redactar la pregunta concreta que este spike debe responder, evitando formularla como una tarea de implementación.

## 2. Requisitos Vinculados

- **Dominio (`RD`)**: `<Listar IDs exactos>`
- **Funcionales (`RF`)**: `<Listar IDs exactos>`
- **No Funcionales (`RNF`)**: `<Listar IDs exactos>`
- **Decisiones Pendientes (`DP`)**: `<Listar IDs exactos, si aplica>`

## 3. Restricciones No Negociables

1. `<Ej.: Operar dentro de un perfil austero sin clústeres pesados ni simulación continua global (RNF-03, RNF-16).>`
2. `<Ej.: Garantizar trazabilidad completa hasta Capa Bronce y cero fuga temporal (RNF-10, RNF-11).>`
3. `<Ej.: Mantenimiento viable por 1 desarrollador asistido por agentes y colaboradores open source (RD-04).>`

## 4. Alternativas a Evaluar

> Evaluar al menos 3 alternativas reales sin sesgo previo (tratando `docs/STACK_EXPLORATORIO.md` como una opción a contrastar con evidencia, no como una decisión ya tomada).

### Alternativa A: `<Nombre>`
- **Descripción**:
- **Ventajas**:
- **Desventajas / Riesgos**:

### Alternativa B: `<Nombre>`
- **Descripción**:
- **Ventajas**:
- **Desventajas / Riesgos**:

### Alternativa C: `<Nombre>`
- **Descripción**:
- **Ventajas**:
- **Desventajas / Riesgos**:

## 5. Criterios Ponderados de Evaluación

| Criterio | Peso (%) | Cómo se mide | Alt. A | Alt. B | Alt. C |
| --- | ---: | --- | ---: | ---: | ---: |
| Calidad y Trazabilidad de Datos | 25% | Linaje, validación física, idempotencia y fidelidad hidrológica | - | - | - |
| Austeridad Operativa y Velocidad | 25% | Consumo de RAM/CPU, latencia de consulta/cómputo y huella de almacenamiento | - | - | - |
| Rigor Científico / Anti-Fuga | 20% | Separación temporal, bandas de incertidumbre y reproducibilidad | - | - | - |
| Extensibilidad y Portabilidad OSS | 15% | Facilidad *plug-and-play*, licencias abiertas y cero lock-in | - | - | - |
| Simplicidad (1 Dev + Agentes) | 15% | Complejidad operativa, pruebas automatizadas y mantenimiento | - | - | - |
| **Total Ponderado** | **100%** | | **0.0** | **0.0** | **0.0** |

## 6. Prueba de Concepto (PoC) Mínima Verificable

- **Alcance de la PoC**: `<Experimento acotado o prototipo desechable sobre datos reales o sintéticos de la cuenca candidata>`
- **Criterio de éxito de la PoC**: `<Métrica o comportamiento observable esperado>`
- **Evidencia adjunta / notas**: `<Pendiente de ejecución>`

## 7. Hallazgos y Recomendación

- **Alternativa recomendada**: `<Pendiente>`
- **Justificación**: `<Pendiente>`
- **Riesgos residuales y mitigación**: `<Pendiente>`

## 8. Checklist de Cierre (DoD del Spike)

- [ ] Al menos 3 alternativas evaluadas con evidencia o mediciones reales.
- [ ] Tabla ponderada completada.
- [ ] PoC mínima ejecutada y resultados registrados.
- [ ] Borrador de `ADR-XXX` redactado usando la [plantilla de ADR](plantilla-adr.md).
- [ ] Revisión y aprobación humana registrada antes de mover a `Hecho`.

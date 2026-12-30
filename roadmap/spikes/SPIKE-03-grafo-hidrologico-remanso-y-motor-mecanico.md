# SPIKE-03: Grafo Hidrológico Maestro, Remanso y Motor Mecánico

| Campo | Valor |
| --- | --- |
| **ID** | `SPIKE-03` |
| **Tarjeta Kanban** | `KB-003` |
| **Título** | Modelado del Grafo Hidrológico Maestro, efecto remanso y preprocesamiento mecánico |
| **Time-box** | `2 días` |
| **Estado** | `En Investigación` |
| **ADRs que desbloquea** | `ADR-003` |

---

## 1. Pregunta de Decisión

> ¿Cómo representar y consultar el Grafo Hidrológico Maestro —incluyendo aportes aguas arriba, drenaje local, tiempos de tránsito y efectos de remanso aguas abajo— para resolver delimitaciones en milisegundos sin reglas manuales por ciudad?

## 2. Requisitos Vinculados

- **Dominio (`RD`)**: `RD-01`
- **Funcionales (`RF`)**: `RF-10`, `RF-11`, `RF-12`, `RF-13`
- **No Funcionales (`RNF`)**: `RNF-03`, `RNF-04`
- **Decisiones Pendientes (`DP`)**: `DP-001`, `DP-011`

## 3. Restricciones No Negociables

1. El riesgo no se determina por radio en kilómetros sino por conectividad hidrográfica real contemplando remanso (`RD-01`).
2. La incorporación de nuevas cuencas debe lograrse cargando su topología en el grafo sin rediseñar el núcleo (`RNF-04`).
3. Los tiempos de tránsito y los indicadores mecánicos deben resolverse determinísticamente antes de cualquier inferencia (`RF-12`, `RF-13`).

## 4. Alternativas a Evaluar

### Alternativa A: Grafo en Memoria Serializado en Capa Oro (`rustworkx`) sobre HydroSHEDS / MERIT Hydro
- **Descripción**: Candidato de referencia en [docs/STACK_EXPLORATORIO.md](../../docs/STACK_EXPLORATORIO.md). Red dirigida con atributos físicos (longitud, pendiente, subcuenca, nodos de confluencia/remanso) construida offline y cargada en memoria con `rustworkx`.
- **Ventajas**: Recorridos aguas arriba/aguas abajo en microsegundos, cero latencia de red o base de datos, huella de memoria de pocos megabytes por cuenca.
- **Desventajas / Riesgos**: Requiere recarga o versionado limpio cuando se actualiza la topología; la búsqueda espacial inicial punto→subcuenca necesita índice espacial complementario (R-tree / DuckDB).

### Alternativa B: Grafo Relacional con `PostgreSQL + PostGIS + pgRouting` (CTEs Recursivas)
- **Descripción**: Persistir nodos y aristas hidrográficas en PostGIS y resolver recorridos mediante `WITH RECURSIVE` o `pgRouting` junto con la intersección espacial de localidades.
- **Ventajas**: Unifica consulta espacial y topológica en SQL transaccional.
- **Desventajas / Riesgos**: Latencia mayor por consulta concurrente y dependencia de servidor PostgreSQL activo.

### Alternativa C: Base de Datos de Grafos Dedicada (Neo4j / Memgraph)
- **Descripción**: Motor de grafos especializado para modelar relaciones `UPSTREAM_OF`, `DRAINS_TO` y `BACKWATER_AFFECTS`.
- **Ventajas**: Lenguaje de consulta expresivo (Cypher) para relaciones complejas.
- **Desventajas / Riesgos**: Agrega otro servidor pesado en RAM, sobrecarga operativa innecesaria para el tamaño de una red hidrográfica regional.

## 5. Criterios Ponderados de Evaluación

| Criterio | Peso (%) | Cómo se mide | Alt. A | Alt. B | Alt. C |
| --- | ---: | --- | ---: | ---: | ---: |
| Calidad y Trazabilidad de Datos | 25% | Fidelidad topológica en confluencias y remansos | - | - | - |
| Austeridad Operativa y Velocidad | 25% | RAM ocupada y latencia de delimitación por consulta | - | - | - |
| Rigor Científico / Anti-Fuga | 20% | Determinismo en tiempos de tránsito e indicadores | - | - | - |
| Extensibilidad y Portabilidad OSS | 15% | Facilidad para cargar nuevas cuencas desde datos abiertos | - | - | - |
| Simplicidad (1 Dev + Agentes) | 15% | Complejidad de despliegue y pruebas unitarias | - | - | - |
| **Total Ponderado** | **100%** | | **0.0** | **0.0** | **0.0** |

## 6. Prueba de Concepto (PoC) Mínima Verificable

- **Alcance de la PoC**: Construir un subgrafo de prueba sobre la confluencia real de la cuenca piloto (`DP-001`: **Paraguay–Paraná / Resistencia / La Leonesa / Las Palmas / Departamento Bermejo, Chaco**), modelando **nodos explícitos de confluencia y estaciones aguas abajo** (`DP-011`) para capturar el efecto remanso, resolver la unidad hidrológica de una localidad y verificar aportes aguas arriba, drenaje local y remanso aguas abajo.
- **Criterio de éxito de la PoC**: Delimitación correcta en `< 5 ms` y cálculo determinista de rezagos temporales (*lags*) según longitud y pendiente.
- **Evidencia adjunta / notas**: `<Pendiente de ejecución>`

## 7. Hallazgos y Recomendación

- **Alternativa recomendada**: `<Pendiente>`
- **Justificación**: `<Pendiente>`
- **Riesgos residuales y mitigación**: `<Pendiente>`

## 8. Checklist de Cierre (DoD del Spike)

- [ ] Al menos 3 alternativas evaluadas con evidencia o mediciones reales.
- [ ] Tabla ponderada completada.
- [ ] PoC mínima ejecutada y resultados registrados.
- [ ] Borrador de `ADR-003` redactado usando la [plantilla de ADR](../plantillas/plantilla-adr.md).
- [ ] Revisión y aprobación humana registrada antes de mover a `Hecho`.

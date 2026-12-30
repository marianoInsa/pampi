# SPIKE-02: Contratos Declarativos, Fuentes Reales, Orquestación y Fusión

| Campo | Valor |
| --- | --- |
| **ID** | `SPIKE-02` |
| **Tarjeta Kanban** | `KB-002` |
| **Título** | Contratos declarativos de ingesta, validación de fuentes reales y fusión multi-fuente |
| **Time-box** | `2–3 días` |
| **Estado** | `En Investigación` |
| **ADRs que desbloquea** | `ADR-002` |

---

## 1. Pregunta de Decisión

> ¿Qué mecanismo de contratos declarativos, orquestación por cadencia y algoritmo de fusión por consenso permite incorporar conectores *plug-and-play* con aislamiento de fallas, control de calidad físico y trazabilidad completa de licencias?

## 2. Requisitos Vinculados

- **Dominio (`RD`)**: `RD-02`, `RD-04`
- **Funcionales (`RF`)**: `RF-01` a `RF-09`
- **No Funcionales (`RNF`)**: `RNF-07`, `RNF-08`, `RNF-09`, `RNF-10`, `RNF-11`, `RNF-18`
- **Decisiones Pendientes (`DP`)**: `DP-002`, `DP-003`, `DP-008`, `DP-012`

## 3. Restricciones No Negociables

1. Ninguna fuente externa dicta el esquema interno; toda integración traduce a las 5 entidades canónicas (`RF-01`) cubriendo el set mínimo acordado en `DP-002` (`INA SIyAH`, `PNA`, `SMN`, `Open-Meteo Flood`, `NASA GPM/CHIRPS`, `Copernicus DEM/Sentinel-1`) sobre la cuenca piloto **Resistencia / La Leonesa / Las Palmas / Depto. Bermejo** (`DP-001`).
2. **Dagster desde el día 1** como orquestador de activos Medallón (linaje nativo y backfills), validando su perfil liviano en contenedores bajo principio **KEEP IT SIMPLE**. Evitar Apache Airflow.
3. La caída o cambio de formato de una fuente se aísla en su conector sin detener al resto (`RNF-07`), aplicando **media ponderada dinámica** e índice `Alta`/`Media`/`Baja` (`DP-008`).
4. Licencia **Apache-2.0** (código) + **CC-BY-4.0** (datos derivados), aislando fuentes no comerciales para reemplazo modular (`DP-003`, `RNF-18`).

## 4. Alternativas a Evaluar

### Alternativa A: Python (`uv`) + Pydantic v2 + Pandera + `dlt` + Dagster
- **Descripción**: Candidato de referencia en [docs/STACK_EXPLORATORIO.md](../../docs/STACK_EXPLORATORIO.md). Contratos tipados en Pydantic v2, reglas físicas declarativas con Pandera, conectores incrementales con `dlt` y linaje de activos Medallón con Dagster.
- **Ventajas**: Validación veloz en Rust (Pydantic v2), linaje nativo por activo, fácil reprocesamiento histórico y excelente DX para colaboradores en Python.
- **Desventajas / Riesgos**: Dagster agrega servicios daemon/webserver que hay que dimensionar dentro del presupuesto austero (`DP-004`).

### Alternativa B: Python (`uv`) + Pydantic v2 + Pandera + Orquestador Ligero (Prefect o `systemd`/cron + manifiesto YAML)
- **Descripción**: Mismos contratos Pydantic/Pandera, pero reemplazando Dagster por flujos ligeros en Prefect o tareas programadas declarativas por cadencia con registro propio de estado.
- **Ventajas**: Menor huella de memoria en reposo y menor curva de despliegue en un único nodo.
- **Desventajas / Riesgos**: Pierde grafo nativo de activos y UI de backfill/linaje sin construir herramientas propias.

### Alternativa C: Conectores en Lenguaje Compilado (Rust/Go) + Validación JSON Schema + Cola Ligera
- **Descripción**: Escribir los recolectores HTTP/GIS y validadores de contrato en binarios compilados desacoplados que escriben Bronce, dejando el procesamiento científico posterior en Python.
- **Ventajas**: Consumo mínimo de RAM y arranque instantáneo en recolección de alta cadencia.
- **Desventajas / Riesgos**: Fragmenta el stack entre dos lenguajes para colaboradores externos que quieran sumar una fuente regional (`RD-04`).

## 5. Criterios Ponderados de Evaluación

| Criterio | Peso (%) | Cómo se mide | Alt. A | Alt. B | Alt. C |
| --- | ---: | --- | ---: | ---: | ---: |
| Calidad y Trazabilidad de Datos | 25% | Validación física, linaje y manejo de cuarentena | - | - | - |
| Austeridad Operativa y Velocidad | 25% | RAM base del orquestador y latencia por ejecución | - | - | - |
| Rigor Científico / Anti-Fuga | 20% | Separación ocurrencia/emisión/objetivo en contratos | - | - | - |
| Extensibilidad y Portabilidad OSS | 15% | Esfuerzo para que un tercero sume un conector | - | - | - |
| Simplicidad (1 Dev + Agentes) | 15% | Facilidad de debugging, backfill y pruebas | - | - | - |
| **Total Ponderado** | **100%** | | **0.0** | **0.0** | **0.0** |

## 6. Prueba de Concepto (PoC) Mínima Verificable

- **Alcance de la PoC**: Inspeccionar acceso real, formato, frecuencia y licencia de al menos 3 fuentes de [docs/FUENTES_DE_DATOS.md](../../docs/FUENTES_DE_DATOS.md) (p. ej. `INA SIyAH`, `Open-Meteo Flood API`, `SMN` o `PNA`) y ejecutar un prototipo de contrato canónico + validación de salto físico imposible + fusión de dos series con cálculo de confianza.
- **Criterio de éxito de la PoC**: Ficha de licencia/latencia documentada en `docs/FUENTES_DE_DATOS.md` y prueba verificada de aislamiento ante timeout/dato corrupto.
- **Evidencia adjunta / notas**: `<Pendiente de ejecución>`

## 7. Hallazgos y Recomendación

- **Alternativa recomendada**: `<Pendiente>`
- **Justificación**: `<Pendiente>`
- **Riesgos residuales y mitigación**: `<Pendiente>`

## 8. Checklist de Cierre (DoD del Spike)

- [ ] Al menos 3 alternativas evaluadas con evidencia o mediciones reales.
- [ ] Tabla ponderada completada.
- [ ] PoC mínima ejecutada y resultados registrados.
- [ ] Borrador de `ADR-002` redactado usando la [plantilla de ADR](../plantillas/plantilla-adr.md).
- [ ] Revisión de `security-governance-auditor` sobre licencias (`RNF-18`) y aprobación humana registrada.

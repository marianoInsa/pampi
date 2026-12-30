# SPIKE-04: Catálogo Topográfico 2D, Ceros Locales y Calibración Radar

| Campo | Valor |
| --- | --- |
| **ID** | `SPIKE-04` |
| **Tarjeta Kanban** | `KB-004` |
| **Título** | Generación de catálogo topográfico 2D, equivalencia vertical y calibración con radar SAR |
| **Time-box** | `2 días` |
| **Estado** | `Backlog` |
| **ADRs que desbloquea** | `ADR-004` |

---

## 1. Pregunta de Decisión

> ¿Cómo precomputar y calibrar con evidencia satelital histórica (Sentinel-1 / SAOCOM / DFO) un catálogo discreto de manchas de inundación 2D que contemple ceros locales y defensas urbanas sin ejecutar simulación hidráulica en tiempo real?

## 2. Requisitos Vinculados

- **Dominio (`RD`)**: `RD-01`
- **Funcionales (`RF`)**: `RF-07`, `RF-14`
- **No Funcionales (`RNF`)**: `RNF-01`, `RNF-04`
- **Decisiones Pendientes (`DP`)**: `DP-006`, `DP-007`, `DP-015`

## 3. Restricciones No Negociables

1. Prohibido correr modelos hidrodinámicos 2D en tiempo real durante la consulta del usuario (`RNF-01`, `RNF-03`).
2. Toda altura de estación debe traducirse de forma trazable desde su "cero local" al datum unificado (`EPSG:4326 + POSGAR 2007/UTM 21S + EGM2008/IGN`, `DP-007`, `RF-07`).
3. El catálogo se precomputará en incrementos discretos de **25 cm** (`DP-006`) usando **HAND calibrado con manchas históricas SAR** (`Sentinel-1`/`SAOCOM`/`DFO`) + **máscaras OSM/manuales de defensas conocidas** (ej. Gran Resistencia) + etiqueta visible donde falte calibración satelital (`DP-015`, `RF-14`).

## 4. Alternativas a Evaluar

### Alternativa A: HAND Offline (`WhiteboxTools` + `GDAL/Rasterio`) + `Tippecanoe → PMTiles` sobre Copernicus DEM 30m
- **Descripción**: Candidato de referencia en [docs/STACK_EXPLORATORIO.md](../../docs/STACK_EXPLORATORIO.md). Calcular *Height Above Nearest Drainage* (HAND) offline en Rust (`WhiteboxTools`), aplicar máscaras de calibración SAR y empaquetar polígonos por incremento discreto (`25–50 cm`) en `PMTiles`.
- **Ventajas**: Procesamiento muy rápido, artefactos estáticos ultra livianos y listos para GPU del navegador.
- **Desventajas / Riesgos**: HAND puro en llanuras muy planas o áreas con terraplenes/defensas requiere corrección cuidadosa mediante evidencia SAR histórica (`DP-015`).

### Alternativa B: Flujo Clásico `GRASS GIS / TauDEM` + Almacenamiento en GeoPackage / PostGIS
- **Descripción**: Utilizar `GRASS GIS` o `TauDEM` para acumulación de flujo y HAND/inundación, sirviendo geometrías desde PostGIS o GeoPackage.
- **Ventajas**: Algoritmos hidrológicos muy probados en academia.
- **Desventajas / Riesgos**: Mayor lentitud de procesamiento offline y menor compresión/eficiencia de entrega web sin paso posterior a teselas vectoriales.

### Alternativa C: Híbrido HAND Regional + Escenarios Hidrodinámicos 2D Pre-Corridos (LISFLOOD-FP / HEC-RAS 2D) en Zonas Urbanas Críticas
- **Descripción**: Usar HAND calibrado como línea base general y sustituir o ajustar las geometrías de catálogo en ciudades piloto críticas con corridas offline de un modelo 2D simplificado.
- **Ventajas**: Mayor fidelidad hidráulica en zonas urbanas con defensas complejas y remanso.
- **Desventajas / Riesgos**: Aumenta el esfuerzo de preparación por ciudad nueva si no se automatiza bien (`RNF-04`).

## 5. Criterios Ponderados de Evaluación

| Criterio | Peso (%) | Cómo se mide | Alt. A | Alt. B | Alt. C |
| --- | ---: | --- | ---: | ---: | ---: |
| Calidad y Trazabilidad de Datos | 25% | Concordancia espacial (IoU) frente a manchas SAR reales | - | - | - |
| Austeridad Operativa y Velocidad | 25% | Tiempo de generación offline y tamaño final de polígonos | - | - | - |
| Rigor Científico / Anti-Fuga | 20% | Consistencia vertical entre cero local y DEM | - | - | - |
| Extensibilidad y Portabilidad OSS | 15% | Reproducibilidad de pipeline en nuevas cuencas | - | - | - |
| Simplicidad (1 Dev + Agentes) | 15% | Automatización y mantenimiento de herramientas GIS | - | - | - |
| **Total Ponderado** | **100%** | | **0.0** | **0.0** | **0.0** |

## 6. Prueba de Concepto (PoC) Mínima Verificable

- **Alcance de la PoC**: Procesar un recorte de DEM (Copernicus 30m) en la cuenca piloto, generar curvas HAND para 3 incrementos de altura, comparar contra al menos 1 mancha histórica de inundación (DFO / Sentinel-1 / CONAE) y medir tamaño del artefacto resultante.
- **Criterio de éxito de la PoC**: Generación reproducible en minutos y métricas medidas de ajuste frente a la mancha histórica de referencia.
- **Evidencia adjunta / notas**: `<Pendiente de ejecución>`

## 7. Hallazgos y Recomendación

- **Alternativa recomendada**: `<Pendiente>`
- **Justificación**: `<Pendiente>`
- **Riesgos residuales y mitigación**: `<Pendiente>`

## 8. Checklist de Cierre (DoD del Spike)

- [ ] Al menos 3 alternativas evaluadas con evidencia o mediciones reales.
- [ ] Tabla ponderada completada.
- [ ] PoC mínima ejecutada y resultados registrados.
- [ ] Borrador de `ADR-004` redactado usando la [plantilla de ADR](../plantillas/plantilla-adr.md).
- [ ] Revisión y aprobación humana registrada antes de mover a `Hecho`.

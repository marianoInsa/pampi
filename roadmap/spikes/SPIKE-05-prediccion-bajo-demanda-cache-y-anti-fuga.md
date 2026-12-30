# SPIKE-05: Predicción Bajo Demanda, Caché Hidrológico y Anti-Fuga

| Campo | Valor |
| --- | --- |
| **ID** | `SPIKE-05` |
| **Tarjeta Kanban** | `KB-005` |
| **Título** | Motor predictivo 1D bajo demanda, caché por unidad hidrológica, explicabilidad y anti-fuga |
| **Time-box** | `2 días` |
| **Estado** | `Backlog` |
| **ADRs que desbloquea** | `ADR-005` |

---

## 1. Pregunta de Decisión

> ¿Qué combinación de modelos predictivos 1D (corto plazo con bandas y mediano/largo plazo probabilístico), mecanismo de explicación causal, caché por unidad hidrológica y barreras anti-fuga garantiza rigor científico y latencia interactiva en CPU?

## 2. Requisitos Vinculados

- **Dominio (`RD`)**: `RD-01`, `RD-03`
- **Funcionales (`RF`)**: `RF-19` a `RF-24`
- **No Funcionales (`RNF`)**: `RNF-02`, `RNF-03`, `RNF-05`, `RNF-06`, `RNF-11`, `RNF-12`
- **Decisiones Pendientes (`DP`)**: `DP-009`, `DP-010`, `DP-016`

## 3. Restricciones No Negociables

1. **No reinventar la rueda (`DP-010`)**: antes de proponer o fijar modelos predictivos, realizar una **revisión de literatura científica probada** (hidrología operativa, ensembles y ML hidrológico validado) para presentar opciones respaldadas al propietario.
2. Inferencia exclusivamente bajo demanda sobre el recorte del Grafo Hidrológico, con caché compartida por unidad hidrológica invalidada por cambios relevantes en Capa Oro + TTL de seguridad (`3–6 h` corto plazo, `7 d` mediano/largo) bajo interfaz intercambiable **Valkey / SQLite-DiskCache** (`DP-009`, `RNF-02`, `RNF-03`, `RNF-06`).
3. Prevención estructural de fuga temporal (`RNF-11`) y reproducibilidad exacta de cualquier predicción histórica (`RNF-12`).
4. Desacoplamiento total entre Capa Oro y motor predictivo para poder versionar o correr modelos en paralelo (`RNF-05`).

## 4. Alternativas a Evaluar

### Alternativa A: `LightGBM` (Regresión Cuantílica) + `TreeSHAP` + `ONNX Runtime` + `FastAPI` + `Valkey/DiskCache`
- **Descripción**: Candidato de referencia en [docs/STACK_EXPLORATORIO.md](../../docs/STACK_EXPLORATORIO.md). Modelo global tabular con variables físicas de cuenca e indicadores mecánicos, cuantiles (10/50/90) para bandas de incertidumbre, explicación instantánea vía `TreeSHAP` y API asíncrona con caché.
- **Ventajas**: Inferencia en milisegundos en CPU, cero GPU en producción, explicabilidad nativa por factor causal (lluvia local vs. crecida aguas arriba vs. remanso).
- **Desventajas / Riesgos**: Requiere ingeniería cuidadosa de variables de rezago (*lags*) desde el motor mecánico para capturar dependencias temporales largas.

### Alternativa B: Modelos Hidrológicos Conceptuales/Estadísticos Livianos (HBV / GR4J + Regresión Cuantílica Lineal/GAM)
- **Descripción**: Combinar modelos lluvia-escorrentía conceptuales de pocos parámetros por subcuenca con calibración estadística de cuantiles y ensambles GloFAS.
- **Ventajas**: Fuerte base física, pocos datos históricos requeridos para calibrar y alta interpretabilidad inherente.
- **Desventajas / Riesgos**: Menor flexibilidad para capturar dinámicas complejas de confluencia y remanso multi-fuente frente a modelos basados en árboles o redes.

### Alternativa C: Deep Learning Multi-Cuenca (`PyTorch` LSTM / TiDE exportado a `ONNX Runtime`)
- **Descripción**: Entrenar offline una arquitectura secuencial multi-cuenca consciente de atributos estáticos y servirla vía `ONNX Runtime` en CPU.
- **Ventajas**: Captura dependencias temporales largas y no linealidades complejas entre múltiples estaciones.
- **Desventajas / Riesgos**: Mayor costo de entrenamiento, necesidad de más datos históricos limpios y explicabilidad causal más costosa que `TreeSHAP`.

## 5. Criterios Ponderados de Evaluación

| Criterio | Peso (%) | Cómo se mide | Alt. A | Alt. B | Alt. C |
| --- | ---: | --- | ---: | ---: | ---: |
| Calidad y Trazabilidad de Datos | 25% | Precisión frente a línea base y calibración de bandas | - | - | - |
| Austeridad Operativa y Velocidad | 25% | Latencia de inferencia en CPU y RAM en producción | - | - | - |
| Rigor Científico / Anti-Fuga | 20% | Facilidad de backtesting *point-in-time* y explicabilidad | - | - | - |
| Extensibilidad y Portabilidad OSS | 15% | Desacoplamiento para correr modelos en paralelo (`RNF-05`) | - | - | - |
| Simplicidad (1 Dev + Agentes) | 15% | Esfuerzo de entrenamiento, versionado y mantenimiento | - | - | - |
| **Total Ponderado** | **100%** | | **0.0** | **0.0** | **0.0** |

## 6. Prueba de Concepto (PoC) Mínima Verificable

- **Alcance de la PoC**: Ejecutar un backtesting *point-in-time* sobre una serie histórica de la cuenca piloto comparando una línea base simple contra el candidato principal, midiendo latencia de inferencia en CPU, tiempo de cálculo de explicabilidad causal y acierto de caché bajo consultas concurrentes simuladas.
- **Criterio de éxito de la PoC**: Latencia de inferencia en CPU `< 500 ms` por consulta sin caché, `< 20 ms` con caché y cero acceso a datos con fecha de emisión posterior a la consulta simulada.
- **Evidencia adjunta / notas**: `<Pendiente de ejecución>`

## 7. Hallazgos y Recomendación

- **Alternativa recomendada**: `<Pendiente>`
- **Justificación**: `<Pendiente>`
- **Riesgos residuales y mitigación**: `<Pendiente>`

## 8. Checklist de Cierre (DoD del Spike)

- [ ] Al menos 3 alternativas evaluadas con evidencia o mediciones reales.
- [ ] Tabla ponderada completada.
- [ ] PoC mínima ejecutada y resultados registrados.
- [ ] Borrador de `ADR-005` redactado usando la [plantilla de ADR](../plantillas/plantilla-adr.md).
- [ ] Revisión de `security-governance-auditor` sobre prevención de fuga temporal (`RNF-11`) y aprobación humana registrada.

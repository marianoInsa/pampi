# Matriz de Trazabilidad de Requisitos — PAMPI

Este documento verifica la cobertura del **100%** de los identificadores definidos en [docs/PROPUESTA_PROYECTO_PAMPI.md](../docs/PROPUESTA_PROYECTO_PAMPI.md): `RD-01..04`, `RF-01..26`, `RNF-01..18` y `CE-01..04`.

---

## 1. Requerimientos del Dominio y Negocio (`RD-01` a `RD-04`)

| ID | Título corto | Fase(s) | Spike(s) | Tarjeta(s) Kanban |
| --- | --- | --- | --- | --- |
| `RD-01` | Cobertura hidrológica realista (llanura, confluencias, remanso) | Fase 2, Fase 4, Fase 5 | `SPIKE-03` | `KB-017`, `KB-032`, `KB-038` |
| `RD-02` | Independencia de proveedores únicos y degradación controlada | Fase 1, Fase 5 | `SPIKE-02` | `KB-013`, `KB-015`, `KB-016`, `KB-037` |
| `RD-03` | Utilidad dual (ciudadano + analista/investigador) | Fase 3, Fase 4, Fase 5 | `SPIKE-07` | `KB-024`, `KB-025`, `KB-032`, `KB-035` |
| `RD-04` | Sostenibilidad comunitaria y extensibilidad abierta | Fase 0, Fase 1, Fase 6 | `SPIKE-02`, `SPIKE-06` | `KB-009`, `KB-011`, `KB-039`, `KB-040` |

---

## 2. Requisitos Funcionales (`RF-01` a `RF-26`)

| ID | Área | Fase(s) | Spike(s) | Tarjeta(s) Kanban |
| --- | --- | --- | --- | --- |
| `RF-01` | Registro, activación y versionado declarativo de conectores | Fase 1 | `SPIKE-02` | `KB-011` |
| `RF-02` | Recolección desacoplada por cadencia y registro operativo | Fase 1 | `SPIKE-02` | `KB-013` |
| `RF-03` | Almacenamiento intacto en Capa Bronce con linaje completo | Fase 1 | `SPIKE-01`, `SPIKE-02` | `KB-012` |
| `RF-04` | Reingesta y reprocesamiento histórico desde Capa Bronce | Fase 1 | `SPIKE-01`, `SPIKE-02` | `KB-012` |
| `RF-05` | Normalización UTC y separación ocurrencia / emisión / objetivo | Fase 1 | `SPIKE-02`, `SPIKE-05` | `KB-014` |
| `RF-06` | Validación física automática con banderas explícitas de calidad | Fase 1 | `SPIKE-02` | `KB-014` |
| `RF-07` | Tablas de equivalencia vertical (ceros locales) y espacial | Fase 1, Fase 2 | `SPIKE-04` | `KB-014`, `KB-021` |
| `RF-08` | Fusión multi-fuente por pesos dinámicos de confiabilidad | Fase 1 | `SPIKE-02` | `KB-015` |
| `RF-09` | Cálculo y exposición del índice de confianza y divergencias | Fase 1, Fase 3 | `SPIKE-02`, `SPIKE-07` | `KB-015`, `KB-025` |
| `RF-10` | Grafo Hidrológico Maestro (aguas arriba, local, remanso) | Fase 2 | `SPIKE-03` | `KB-017` |
| `RF-11` | Delimitación mecánica por localidad, división o coordenada | Fase 2 | `SPIKE-03` | `KB-018` |
| `RF-12` | Indicadores hidrológicos mecánicos continuos | Fase 2 | `SPIKE-03` | `KB-020` |
| `RF-13` | Alineación temporal determinista por tiempos de tránsito | Fase 2 | `SPIKE-03` | `KB-019` |
| `RF-14` | Catálogo precomputado 2D calibrable con evidencia satelital | Fase 2 | `SPIKE-04` | `KB-021` |
| `RF-15` | Mapa interactivo con carga progresiva de estado 0–24 h | Fase 3 | `SPIKE-06`, `SPIKE-07` | `KB-023`, `KB-024` |
| `RF-16` | Capas temáticas independientes superponibles | Fase 3 | `SPIKE-06`, `SPIKE-07` | `KB-024` |
| `RF-17` | Inspector de estación/tramo (series, umbrales, fuentes, confianza) | Fase 3 | `SPIKE-06`, `SPIKE-07` | `KB-025` |
| `RF-18` | Controles de línea de tiempo reciente | Fase 3 | `SPIKE-06`, `SPIKE-07` | `KB-026` |
| `RF-19` | Solicitud de predicción bajo demanda (corto vs. mediano/largo) | Fase 4 | `SPIKE-05` | `KB-029`, `KB-030`, `KB-033` |
| `RF-20` | Consulta previa a caché vigente por unidad hidrológica | Fase 4 | `SPIKE-05` | `KB-028` |
| `RF-21` | Avance proyectado día a día (1–15d) con bandas de incertidumbre | Fase 4 | `SPIKE-05`, `SPIKE-07` | `KB-029`, `KB-031` |
| `RF-22` | Probabilidades de superación y simulador condicional (largo plazo) | Fase 4 | `SPIKE-05`, `SPIKE-07` | `KB-030`, `KB-031` |
| `RF-23` | Panel de explicabilidad hidrológica (ríos + incidencia causal) | Fase 4 | `SPIKE-05`, `SPIKE-07` | `KB-032` |
| `RF-24` | Archivo de predicciones y evaluación periódica (backtesting) | Fase 5 | `SPIKE-05` | `KB-034` |
| `RF-25` | Exportación técnica trazable con metadatos y atribución | Fase 5 | `SPIKE-06` | `KB-035` |
| `RF-26` | Atribución persistente de fuentes y aviso oficial de emergencia | Fase 3, Fase 5 | `SPIKE-07` | `KB-026`, `KB-036` |

---

## 3. Requisitos No Funcionales (`RNF-01` a `RNF-18`)

| ID | Categoría | Fase(s) | Spike(s) | Tarjeta(s) Kanban |
| --- | --- | --- | --- | --- |
| `RNF-01` | Fluidez cartográfica con geometrías precomputadas | Fase 3 | `SPIKE-04`, `SPIKE-06` | `KB-023`, `KB-027` |
| `RNF-02` | Latencia interactiva en caché e inferencia acotada | Fase 4 | `SPIKE-05` | `KB-028`, `KB-033` |
| `RNF-03` | Austeridad operativa sin simulación continua global | Fase 0, Fase 1, Fase 4 | `SPIKE-01`, `SPIKE-05` | `KB-001`, `KB-010`, `KB-028` |
| `RNF-04` | Escalabilidad geográfica vía grafo, catálogos y adaptadores | Fase 2, Fase 6 | `SPIKE-03`, `SPIKE-04` | `KB-017`, `KB-040` |
| `RNF-05` | Desacoplamiento y evolución paralela de modelos predictivos | Fase 4, Fase 6 | `SPIKE-05` | `KB-029`, `KB-042` |
| `RNF-06` | Escalabilidad de concurrencia mediante caché compartido | Fase 4, Fase 5 | `SPIKE-05` | `KB-028`, `KB-037` |
| `RNF-07` | Aislamiento de fallas de fuentes externas en conectores | Fase 1, Fase 5 | `SPIKE-02` | `KB-013`, `KB-016`, `KB-036` |
| `RNF-08` | Degradación controlada con ajuste a la baja de confianza | Fase 1, Fase 5 | `SPIKE-02` | `KB-015`, `KB-016`, `KB-037` |
| `RNF-09` | Idempotencia de ingesta, limpieza y consolidación | Fase 1 | `SPIKE-01`, `SPIKE-02` | `KB-012`, `KB-014`, `KB-016` |
| `RNF-10` | Linaje completo desde interfaz hasta Capa Bronce | Fase 1, Fase 2, Fase 5 | `SPIKE-01`, `SPIKE-02` | `KB-012`, `KB-022`, `KB-035` |
| `RNF-11` | Prevención estructural de fuga temporal | Fase 1, Fase 4, Fase 5 | `SPIKE-02`, `SPIKE-05` | `KB-014`, `KB-028`, `KB-036` |
| `RNF-12` | Reproducibilidad exacta de predicciones históricas | Fase 4, Fase 5 | `SPIKE-05` | `KB-028`, `KB-034` |
| `RNF-13` | Claridad visual multinivel y paletas aptas para daltonismo | Fase 3 | `SPIKE-07` | `KB-024` |
| `RNF-14` | Diseño responsivo desktop y móvil de emergencia | Fase 3 | `SPIKE-07` | `KB-027` |
| `RNF-15` | Preparación para internacionalización y unidades | Fase 3, Fase 6 | `SPIKE-07` | `KB-024`, `KB-041` |
| `RNF-16` | Independencia de plataforma y portabilidad de despliegue | Fase 0, Fase 1 | `SPIKE-01`, `SPIKE-06` | `KB-001`, `KB-010` |
| `RNF-17` | Observabilidad integral estructurada | Fase 1, Fase 5 | `SPIKE-06` | `KB-010`, `KB-037` |
| `RNF-18` | Cumplimiento de licencias, atribución y privacidad sin PII | Fase 0, Fase 1, Fase 5 | `SPIKE-02`, `SPIKE-07` | `KB-009`, `KB-016`, `KB-035`, `KB-036` |

---

## 4. Criterios de Calidad y Éxito (`CE-01` a `CE-04`)

| ID | Dimensión | Verificación Final | Tarjeta(s) Kanban | Evidencia Requerida |
| --- | --- | --- | --- | --- |
| `CE-01` | Integridad y fusión de datos | Fase 5 | `KB-015`, `KB-016`, `KB-037`, `KB-038` | Continuidad ante caídas de fuentes, reducción de ruido e índice de confianza visible |
| `CE-02` | Pertinencia hidrológica del recorte | Fase 5 | `KB-017`, `KB-022`, `KB-032`, `KB-038` | Identificación automática de aportes aguas arriba, drenaje local y remanso sin reglas manuales por ciudad |
| `CE-03` | Desempeño predictivo calibrado | Fase 5 | `KB-029`, `KB-030`, `KB-034`, `KB-038` | Superación de línea base 1D, calibración probabilística consistente y concordancia espacial vs. satélite |
| `CE-04` | Adopción y extensibilidad abierta | Fase 5 / Fase 6 | `KB-011`, `KB-038`, `KB-039`, `KB-040` | Integración verificada de nueva fuente o cuenca siguiendo únicamente guías y contratos |

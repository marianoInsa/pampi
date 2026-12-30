# ADR-007: Gobernanza de Licencias, Atribución Legal, Privacidad, Avisos Oficiales y Honestidad Científica

| Campo | Valor |
| --- | --- |
| **ID** | `ADR-007` |
| **Fecha** | `2026-12-30` |
| **Estado** | `Aprobado` |
| **Spike origen** | `SPIKE-07` (`KB-007`) |
| **Aprobado por** | `Propietario Humano (HITL)` |

---

## 1. Contexto y Requisitos

PAMPI integra fuentes heterogéneas (organismos nacionales, agencias espaciales y modelos globales) con distinta cadencia, cobertura y licencias (`DP-002`, `DP-003`). En situaciones de emergencia hídrica, omitir la incertidumbre, ocultar fallas de sensores o presentar áreas sin calibración satelital como exactas genera falsa precisión y riesgo para la población (`RF-09`, `RF-26`, `DP-015`, `RNF-08`, `RNF-12`, `RNF-18`).

## 2. Decisión Tomada

Se establecen cinco reglas no negociables de transparencia científica y cumplimiento legal en interfaz y exportaciones:
1. **Aviso oficial persistente (`RF-26`)**: Todas las vistas y paquetes exportados muestran de forma permanente el carácter orientativo de PAMPI frente a **Defensa Civil, Protección Civil, Prefectura Naval Argentina (PNA) y el SMN**.
2. **Índice de confianza y degradación explícita (`RF-09`, `RNF-08`)**: Toda medición consolidada y predicción expone su índice de confianza (`Alta` / `Media` / `Baja`). Ante divergencia significativa entre fuentes o caída de sensores terrestres primarios, la interfaz muestra el aviso estandarizado `es-AR` y degrada el nivel de confianza.
3. **Etiquetado visible de calibración satelital (`DP-015`)**: Toda zona o tramo fluvial cuyo catálogo 2D opere únicamente con HAND base sin calibración histórica SAR (`Sentinel-1` / `SAOCOM` / `DFO`) ni relevamiento de defensas urbanas debe renderizarse con trama punteada diferenciada y la etiqueta explícita *"Sin calibración satelital histórica"*.
4. **Límites físicos en mediano/largo plazo (`RNF-11`, `RNF-12`)**: El horizonte de semanas a 4 meses solo expone probabilidades de superación de umbrales y simulador condicional, prohibiendo mostrar pronósticos deterministas diarios más allá del día 15.
5. **Licenciamiento y atribución automática (`DP-003`, `RNF-18`)**: El código se distribuye bajo **Apache-2.0** y los datos derivados bajo **CC-BY-4.0**. Cada consulta en UI y cada paquete exportado (`DP-013`) incluye automáticamente el bloque/archivo de atribución con todas las fuentes contribuyentes y sus licencias originales, sin almacenar PII de los ciudadanos consultantes (ni coordenadas consultadas asociadas a identidad).

## 3. Alternativas Descartadas

| Alternativa | Motivo principal de descarte |
| --- | --- |
| Mostrar aviso oficial únicamente en pie de página o modal inicial descartable | Un modal inicial se cierra sin leer y el pie de página queda fuera de vista en móvil; viola `RF-26` en emergencias. |
| Ocultar zonas sin calibración SAR o mostrarlas igual que zonas calibradas | Ocultarlas deja sin cobertura preliminar a localidades rurales; mostrarlas sin etiqueta genera falsa precisión (`DP-015`). |

## 4. Consecuencias

- **Austeridad operativa, latencia y concurrencia (`RNF-01..03`, `RNF-06`)**: Los metadatos de atribución, confianza y bandera de calibración viajan precalculados en la Capa Oro (`KB-021`/`KB-022`), sin costo de cómputo adicional en tiempo de consulta.
- **Trazabilidad, rigor científico y anti-fuga (`RNF-10..12`)**: Garantiza correspondencia exacta entre lo que el usuario ve en pantalla, el linaje en Capa Bronce/Plata y los límites físicos de predictibilidad.
- **Licencias, portabilidad OSS y privacidad (`RNF-16`, `RNF-18`)**: Blindaje legal claro (`Apache-2.0` + `CC-BY-4.0`), trazabilidad automática de fuentes aguas abajo y cumplimiento estricto de cero PII innecesaria.
- **Mantenibilidad comunitaria y para 1 dev + agentes (`RD-04`, `RNF-04..05`)**: Los textos y banderas de calibración/confianza se gestionan de forma declarativa desde el contrato de fuente y la metadata del catálogo 2D.

## 5. Plan de Reversión o Evolución

A medida que se incorporen nuevas manchas históricas SAR (`SAOCOM`/`Sentinel-1`) o relevamientos locales de defensas en nuevas cuencas, las zonas pasarán automáticamente de `Sin calibración satelital` a `Calibrado SAR` mediante actualización de metadata en Capa Oro, sin cambios en la interfaz ni en los contratos de exportación.

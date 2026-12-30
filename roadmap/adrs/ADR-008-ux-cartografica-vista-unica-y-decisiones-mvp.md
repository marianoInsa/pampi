# ADR-008: Convenciones UX Cartográfica en Vista Única, Accesibilidad Visual y Cierre de Decisiones MVP

| Campo | Valor |
| --- | --- |
| **ID** | `ADR-008` |
| **Fecha** | `2026-12-30` |
| **Estado** | `Aprobado` |
| **Spike origen** | `SPIKE-07` (`KB-007`) |
| **Aprobado por** | `Propietario Humano (HITL)` |

---

## 1. Contexto y Requisitos

PAMPI debe servir simultáneamente a ciudadanos en situación de emergencia climática y a analistas hidrológicos que auditan series, incertidumbre y desempeño histórico (`RD-03`). La interfaz debe separar visual y analíticamente los tres horizontes temporales (0–24 h observacional, 1–15 días predictivo con bandas y semanas–4 meses probabilístico), priorizar usabilidad móvil (`RNF-14`), garantizar accesibilidad para daltonismo (`RNF-13`), soportar internacionalización (`RNF-15`) y operar bajo los mandatos cerrados `DP-005` (`es-AR` y sistema métrico), `DP-014` (vista única de mapa sin modo analista separado) y `DP-016` (métricas públicas en dos niveles de lectura).

## 2. Decisión Tomada

Se adopta la **Alternativa A: Mapa Progresivo en Vista Única + Cajón Único Dirigido por Horizontes (`Ahora 0–24h` / `1–15 días` / `Escenarios hasta 4 meses`) + Acordeón Técnico Expandible**:
1. **Vista única (`DP-014`)**: No existe selector de modo ciudadano/analista. Toda persona navega el mapa, consulta una localidad y ejecuta predicciones bajo demanda desde el mismo flujo.
2. **Revelación progresiva (`DP-016`)**: Por defecto se muestra el resumen ciudadano (nivel de riesgo, índice de confianza `Alta/Media/Baja`, nivel actual o pico esperado, rango `p10–p90`, margen típico reciente en `cm` y aviso oficial). Un bloque colapsable único (*"Ver detalle técnico, causas y métricas"*) expone gráficos `uPlot`, explicación causal del Grafo Hidrológico (`RF-23`), tabla de fuentes y pesos, métricas de backtesting (`MAE`/`RMSE`, `NSE`/`KGE`, cobertura `p10–p90`, `Brier Score`, `IoU`) y exportación trazable (`DP-013`).
3. **Diseño responsivo móvil (`RNF-14`)**: En pantallas `< 768px`, el cajón opera como *bottom sheet* de 3 alturas (`22%`, `52%`, `88%`) con controles de horizonte y selector de banda (`p10`/`p50`/`p90`) accesibles sin ocultar la barra superior ni el aviso oficial.
4. **Paletas accesibles (`RNF-13`)**:
   - **Riesgo**: Okabe-Ito + Paul Tol (`#009E73` Normal, `#E69F00` Vigilancia, `#D55E00` Alerta, `#882255` Evacuación/Crítico) con codificación redundante (iconos y tramas) y contraste WCAG 2.1 AA (`>= 4.5:1` texto normal, `>= 3.0:1` gráficos).
   - **Bandas de incertidumbre `p10–p90`**: escala azul monocromática-luminancia (`#0072B2`, `#004C78`, `#56B4E9`) diferenciada por opacidad y borde sólido vs. discontinuo.
   - **Confianza**: Alta (`#0072B2`), Media (`#E69F00`), Baja (`#475569`) y Sin calibración SAR (`#F1F5F9` con borde discontinuo `#475569`).
5. **Idioma y unidades (`DP-005`, `RNF-15`)**: Interfaz inicial en `es-AR` y unidades métricas (`m`, `m³/s`, `mm`) mediante diccionario i18n desacoplado listo para `EN`/`PT` en `Fase 6`.

## 3. Alternativas Descartadas

| Alternativa | Motivo principal de descarte |
| --- | --- |
| Modo dual separado (Ciudadano vs. Analista) | Descartado por mandato `DP-014`; duplica vistas, fragmenta el mantenimiento y oculta contexto útil al ciudadano. |
| Panel único de tarjetas apiladas sin pestañas de horizonte (Alt. B) | Genera scroll largo en móvil (`390px`) y debilita la separación visual entre observación, pronóstico y probabilidad estacional. |
| Mapa minimalista con inspector modal (Alt. C) | Obliga a clics extra y dificulta comparar simultáneamente el hidrograma y la extensión 2D en pantalla de escritorio. |

## 4. Consecuencias

- **Austeridad operativa, latencia y concurrencia (`RNF-01..03`, `RNF-06`)**: La carga progresiva de detalles técnicos bajo demanda evita renderizar series e historiales pesados hasta que el usuario expande el acordeón, reduciendo consumo de memoria en móviles de gama baja.
- **Trazabilidad, rigor científico y anti-fuga (`RNF-10..12`)**: La separación en pestañas por horizonte y la exposición obligatoria de bandas `p10–p90` impiden confundir estado observado con pronóstico o tendencia estacional.
- **Licencias, portabilidad OSS y privacidad (`RNF-16`, `RNF-18`)**: Uso de estándares web abiertos y diccionarios i18n locales sin trackers ni recolección de PII.
- **Mantenibilidad comunitaria y para 1 dev + agentes (`RD-04`, `RNF-04..05`)**: Un único árbol de componentes para todos los usuarios reduce a la mitad la superficie de pruebas UI y simplifica futuras contribuciones OSS.

## 5. Plan de Reversión o Evolución

Si las pruebas de usabilidad con usuarios locales en la cuenca piloto (`DP-001`) muestran fricción en pantallas muy pequeñas (`< 360px`), se podrá mover la tabla de backtesting a una vista secundaria enlazada manteniendo intactos los contratos de API, las paletas accesibles y la vista única cartográfica.

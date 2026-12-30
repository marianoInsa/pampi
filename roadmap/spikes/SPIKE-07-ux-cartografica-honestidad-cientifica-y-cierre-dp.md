# SPIKE-07: UX Cartográfica, Honestidad Científica y Cierre de Decisiones `DP-*`

| Campo | Valor |
| --- | --- |
| **ID** | `SPIKE-07` |
| **Tarjeta Kanban** | `KB-007` |
| **Título** | Experiencia cartográfica multinivel, honestidad científica y cierre de `DP-001..016` |
| **Time-box** | `2 días` |
| **Estado** | `Cerrado` |
| **ADRs que desbloquea** | `ADR-007`, `ADR-008` + cierre `DP-*` Pre-Gate |

---

## 1. Pregunta de Decisión

> ¿Cómo debe estructurarse la interfaz cartográfica, visual y textual de PAMPI para ofrecer claridad inmediata al ciudadano y rigor completo al analista —comunicando confianza, incertidumbre, causalidad y límites oficiales sin generar falsa precisión— y qué valores cierran las decisiones `DP-*` Pre-Gate?

## 2. Requisitos Vinculados

- **Dominio (`RD`)**: `RD-03`
- **Funcionales (`RF`)**: `RF-09`, `RF-15` a `RF-18`, `RF-21` a `RF-23`, `RF-26`
- **No Funcionales (`RNF`)**: `RNF-13`, `RNF-14`, `RNF-15`, `RNF-18`
- **Decisiones Pendientes (`DP`)**: `DP-001` a `DP-016` (priorizando `Pre-Gate Arquitectónico`)

## 3. Restricciones No Negociables

1. Diferenciar visual y analíticamente los 3 horizontes (0–24h observacional, 1–15d predictivo con bandas, semanas–4 meses probabilístico).
2. Comunicar siempre nivel de confianza, fuentes contribuyentes, atribución oficial y aviso orientativo frente a Defensa/Protección Civil (`RF-09`, `RF-26`).
3. Paletas accesibles para daltonismo (`RNF-13`) y diseño responsivo prioritario para móvil en emergencias (`RNF-14`).

## 4. Alternativas a Evaluar (dentro de la Vista Única Decidida en `DP-014`)

> Decisión cerrada (`DP-014`): PAMPI tendrá **una sola vista de mapa** (sin modo analista separado ni conmutador de modos), donde cualquier usuario navega, hace zoom sobre su ciudad y solicita predicciones. Las alternativas evalúan cómo organizar progresivamente la información y las métricas (`DP-016`) dentro de esa vista única.

### Alternativa A: Mapa Progresivo + Cajón Único Dirigido por Horizontes (*Ahora* / *1–15 días* / *Escenarios*) + Acordeón Técnico
- **Descripción**: La vista única organiza la consulta de la ciudad/tramo en 3 pestañas de horizonte, mostrando por defecto el resumen ciudadano (riesgo, confianza `Alta/Media/Baja`, margen en cm y aviso oficial) con un bloque colapsable *"Ver detalle técnico y métricas"* (`MAE`/`RMSE`, `NSE`/`KGE`, bandas `p10–p90`, fuentes).
- **Ventajas**: Refuerza la separación científica entre observación, pronóstico y escenario sin duplicar modos ni abrumar al ciudadano.
- **Desventajas / Riesgos**: Requiere cuidar la altura del cajón en pantallas móviles para no tapar el mapa.

### Alternativa B: Mapa Progresivo + Panel Lateral/Inferior Único con Tarjetas Apiladas por Prioridad
- **Descripción**: Al seleccionar una localidad o estación, un único panel responsivo muestra en orden fijo: (1) estado/alerta actual y confianza, (2) selector de horizonte + deslizador temporal, (3) explicación causal y (4) enlace discreto a series históricas, métricas de backtesting y exportación.
- **Ventajas**: Cero cambios de pestaña dentro del panel; lectura vertical directa en móvil.
- **Desventajas / Riesgos**: Puede generar scroll largo si no se colapsan adecuadamente las series e indicadores.

### Alternativa C: Mapa Minimalista + Barra Superior de Horizontes + Inspector Modal/Contextual Bajo Demanda
- **Descripción**: Mantener el 90% de la pantalla para el mapa WebGL con barra superior de horizonte y mostrar el resumen de riesgo en una tarjeta compacta, abriendo gráficos `uPlot`, tabla de fuentes y métricas `DP-016` en un cajón contextual expandible.
- **Ventajas**: Máximo protagonismo cartográfico en emergencias móviles (`RNF-14`).
- **Desventajas / Riesgos**: Exige un clic adicional para comparar el hidrograma simultáneamente con el mapa.

## 5. Criterios Ponderados de Evaluación

| Criterio | Peso (%) | Cómo se mide | Alt. A (Cajón por Horizontes + Acordeón) | Alt. B (Tarjetas Apiladas) | Alt. C (Mapa Minimalista + Modal) |
| --- | ---: | --- | ---: | ---: | ---: |
| Calidad y Trazabilidad de Datos | 25% | Visibilidad de fuentes, confianza (`RF-09`) y linaje (`RF-25`) | 5 (`1.25`) | 4 (`1.00`) | 4 (`1.00`) |
| Austeridad Operativa y Velocidad | 25% | Flujo directo en móvil `390px` (`RNF-14`) con mínimos pasos | 5 (`1.25`) | 3 (`0.75`) | 4 (`1.00`) |
| Rigor Científico / Anti-Fuga | 20% | Separación clara de los 3 horizontes e incertidumbre | 5 (`1.00`) | 4 (`0.80`) | 4 (`0.80`) |
| Extensibilidad y Portabilidad OSS | 15% | Preparación para i18n (`RNF-15`) y atribución (`RNF-18`) | 5 (`0.75`) | 4 (`0.60`) | 4 (`0.60`) |
| Simplicidad (1 Dev + Agentes) | 15% | Reutilización de vistas y componentes | 4 (`0.60`) | 5 (`0.75`) | 3 (`0.45`) |
| **Total Ponderado** | **100%** | | **4.85 / 5.00** | **3.90 / 5.00** | **3.85 / 5.00** |

## 6. Prueba de Concepto (PoC) Mínima Verificable

- **Alcance de la PoC**: Wireframes desktop (`>= 1280px`) y móvil (`390px`) para los 3 horizontes en vista única (`DP-014`), escalas hexadecimales verificadas contra deuteranopia/protanopia/tritanopia y WCAG 2.1 AA, textos modelo `es-AR` y propuestas para `ADR-007` y `ADR-008`.
- **Criterio de éxito de la PoC**: Cobertura completa de `RF-09`, `RF-15..18`, `RF-21..23`, `RF-26`, `RNF-13..15`, `RNF-18` y `DP-003`, `DP-005`, `DP-014`, `DP-015`, `DP-016` sin duplicar modos.
- **Evidencia adjunta / notas**:
  - **Wireframes y flujo**: Cajón único de `420px` en desktop y *bottom sheet* de 3 alturas (`22%` / `52%` / `88%`) en móvil `390px`, con pestañas de horizonte (`Ahora 0-24h`, `1-15 días`, `Escenarios hasta 4 meses`), resumen ciudadano inmediato y acordeón único *"Ver detalle técnico, causas y métricas"* (`uPlot`, causalidad del grafo, fuentes/pesos, métricas `MAE`/`RMSE`/`NSE`/`KGE`/`p10-p90`/`Brier`/`IoU` y exportación `DP-013`).
  - **Paletas accesibles verificadas (Okabe-Ito + Paul Tol, contraste WCAG 2.1 AA)**:
    - *Riesgo*: Normal `#009E73` (`5.29:1` con `#0F172A`), Vigilancia `#E69F00` (`8.03:1`), Alerta `#D55E00` (`4.67:1`), Evacuación/Crítico `#882255` (`8.75:1` con `#FFFFFF`), cada uno con icono y trama redundante.
    - *Bandas de incertidumbre*: `p10` (`#0072B2` 65% + borde sólido `#003354`), `p50` (`#0072B2` 40% / línea `5.20:1`), `p90` (`#56B4E9` 22% + borde discontinuo `#004C78`).
    - *Confianza y calibración SAR*: Alta (`#0072B2`/`#FFFFFF`, `5.20:1`), Media (`#E69F00`/`#0F172A`, `8.03:1`), Baja (`#475569`/`#FFFFFF`, `7.39:1`), Sin calibración SAR (`#F1F5F9` con borde discontinuo `#475569` y trama punteada).
  - **Textos modelo `es-AR`**: Redactados para aviso oficial persistente (`RF-26`), divergencia de fuentes (`RF-09`), caída de sensor primario (`RNF-08`), zona sin calibración SAR (`DP-015`) y límite físico estacional (`RNF-11/12`).

## 7. Hallazgos y Recomendación

- **Alternativa recomendada**: **Alternativa A — Mapa Progresivo + Cajón Único Dirigido por Horizontes + Acordeón Técnico**.
- **Justificación**: Preserva la vista única sin modo analista separado (`DP-014`), separa visualmente observación, pronóstico y escenario probabilístico (`RNF-11/12`), y entrega resumen ciudadano claro con acceso directo a métricas técnicas (`DP-016`) en escritorio y móvil (`RNF-14`).
- **Riesgos residuales y mitigación**:
  1. *Bottom sheet expandido tapa barra temporal en móvil*: ocultar barra temporal flotante al expandir al `88%` y fijar aviso oficial + búsqueda en zona superior.
  2. *Descuido del acordeón técnico*: usar chips interactivos con resumen (`Fuentes: 4/4 · Precisión ±14 cm · Ver detalle técnico ▾`).

## 8. Checklist de Cierre (DoD del Spike)

- [x] Al menos 3 alternativas evaluadas con wireframes/flujos reales.
- [x] Tabla ponderada completada.
- [x] Propuesta de cierre de `DP-*` `Pre-Gate` y especificaciones UX documentadas.
- [x] Borradores de `ADR-007` y `ADR-008` redactados: [ADR-007](../adrs/ADR-007-licencias-atribucion-privacidad-y-avisos.md) y [ADR-008](../adrs/ADR-008-ux-cartografica-vista-unica-y-decisiones-mvp.md).
- [x] Revisión y aprobación humana registrada antes de mover a `Hecho`.

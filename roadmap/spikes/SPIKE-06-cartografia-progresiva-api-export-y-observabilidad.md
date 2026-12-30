# SPIKE-06: Cartografía Progresiva, API, Exportación y Observabilidad

| Campo | Valor |
| --- | --- |
| **ID** | `SPIKE-06` |
| **Tarjeta Kanban** | `KB-006` |
| **Título** | Entrega cartográfica progresiva, frontend GIS, exportación trazable y observabilidad |
| **Time-box** | `2 días` |
| **Estado** | `Backlog` |
| **ADRs que desbloquea** | `ADR-006` |

---

## 1. Pregunta de Decisión

> ¿Qué pila de entrega de teselas, frontend cartográfico, gráficos de hidrogramas, exportación abierta y observabilidad garantiza navegación fluida en móvil y desktop sin servidores GIS pesados?

## 2. Requisitos Vinculados

- **Dominio (`RD`)**: `RD-03`, `RD-04`
- **Funcionales (`RF`)**: `RF-15` a `RF-18`, `RF-25`
- **No Funcionales (`RNF`)**: `RNF-01`, `RNF-14`, `RNF-15`, `RNF-16`, `RNF-17`
- **Decisiones Pendientes (`DP`)**: `DP-004`, `DP-005`, `DP-013`

## 3. Restricciones No Negociables

1. Evitar explícitamente GeoServer y Leaflet para capas densas/animadas (`RNF-01`, `RNF-03`).
2. Carga progresiva por nivel de zoom sobre una **vista única de mapa** (sin modo analista separado, `DP-014`) sin ejecutar cálculos pesados sobre el terreno durante la interacción (`RNF-01`).
3. Empaquetado en **contenedores (`ghcr.io` / `docker compose`)**, **rate-limiting y hardening de seguridad** para el despliegue público (`DP-004`), exportación trazable en **CSV + Parquet + GeoJSON + JSON de metadatos** (`DP-013`) y observabilidad estructurada (`RNF-16`, `RNF-17`).

## 4. Alternativas a Evaluar

### Alternativa A: `PMTiles` + `Martin` (Rust) + `MapLibre GL JS` + `SvelteKit` + `uPlot`
- **Descripción**: Candidato de referencia en [docs/STACK_EXPLORATORIO.md](../../docs/STACK_EXPLORATORIO.md). Capas estáticas en `PMTiles` servidas por rango HTTP, capas dinámicas vía `Martin`, mapa WebGL en `MapLibre GL JS`, UI ligera en `SvelteKit` y series temporales en `uPlot`.
- **Ventajas**: Consumo mínimo de RAM en servidor, animación fluida en GPU, bundle pequeño para dispositivos móviles.
- **Desventajas / Riesgos**: Requiere coordinar el build de `PMTiles` con el servidor de tiles dinámicas `Martin`.

### Alternativa B: `MapLibre GL JS` + `React / Next.js` + `TiTiler / pg_tileserv`
- **Descripción**: Stack React con SSR/Next.js y servidores de teselas Python/Go sobre PostGIS y COG.
- **Ventajas**: Gran ecosistema de componentes React y fácil contratación/contribución en frontend general.
- **Desventajas / Riesgos**: Mayor peso de bundle JS en móvil y mayor huella de memoria frente a `SvelteKit + uPlot + PMTiles`.

### Alternativa C: `Astro + Islas Svelte` + `PMTiles` Estático Puro + API FastAPI Mínima (GeoJSON/FlatGeobuf acotado)
- **Descripción**: Eliminar incluso el servidor de tiles dinámicas en v1.0 sirviendo capas base en `PMTiles` y puntos de estaciones/alertas en JSON/FlatGeobuf compacto desde la API.
- **Ventajas**: Simplicidad extrema de despliegue (un solo backend API + archivos estáticos).
- **Desventajas / Riesgos**: Puede perder fluidez si la cantidad de estaciones o polígonos dinámicos crece significativamente en regiones extensas.

## 5. Criterios Ponderados de Evaluación

| Criterio | Peso (%) | Cómo se mide | Alt. A | Alt. B | Alt. C |
| --- | ---: | --- | ---: | ---: | ---: |
| Calidad y Trazabilidad de Datos | 25% | Soporte de metadatos de linaje y exportación abierta | - | - | - |
| Austeridad Operativa y Velocidad | 25% | RAM de tile server, tamaño de bundle móvil y FPS | - | - | - |
| Rigor Científico / Anti-Fuga | 20% | Fidelidad visual de bandas cuantílicas en gráficos | - | - | - |
| Extensibilidad y Portabilidad OSS | 15% | Facilidad de self-hosting (`Docker Compose`) e i18n | - | - | - |
| Simplicidad (1 Dev + Agentes) | 15% | Complejidad de build, tipado TS y pruebas E2E | - | - | - |
| **Total Ponderado** | **100%** | | **0.0** | **0.0** | **0.0** |

## 6. Prueba de Concepto (PoC) Mínima Verificable

- **Alcance de la PoC**: Renderizar en un prototipo `MapLibre GL JS` una capa `PMTiles` de polígonos de inundación con slider de nivel + un hidrograma con bandas de incertidumbre en `uPlot`, midiendo peso transferido inicial y fluidez bajo throttling móvil (`Slow 4G`).
- **Criterio de éxito de la PoC**: Interacción fluida (`>= 30–60 FPS` en pan/slider), primer renderizado ligero en móvil y trazabilidad completa en exportación de prueba.
- **Evidencia adjunta / notas**: `<Pendiente de ejecución>`

## 7. Hallazgos y Recomendación

- **Alternativa recomendada**: `<Pendiente>`
- **Justificación**: `<Pendiente>`
- **Riesgos residuales y mitigación**: `<Pendiente>`

## 8. Checklist de Cierre (DoD del Spike)

- [ ] Al menos 3 alternativas evaluadas con evidencia o mediciones reales.
- [ ] Tabla ponderada completada.
- [ ] PoC mínima ejecutada y resultados registrados.
- [ ] Borrador de `ADR-006` redactado usando la [plantilla de ADR](../plantillas/plantilla-adr.md).
- [ ] Revisión y aprobación humana registrada antes de mover a `Hecho`.

# PAMPI

**Plataforma Abierta de Monitoreo y Predicción de Inundaciones**

PAMPI es una plataforma de código abierto, orientada a los datos (*Data-Centric*), destinada al monitoreo hidrológico casi en tiempo real y a la predicción localizada bajo demanda de crecidas fluviales e inundaciones.

> **Estado actual**: `Fase 0 (Descubrimiento y Spikes)`. **Gate Arquitectónico activo**: aún no hay stack definitivo aprobado ni código de producción (ver hipótesis exploratoria en [docs/STACK_EXPLORATORIO.md](docs/STACK_EXPLORATORIO.md)).

---

## Visión y Estrategia

La solución unifica fuentes heterogéneas y gratuitas (sensores terrestres, satélites, alertas meteorológicas, pronósticos globales y topografía) para construir una visión auditada del estado de las cuencas.

En lugar de simular hidráulicamente territorios extensos de forma continua, PAMPI adopta una estrategia de **inteligencia hidrológica focalizada**: todo cálculo determinista, topológico y físico se resuelve de manera mecánica y previa, reservando los modelos predictivos exclusivamente para la inferencia acotada bajo demanda sobre la unidad hidrológica solicitada.

---

## Horizontes Temporales y Límites Explícitos

| Horizonte | Ventana Temporal | Naturaleza del Resultado | Propósito para el Usuario |
| --- | --- | --- | --- |
| **Estado Actual (*Near Real-Time*)** | 0 a 24 horas | Observacional y fusionado | Conocer niveles actuales de ríos, lluvias recientes, alertas vigentes y grado de concordancia entre fuentes. |
| **Avance de Crecida (Corto Plazo)** | 1 a 15 días | Predictivo con bandas de incertidumbre | Visualizar día a día cómo se desplaza una onda de crecida hacia la localidad y qué sectores del terreno podrían cubrirse de agua. |
| **Panorama y Escenarios (Mediano / Largo Plazo)** | Semanas a 4 meses | Probabilístico y simulativo | Evaluar la probabilidad de superar umbrales de alerta o evacuación y explorar escenarios condicionales según tendencias estacionales. |

### Límites Explícitos
- La plataforma **no** realiza predicciones deterministas de tormentas puntuales ni de anegamiento calle por calle con meses de anticipación.
- La plataforma **no** reemplaza a los organismos oficiales de protección civil, defensa civil ni alertas gubernamentales de evacuación.

---

## Arquitectura Conceptual (5 Pilares)

```mermaid
flowchart LR
    I["1. Ingesta Contractual\n(Adaptadores Plug-and-Play)"]
    M["2. Arquitectura Medallón\n(Bronce → Plata → Oro)"]
    G["3. Grafo Hidrológico\ny Motor Mecánico"]
    P["4. Predicción Bajo Demanda\n(Etapa 1D + Mapeo 2D + Caché)"]
    A["5. Auditoría Continua\ny Backtesting"]

    I --> M --> G --> P --> A
    A -. "Ajuste de pesos\ny métricas públicas" .-> M
```

---

## Navegación del Repositorio

| Documento | Propósito |
| --- | --- |
| [docs/PROPUESTA_PROYECTO_PAMPI.md](docs/PROPUESTA_PROYECTO_PAMPI.md) | Especificación fundacional inmutable (visión, arquitectura, `RD-*`, `RF-*`, `RNF-*`, `CE-*`) |
| [docs/FUENTES_DE_DATOS.md](docs/FUENTES_DE_DATOS.md) | Catálogo exploratorio vivo de fuentes locales, globales y APIs GIS |
| [docs/STACK_EXPLORATORIO.md](docs/STACK_EXPLORATORIO.md) | Análisis exploratorio inicial de stack técnico (candidato a validar en Spikes) |
| [AGENTS.md](AGENTS.md) | Reglas globales, límites WIP, enrutamiento de especialistas y guardrails |
| [.agents/README.md](.agents/README.md) | Manual del equipo local de 8 especialistas y contrato de delegación |
| [roadmap/README.md](roadmap/README.md) | Mapa de fases (`Fase 0`..`Fase 6`), Gates e índice del roadmap |
| [roadmap/tablero-kanban.md](roadmap/tablero-kanban.md) | Tablero Kanban vivo (`KB-001`..`KB-042`) |
| [roadmap/decisiones-pendientes.md](roadmap/decisiones-pendientes.md) | Registro de decisiones abiertas (`DP-001`..`DP-016`) |

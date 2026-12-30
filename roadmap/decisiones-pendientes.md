# Registro de Decisiones Pendientes (`DP-001` a `DP-016`)

Seguimiento operativo de las definiciones de diseño, hidrología y producto. Las decisiones marcadas como **`Pre-Gate Arquitectónico`** deben quedar cerradas en `Fase 0` (`SPIKE-01..07`) antes de iniciar código de producción en `Fase 1`.

| ID | Pregunta de Diseño / Producto | Decisión / Criterio | Impacto en Spikes / Fases | Límite de cierre | Estado |
| --- | --- | --- | --- | --- | --- |
| **DP-001** | ¿Cuál será la cuenca piloto inicial para validar v1.0? | Cuenca del Plata — Confluencia Paraguay–Paraná (**Resistencia / La Leonesa / Las Palmas / Departamento Bermejo, Chaco**). | `SPIKE-02`, `SPIKE-03`, `SPIKE-04`, `SPIKE-07`, `Fase 1..5` | `Pre-Gate Arquitectónico` | `Cerrada (v1.0)` |
| **DP-002** | ¿Cuál es el conjunto mínimo de fuentes de línea base en v1.0? | Multi-fuente completa: **INA SIyAH + Prefectura Naval (PNA) + SMN (SAT/Datos Abiertos) + Open-Meteo Flood (GloFAS) + NASA GPM/CHIRPS + Copernicus DEM/Sentinel-1**. | `SPIKE-02`, `Fase 1` (`KB-013`) | `Pre-Gate Arquitectónico` | `Cerrada (v1.0)` |
| **DP-003** | ¿Qué licencia open-source usará PAMPI y cómo se compatibilizan fuentes externas? | **Apache-2.0** (código) + **CC-BY-4.0** (datos derivados), permitiendo fuentes no comerciales en v1.0 con diseño modular reemplazable (ej. Open-Meteo → GloFAS directo). | `SPIKE-02`, `KB-009`, `Fase 1` | `Pre-Gate Arquitectónico` | `Cerrada (v1.0)` |
| **DP-004** | ¿Cuál es el perfil de infraestructura y despliegue objetivo para v1.0? | Arquitectura **100% en contenedores** (`ghcr.io`), local vía **Docker Compose** (`Caddy` + `MinIO` + `Valkey` + `Dagster` + `API/Web`) y público austero (**Cloudflare Pages + R2 + Azure Container Apps *scale-to-zero* + Jobs efímeros Dagster**). | `SPIKE-01`, `SPIKE-06`, `Fase 1`, `Fase 3` | `Pre-Gate Arquitectónico` | `Cerrada (v1.0)` |
| **DP-005** | ¿Qué idiomas y sistemas de unidades estarán activos en v1.0 vs. `Fase 6`? | **Español (`es-AR`) + sistema métrico (`m`, `m³/s`, `mm`)** activo en v1.0, con arquitectura i18n lista para `EN`/`PT` en `Fase 6`. | `SPIKE-07`, `Fase 3`, `Fase 6` (`KB-041`) | `Pre-Fase 3` | `Cerrada (v1.0)` |
| **DP-006** | ¿Qué paso vertical discreto tendrá el catálogo topográfico 2D de inundación? | Incrementos verticales discretos cada **25 cm**. | `SPIKE-04`, `Fase 2` (`KB-021`) | `Pre-Gate Arquitectónico` | `Cerrada (v1.0)` |
| **DP-007** | ¿Qué sistema de referencia espacial y datum vertical unificado usarán Plata y Oro? | **`EPSG:4326` (WGS84)** para intercambio/API + proyección métrica local (**POSGAR 2007 / UTM 21S**) para cálculos + **EGM2008 / IGN** con tabla de equivalencia de ceros de puerto. | `SPIKE-01`, `SPIKE-04`, `Fase 1`, `Fase 2` | `Pre-Gate Arquitectónico` | `Cerrada (v1.0)` |
| **DP-008** | ¿Qué fórmula inicial regirá los pesos dinámicos de consenso y el índice de confianza? | **Media ponderada dinámica** (sensor terrestre validado > satélite > modelo global, penalizando latencia/error histórico) + puntaje `0–100%` mapeado a **`Alta` / `Media` / `Baja`**. | `SPIKE-02`, `Fase 1` (`KB-015`) | `Pre-Fase 1` | `Cerrada (v1.0)` |
| **DP-009** | ¿Qué política de TTL e invalidación usará el caché por unidad hidrológica? | Invalidación por cambio relevante en **Capa Oro** + TTL de seguridad (**3–6 h** corto plazo, **7 días** mediano/largo), con adaptador intercambiable **Valkey** (producción) / **SQLite-DiskCache** (local simple). | `SPIKE-05`, `Fase 4` (`KB-028`) | `Pre-Fase 4` | `Cerrada (v1.0)` |
| **DP-010** | ¿Qué modelos iniciales (y líneas base simples) entrarán en v1.0 para corto y mediano/largo plazo? | Investigar **literatura científica probada** en hidrología operativa y ML hidrológico durante `SPIKE-05` antes de proponer opciones al propietario (sin reinventar la rueda). | `SPIKE-05`, `Fase 4` (`KB-029`, `KB-030`) | `Pre-Gate Arquitectónico` | `Abierta (revisión literatura en SPIKE-05)` |
| **DP-011** | ¿Cómo se representará operativamente el efecto remanso aguas abajo en el grafo y la explicabilidad? | **Nodos explícitos de confluencia/estación aguas abajo** en el Grafo Hidrológico (nivel y pendiente hidráulica aguas abajo como features en el modelo 1D + factor propio en explicabilidad). | `SPIKE-03`, `Fase 2` (`KB-017`), `Fase 4` (`KB-032`) | `Pre-Fase 2` | `Cerrada (v1.0)` |
| **DP-012** | ¿Qué ventana de retención y compactación se aplicará en Bronce y Plata? | **Bronce histórico completo comprimido** (`Parquet/Zstd` particionado por fuente/mes) para reprocesar toda la historia + **Plata compactada mensual**. | `SPIKE-01`, `Fase 1` (`KB-012`) | `Pre-Fase 1` | `Cerrada (v1.0)` |
| **DP-013** | ¿Qué formatos abiertos soportará la exportación trazable en v1.0? | **CSV + Parquet** (series/indicadores) + **GeoJSON** (polígonos) + archivo **JSON** de metadatos/linaje/atribución en paquete descargable. | `SPIKE-06`, `Fase 5` (`KB-035`) | `Pre-Fase 5` | `Cerrada (v1.0)` |
| **DP-014** | ¿Qué estructura visual, paletas accesibles y convenciones regirán la interfaz? | **Vista única de mapa** (sin modo analista separado; cualquier usuario navega, hace zoom y predice), revelación progresiva de detalles técnicos, paletas aptas para daltonismo (`Okabe-Ito` / `Viridis`–`Cividis`) y aviso oficial persistente. | `SPIKE-07`, `Fase 3` (`KB-024`) | `Pre-Fase 3` | `Cerrada (v1.0)` |
| **DP-015** | ¿Cómo se calibrará el catálogo 2D en tramos con defensas urbanas o escasa evidencia SAR histórica? | **HAND calibrado con manchas históricas SAR** (`Sentinel-1` / `SAOCOM` / `DFO`) + **máscaras OSM/manuales de defensas conocidas** (ej. defensas del Gran Resistencia) + etiqueta visible donde falte calibración satelital. | `SPIKE-04`, `Fase 2` (`KB-021`) | `Pre-Fase 2` | `Cerrada (v1.0)` |
| **DP-016** | ¿Qué métricas públicas de backtesting se mostrarán? | Dos niveles de lectura dentro de la vista única: **resumen simple** (precisión reciente y margen típico en cm) + **detalle técnico expandible** (`MAE`/`RMSE`, `NSE`/`KGE`, cobertura `p10–p90`, `Brier Score` e `IoU` espacial). | `SPIKE-07`, `Fase 5` (`KB-034`) | `Pre-Fase 5` | `Cerrada (v1.0)` |

---

## Registro de Decisiones Cerradas (2026-12-30)

Aprobación HITL registrada en las 3 rondas de definición inicial de PAMPI:

### Decisiones Cerradas (`v1.0`)
- **DP-001 (Cuenca piloto)**: Confluencia Paraguay–Paraná en **Resistencia / La Leonesa / Las Palmas / Departamento Bermejo (Chaco)**, por máxima disponibilidad multi-fuente (`INA + SMN + PNA + SAOCOM/Sentinel-1`) y dinámica real de remanso.
- **DP-002 (Fuentes línea base)**: Conjunto multi-fuente completo (`INA SIyAH`, `PNA`, `SMN SAT/Abiertos`, `Open-Meteo Flood / GloFAS`, `NASA GPM/CHIRPS`, `Copernicus DEM/Sentinel-1`).
- **DP-003 (Licencias)**: **Apache-2.0** para código y **CC-BY-4.0** para datos derivados, habilitando fuentes no comerciales en v1.0 mediante conectores desacoplados y reemplazables.
- **DP-005 (Idioma y unidades)**: Español (`es-AR`) y sistema métrico (`m`, `m³/s`, `mm`) activos en v1.0, con base i18n lista para `EN`/`PT` en `Fase 6`.
- **DP-006 (Paso vertical 2D)**: Incrementos discretos cada **25 cm** para mayor resolución en llanura chaqueña.
- **DP-007 (SRS y datum vertical)**: `EPSG:4326` para intercambio/API, `POSGAR 2007 / UTM 21S` para cálculos métricos, y `EGM2008 / IGN` con tabla de equivalencia para ceros locales de puerto.
- **DP-008 (Consenso y confianza)**: Media ponderada dinámica (sensor terrestre validado > satélite > modelo global, con penalización por latencia/error histórico) y puntaje `0–100%` mapeado a `Alta` / `Media` / `Baja`.
- **DP-009 (Caché por unidad hidrológica)**: Invalidación por actualización relevante en Capa Oro + TTL de seguridad (`3–6 h` corto plazo, `7 d` mediano/largo), con interfaz intercambiable **Valkey** (producción) / **SQLite-DiskCache** (local).
- **DP-011 (Remanso aguas abajo)**: Nodos explícitos de confluencia y estaciones aguas abajo en el Grafo Hidrológico (altura y pendiente hidráulica aguas abajo como variables del modelo 1D y factor propio en explicabilidad).
- **DP-012 (Retención Bronce/Plata)**: Bronce histórico completo comprimido (`Parquet/Zstd` particionado por fuente/mes) para reprocesamiento total + Plata compactada mensualmente.
- **DP-013 (Exportación trazable)**: `CSV + Parquet` (series/indicadores), `GeoJSON` (polígonos) y `JSON` de metadatos/linaje/atribución en paquete descargable.
- **DP-014 (UX de vista única)**: **Una sola vista de mapa** (sin modo analista separado ni conmutador de modos) donde cualquier usuario navega, hace zoom sobre su ciudad y ejecuta predicciones, con revelación progresiva de detalles técnicos, paletas accesibles (`Okabe-Ito` / `Viridis`–`Cividis`) y aviso oficial persistente.
- **DP-015 (Calibración 2D y defensas)**: HAND calibrado con manchas históricas SAR (`Sentinel-1`/`SAOCOM`/`DFO`) + máscaras OSM/manuales de defensas conocidas (ej. Gran Resistencia) + aviso visible en zonas sin calibración satelital.
- **DP-016 (Métricas públicas)**: Resumen simple por defecto (precisión reciente y margen típico en cm) + detalle técnico expandible (`MAE`/`RMSE`, `NSE`/`KGE`, cobertura `p10–p90`, `Brier Score` e `IoU` espacial).

- **DP-004 (Contenedores, GHCR y Azure for Students — `Cerrada v1.0`)**: Empaquetado 100% en contenedores Docker publicados en `ghcr.io`. Local vía `docker compose` (`Caddy` + `MinIO` + `Valkey` + `Dagster` + `pampi-api` + `pampi-web`); despliegue público austero (`~$0–$5/mes`) en **Cloudflare Pages** (SPA) + **Cloudflare R2** (`PMTiles`/`GeoParquet`/`COG`, egress `$0`) + **Azure Container Apps (Consumption)** con *scale-to-zero* + Jobs efímeros de **Dagster**.

### Decisiones con Mandato de Investigación en Spikes (`Fase 0`)
- **DP-010 (Modelos 1D corto y mediano/largo plazo)**: En `SPIKE-05` se realizará primero una **revisión de literatura científica probada** (hidrología operativa y ML hidrológico validado) para proponer opciones al propietario sin reinventar la rueda.

### Definiciones Transversales de `Fase 0`
- **Criterio rector de validación del stack**: Filosofía **KEEP IT SIMPLE**, priorizando velocidad y ligereza, **sin negociar calidad** (*la calidad no se negocia*).
- **Orquestación (`SPIKE-02`)**: **Dagster desde el día 1** (activos Medallón, linaje nativo y backfills), validando su huella dentro de la arquitectura en contenedores.

---

## Criterio de Actualización

Cuando se cierre `DP-004` (`SPIKE-01`) o `DP-010` (`SPIKE-05`):
1. Actualizar la columna **Estado** a `Cerrada (v1.0)`.
2. Documentar en esta sección la decisión final aprobada por el propietario humano y su justificación.
3. Desbloquear cualquier tarjeta dependiente en [tablero-kanban.md](tablero-kanban.md).

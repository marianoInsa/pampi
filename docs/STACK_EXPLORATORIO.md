# Análisis Exploratorio de Stack Tecnológico — PAMPI

> **Documento exploratorio de referencia (NO definitivo).** Este análisis representa una investigación inicial orientada a maximizar velocidad, ligereza y calidad sin concesiones. **No constituye una decisión arquitectónica aprobada**: cada capa aquí propuesta se evaluará objetivamente frente a alternativas reales durante los Spikes de `Fase 0` ([roadmap/spikes/README.md](../roadmap/spikes/README.md)) antes de aprobar `ADR-001` a `ADR-006`.

Para maximizar **velocidad, ligereza y calidad sin concesiones**, el criterio central es elegir un **stack moderno con núcleos compilados (Rust/C++) orquestados desde Python y TypeScript**, apoyado en formatos *cloud-native* (archivos columnares y teselas estáticas) en lugar de clústeres pesados o servidores Java tradicionales. Esto permite correr toda la plataforma con un consumo mínimo de memoria, tiempos de respuesta en milisegundos y estándares estrictos de validación.

---

## 1. Mapa Completo del Stack Recomendado (Candidato Inicial)

| Capa de la Arquitectura | Tecnología Principal | Alternativa / Complemento | Por qué gana en velocidad, ligereza y calidad |
| --- | --- | --- | --- |
| **Almacenamiento Medallón** | **GeoParquet** + **COG / Zarr** sobre **Cloudflare R2** (o MinIO) | Almacenamiento S3 local para *self-hosting* | Archivos columnares comprimidos hasta 4–14x más livianos que formatos GIS clásicos y leídos por rango sin cargar todo en RAM. |
| **Motor de Limpieza y Fusión** | **DuckDB** (`spatial`, `httpfs`) + **Polars** | — | Motores vectorizados en C++/Rust dentro del mismo proceso: reemplazan clústeres pesados y procesan millones de registros espaciales en milisegundos. |
| **Contratos y Calidad de Datos** | **Pydantic v2** + **Pandera** | **Great Expectations** (solo si crece a gran escala) | Validación estricta de esquemas y reglas físicas en cada adaptador y capa; el núcleo de Pydantic v2 corre en Rust. |
| **Ingesta y Orquestación** | **Python 3.12+ (`uv`)** + **dlt** + **Dagster** | **Prefect** o *systemd/cron* (si se busca peso mínimo) | `dlt` simplifica conectores *plug-and-play* incrementales; Dagster modela directamente activos Medallón con linaje nativo. |
| **Grafo Hidrológico** | **rustworkx** (en memoria) | **PostgreSQL + PostGIS** (si crece la concurrencia relacional) | El grafo de ríos y estaciones ocupa pocos megabytes; `rustworkx` (Rust) resuelve recorridos aguas arriba y remansos en microsegundos. |
| **Geoprocesamiento Offline** | **WhiteboxTools** + **GDAL / Rasterio / Xarray** | **GRASS GIS** (procesos complejos) | WhiteboxTools (escrito en Rust) calcula el índice topográfico HAND y delimitaciones de cuenca a una fracción del tiempo de herramientas GIS clásicas. |
| **Motor Predictivo y Explicabilidad** | **LightGBM** + **ONNX Runtime** + **TreeSHAP** | **PyTorch** (solo entrenamiento offline) | Inferencia en milisegundos en CPU, soporte nativo para regresión cuantílica (bandas de incertidumbre) y explicación causal instantánea. |
| **Backend API y Caché** | **FastAPI** + **Valkey** (o Redis) | **DiskCache / SQLite** (despliegue en nodo único) | API asíncrona tipada que comparte contratos Pydantic con el pipeline; Valkey resuelve caché por unidad hidrológica en sub-milisegundos. |
| **Servidor de Mapas (*Tiles*)** | **PMTiles** + **Martin** (Rust) | Lectura directa de PMTiles desde el navegador | PMTiles elimina servidores de mapas para capas precalculadas vía HTTP Range Requests; Martin sirve capas dinámicas desde DuckDB/PostGIS con consumo ínfimo de RAM. |
| **Frontend Cartográfico** | **MapLibre GL JS** + **SvelteKit** + **uPlot** | **Astro + Svelte** o **Deck.gl** (capas de lluvia masivas) | Renderizado vectorial por GPU (WebGL), interfaz compilada sin sobrecarga de Virtual DOM y gráficos de series temporales a 60 FPS. |

---

## 2. Decisiones Técnicas Clave por Capa

### Capa de Datos Medallón: Lakehouse sin servidor

* **GeoParquet + DuckDB Spatial:** En lugar de montar una base de datos gigante para todo el historial, las capas Bronce, Plata y Oro viven como archivos Parquet/GeoParquet particionados por fuente y fecha. DuckDB consulta esos archivos directamente con SQL espacial equivalente a PostGIS (`ST_Intersects`, `ST_Transform`, etc.) sin necesidad de levantar un servidor de base de datos pesado.
* **Polars sobre Pandas:** Para el cálculo de indicadores mecánicos (lluvias acumuladas en ventanas de 24 h / 72 h / 30 días, desfases temporales *lags* y fusión ponderada multi-fuente), Polars ejecuta planes perezosos (*lazy evaluation*) en paralelo aprovechando todos los núcleos de la CPU con una fracción de la RAM.
* **Zarr / COG (Cloud-Optimized GeoTIFF):** Para las matrices satelitales de lluvia (IMERG/CHIRPS) y pronósticos grillados (GloFAS en NetCDF), convertir las salidas limpias a Zarr o COG permite recortar únicamente los píxeles de una subcuenca sin descargar ni leer el archivo completo.

### Ingesta Extensible y Calidad No Negociable

* **Contratos Declarativos con Pydantic v2 + Pandera:** Cada adaptador nuevo (INA, SMN, Open-Meteo, APA provincial) debe emitir un objeto que cumpla un contrato estricto de Pydantic. Antes de promover datos de Bronce a Plata, **Pandera** valida de forma declarativa los límites físicos (por ejemplo, que el nivel del río no salte 4 metros en una hora ni tenga timestamps futuros). Si un dato falla, se etiqueta con su bandera de calidad o va a cuarentena sin romper el flujo.
* **Orquestación Data-Centric con Dagster:** A diferencia de orquestadores pensados solo para tareas ciegas, Dagster trabaja sobre **activos de datos** (*Software-Defined Assets*), lo que da linaje automático desde cada archivo Bronce hasta cada tabla Oro, alertas ante fallos de conectores y capacidad de reprocesar fechas históricas puntuales con un clic.

### Motor Mecánico: Grafo y Topografía

* **Grafo Hidrológico en `rustworkx`:** Construido a partir de redes hidrográficas abiertas como **HydroSHEDS** o **MERIT Hydro**, el grafo se serializa en Capa Oro y se carga en memoria en el backend. Cuando un usuario consulta una localidad, el sistema ubica su subcuenca, recorre los nodos aguas arriba, su drenaje local y su confluencia aguas abajo en microsegundos, con cero latencia de base de datos.
* **Catálogo de Inundaciones con WhiteboxTools + Tippecanoe:** El cálculo de elevación relativa al cauce (HAND) sobre modelos digitales de elevación (como Copernicus DEM 30m) se hace una sola vez de forma offline con **WhiteboxTools**. Los polígonos resultantes por cada incremento de altura (cada 25–50 cm) se compilan con **Tippecanoe** en archivos **PMTiles** ultra livianos y simplificados automáticamente por nivel de zoom.

### Motor Predictivo Bajo Demanda (Cero GPU en Producción)

* **LightGBM con Regresión Cuantílica:** Para corto plazo, entrenar un único modelo global consciente de atributos físicos de la cuenca con LightGBM (objetivo *quantile* para percentiles 10, 50 y 90) da predicciones con bandas de incertidumbre en pocos milisegundos sobre CPU común.
* **ONNX Runtime (si se suma Deep Learning):** Si en una fase avanzada se entrena un modelo temporal neuronal en **PyTorch** (por ejemplo, una arquitectura LSTM o TiDE multi-cuenca), se exporta a **ONNX**. En producción el backend solo importa `onnxruntime` (liviano y rápido), evitando cargar gigabytes de dependencias de PyTorch en el servidor.
* **TreeSHAP para Explicabilidad:** Al correr sobre árboles de decisión, `TreeSHAP` calcula en milisegundos el peso exacto de cada variable en la predicción actual, alimentando directamente el panel explicativo (lluvia local vs. crecida aguas arriba vs. remanso).

### Visualización Cartográfica y Entrega al Cliente

* **Arquitectura sin cuellos de botella con PMTiles + Martin:**
  * Las capas precalculadas (cuencas, red de ríos, catálogo de manchas de inundación) se sirven como archivos **PMTiles** directamente desde un bucket S3/R2 con CDN: el navegador pide solo los fragmentos de bytes del área visible mediante *HTTP Range Requests*, sin pasar por ningún servidor de mapas.
  * Para capas dinámicas que cambian constantemente (estaciones activas, alertas en vivo o capas filtradas por consulta), **Martin** (escrito en Rust) genera teselas vectoriales al vuelo con latencias mínimas y una huella de memoria muy baja.
* **MapLibre GL JS + SvelteKit + uPlot:** MapLibre renderiza miles de polígonos y actualiza colores de inundación según el *time-slider* directamente en la GPU del cliente sin recargar geometrías. SvelteKit garantiza un frontend rápido y liviano, y **uPlot** dibuja hidrogramas con bandas de incertidumbre sin penalizar el rendimiento en celulares.

---

## 3. Estándares de Ingeniería (Donde se asegura la Calidad)

Para que un proyecto open source mantenga calidad profesional desde el día uno:

* **Entorno y Tipado Estricto:** **`uv`** para gestión determinista y veloz de paquetes Python, **`Ruff`** para linting/formato instantáneo y **`Pyright`** (o `Mypy` en modo estricto) + **TypeScript estricto** en frontend.
* **Pruebas de Integridad Hidrológica:** **`Pytest`** combinado con **`Hypothesis`** (*property-based testing*) para someter a los algoritmos de limpieza, fusión y recorrido del grafo a miles de casos extremos sintéticos (sensores caídos, saltos negativos, desincronización de husos horarios).
* **Validación Científica Automatizada:** **`MLflow`** (en modo ligero sobre SQLite/archivos locales) o tablas dedicadas en DuckDB para registrar versiones de modelos y ejecutar *backtesting* temporal estricto (asegurando cero fuga de datos futuros).
* **Observabilidad y Portabilidad:** **`structlog`** + **`OpenTelemetry`** para trazabilidad de conectores e inferencias, todo empaquetado con **Docker Compose** (imágenes *multi-stage* minimalistas) y validado en cada *Pull Request* con **GitHub Actions** para que cualquier colaborador externo pueda sumar un adaptador con garantías automáticas.

---

## 4. Qué Evitar Explícitamente (Anti-patrones para este proyecto)

Para proteger la velocidad y la ligereza, conviene descartar desde el inicio varias herramientas clásicas que suelen sobredimensionar estos sistemas:

* **Evitar Apache Spark y Apache Airflow:** Consumen gigabytes de RAM en reposo y agregan complejidad operativa innecesaria cuando DuckDB + Polars + Dagster resuelven el volumen de datos hídricos de toda una región en una sola máquina.
* **Evitar GeoServer:** Basado en Java y pesado en memoria; para un visor moderno de alto rendimiento, **PMTiles + Martin** lo superan ampliamente en velocidad y simplicidad de despliegue.
* **Evitar Leaflet para capas densas y animadas:** Renderiza sobre DOM/SVG o Canvas básico y se vuelve lento al animar polígonos detallados de inundación; **MapLibre GL JS** sobre WebGL es muy superior.
* **Evitar Pandas para los pipelines de transformación:** Alto consumo de memoria y ejecución monohilo; reservarlo solo si alguna librería científica puntual lo exige como entrada, usando Polars/DuckDB en todo el núcleo.

---

## 5. Mapeo de Validación en Spikes (`Fase 0`)

| Bloque del Stack Exploratorio | Spike de Validación | ADR Destino |
| --- | --- | --- |
| GeoParquet, COG/Zarr, DuckDB Spatial, Polars, S3/R2/MinIO | [SPIKE-01](../roadmap/spikes/SPIKE-01-arquitectura-medallon-storage-y-austeridad.md) | `ADR-001` |
| Python (`uv`), Pydantic v2, Pandera, dlt, Dagster | [SPIKE-02](../roadmap/spikes/SPIKE-02-contratos-ingesta-fuentes-y-fusion-consenso.md) | `ADR-002` |
| `rustworkx`, HydroSHEDS/MERIT Hydro, modelado de remanso | [SPIKE-03](../roadmap/spikes/SPIKE-03-grafo-hidrologico-remanso-y-motor-mecanico.md) | `ADR-003` |
| WhiteboxTools (HAND), Copernicus DEM 30m, Tippecanoe, calibración SAR | [SPIKE-04](../roadmap/spikes/SPIKE-04-catalogo-topografico-2d-y-calibracion-radar.md) | `ADR-004` |
| LightGBM cuantílico, TreeSHAP, ONNX Runtime, FastAPI, Valkey/DiskCache | [SPIKE-05](../roadmap/spikes/SPIKE-05-prediccion-bajo-demanda-cache-y-anti-fuga.md) | `ADR-005` |
| PMTiles, Martin, MapLibre GL JS, SvelteKit, uPlot, observabilidad | [SPIKE-06](../roadmap/spikes/SPIKE-06-cartografia-progresiva-api-export-y-observabilidad.md) | `ADR-006` |

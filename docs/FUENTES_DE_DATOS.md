# Fuentes de Datos — PAMPI

> **Catálogo exploratorio vivo.** La siguiente es una lista inicial exploratoria; no representa el conjunto final de fuentes a utilizar. El proyecto está abierto a investigar, encontrar, validar y agregar nuevas fuentes si se comprueba que aportan valor para su objetivo.

Para recopilar datos sobre lluvias, crecidas de ríos y zonas con peligro de inundación, conviene combinar **fuentes oficiales locales** (que tienen sensores directos en los ríos) con **plataformas globales satelitales y modelos de IA** (ideales para pronósticos y descarga masiva de datos).

---

## 1. Fuentes específicas para Argentina

* **INA – Sistema de Información y Alerta Hidrológico (SIyAH):** Es la referencia principal para crecidas en la Cuenca del Plata (ríos Paraná, Paraguay, Uruguay e Iguazú). Ofrece reportes diarios, pronósticos a corto plazo, mapas interactivos (vía GeoServer) y **Web APIs** abiertas para consultar series temporales de niveles hidrométricos.
* **SNIH (Sistema Nacional de Información Hídrica):** Centraliza la red de estaciones hidrométricas y meteorológicas de todo el país. Permite consultar y descargar series históricas y en tiempo real de alturas de ríos, caudales y precipitaciones.
* **Prefectura Naval Argentina (Alturas de Ríos):** Publica un registro diario actualizado con la altura actual de los ríos en cada puerto, indicando si están en estado normal, de **alerta** o de **evacuación**.
* **SMN (Servicio Meteorológico Nacional) – Datos Abiertos y SINARAME:** Provee el Sistema de Alerta Temprana (SAT) por tormentas y lluvias intensas, imágenes de la red nacional de radares meteorológicos (SINARAME) y un repositorio de datos abiertos para descarga directa.
* **CONAE (Comisión Nacional de Actividades Espaciales):** A través de su portal de Emergencias, publica mapas de áreas afectadas por inundaciones generados con imágenes satelitales (incluyendo radar SAOCOM, que atraviesa nubes).
* **Visores provinciales de riesgo hídrico:** Varias provincias y áreas metropolitanas cuentan con mapas interactivos locales de zonas inundables por lluvia o crecida (por ejemplo, el mapa de riesgo hídrico del Área Metropolitana del Gran Resistencia o los sistemas de la AIC en la Patagonia).

---

## 2. Plataformas globales (Crecidas, lluvias y mapeo)

* **Google Flood Hub:** Plataforma gratuita con cobertura en Argentina que utiliza modelos de IA para predecir crecidas fluviales con hasta **7 días de anticipación** (y alertas de inundaciones repentinas urbanas con 24 horas). Muestra gráficos de evolución del nivel del río y el mapa exacto de las zonas con riesgo de desborde.
* **GloFAS (Global Flood Awareness System – Copernicus / ECMWF):** Sistema europeo de pronóstico hidrológico global. Permite visualizar probabilidades de crecidas con hasta 15 días de anticipación, consultar **mapas estáticos de peligro de inundación** (por períodos de retorno de 10, 50 o 100 años), conectar capas vía **WMS** y descargar datos en formato **NetCDF**.
* **NASA GPM / IMERG (vía NASA Giovanni):** La mejor fuente gratuita para recopilar datos satelitales globales de precipitación casi en tiempo real e históricos.
* **CHIRPS (Climate Hazards Group):** Dataset global de libre uso que combina imágenes satelitales con estaciones terrestres para ofrecer datos históricos de lluvia de alta resolución (~5 km), muy utilizado para analizar tendencias de precipitaciones.
* **DFO (Dartmouth Flood Observatory):** Mantiene un archivo histórico global de inundaciones y mapas diarios en tiempo casi real basados en satélites MODIS y Sentinel-1, con descarga en formatos **GeoTIFF** y vectoriales.

---

## 3. Opciones para recopilar datos por código (APIs y GIS)

Si el objetivo es automatizar la recolección de datos o integrarlos en un proyecto:

| Herramienta | Qué ofrece | Formato / Acceso |
| --- | --- | --- |
| **Open-Meteo Flood API** | Caudal de ríos ($m^3/s$) histórico y pronosticado (basado en GloFAS) por latitud/longitud. | JSON vía REST API (gratis, sin API key para uso no comercial). |
| **INA SIyAH API** | Niveles hidrométricos, alertas y pronósticos de la Cuenca del Plata. | REST API y servicios WMS/WFS (GeoServer). |
| **Google Earth Engine** | Cruce de imágenes radar (Sentinel-1), lluvias (CHIRPS/GPM) y modelos de elevación (DEM) para mapear zonas inundables. | Python / JavaScript (gratis para investigación y uso no comercial). |
| **Copernicus Data Space** | Descarga directa de imágenes satelitales Sentinel-1 (radar) y Sentinel-2 para detectar espejos de agua. | API / Descarga directa gratuita. |

---

## 4. Plantilla de Evaluación y Registro de Nuevas Fuentes

> Completar y mantener actualizada a partir de [SPIKE-02](../roadmap/spikes/SPIKE-02-contratos-ingesta-fuentes-y-fusion-consenso.md) y [DP-002](../roadmap/decisiones-pendientes.md).

| Fuente | Tipo / Entidad Canónica | Cobertura | Cadencia | Acceso / Formato | Licencia y Atribución | Estado de Validación |
| --- | --- | --- | --- | --- | --- | --- |
| `INA SIyAH` | Medición puntual / Pronóstico externo | Cuenca del Plata | Media | REST API / WMS-WFS | *Por verificar en SPIKE-02* | `Exploratoria` |
| `Open-Meteo Flood API` | Pronóstico externo | Global (grilla GloFAS) | Baja | JSON REST | *Por verificar (uso no comercial)* | `Exploratoria` |
| `SMN Datos Abiertos / SAT` | Alerta institucional / Campo espacial | Argentina | Alta | Descarga abierta / JSON | *Por verificar en SPIKE-02* | `Exploratoria` |
| `Prefectura Naval Argentina` | Medición puntual / Umbrales | Puertos fluviales Argentina | Media | Web / Tabla diaria | *Por verificar en SPIKE-02* | `Exploratoria` |
| `Copernicus Sentinel-1 / DEM` | Evidencia espacial / Topografía | Global | Esporádica | Copernicus Data Space API | Abierta (Copernicus) | `Exploratoria` |

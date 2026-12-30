> **Documento Fundacional Inmutable.** Este archivo preserva la especificación integral de alto nivel de PAMPI. No debe modificarse sin instrucción explícita del propietario del proyecto.

# Propuesta de Proyecto - PAMPI

> "PAMPI" = Plataforma Abierta de Monitoreo y Predicción de Inundaciones

---

## 1. Resumen Ejecutivo y Visión

Este documento define la especificación integral de alto nivel para una **plataforma de código abierto, orientada a los datos (*Data-Centric*), destinada al monitoreo hidrológico casi en tiempo real y a la predicción localizada bajo demanda de crecidas fluviales e inundaciones**.

La solución unifica fuentes heterogéneas y gratuitas de información hídrica, meteorológica, satelital y topográfica para construir una visión fidedigna, auditada y actualizada del estado de las cuencas. A partir de esta base de conocimiento consolidada, el sistema permite que cualquier usuario consulte un territorio específico —como una ciudad, una localidad o un tramo fluvial— para visualizar tanto la situación actual como la evolución proyectada del agua en los próximos días, semanas o meses, comprendiendo qué ríos y fenómenos explican el riesgo estimado.

El diseño rechaza la simulación global continua de alto costo computacional y adopta una estrategia de **inteligencia hidrológica focalizada**: todo cálculo determinista, topológico y físico se resuelve de manera mecánica y previa, reservando los modelos predictivos exclusivamente para la inferencia acotada bajo demanda sobre la unidad hidrológica solicitada.

---

## 2. Problemática y Oportunidad

La información pública sobre lluvias, niveles de ríos, alertas meteorológicas y zonas inundables se encuentra actualmente fragmentada entre organismos nacionales, redes provinciales, agencias espaciales y plataformas globales. Esta dispersión genera cuatro problemas críticos:

1. **Fragmentación y contradicción:** Un mismo evento hídrico puede presentar lecturas distintas o desfasadas entre sensores locales, estimaciones satelitales y modelos globales, dificultando una interpretación confiable.
2. **Baja accesibilidad para el ciudadano y el analista:** Gran parte de los datos abiertos se publica en formatos técnicos dispersos, tablas aisladas o reportes estáticos difíciles de traducir en impacto territorial concreto.
3. **Ineficiencia de los enfoques monolíticos:** Intentar simular hidráulicamente territorios extensos de manera continua resulta inviable para proyectos abiertos de infraestructura moderada y desperdicia recursos en zonas que nadie está consultando.
4. **Falta de transparencia en la incertidumbre:** Muchas visualizaciones omiten indicar cuán confiables son los datos de origen o confunden pronósticos de corto plazo con proyecciones climáticas de largo plazo, generando falsa precisión.

La plataforma aborda estas brechas centralizando la curación y fusión de datos bajo contratos abiertos, aplicando conocimiento hidrológico determinista y ofreciendo una interfaz cartográfica clara, explicable y extensible por la comunidad.

---

## 3. Objetivos del Proyecto

### 3.1. Objetivo General

Diseñar y construir una plataforma abierta, modular y centrada en los datos que integre múltiples fuentes gratuitas para monitorear en tiempo casi real precipitaciones y crecidas fluviales, y que ejecute bajo demanda predicciones localizadas y visualmente interpretables sobre el avance de inundaciones en un mapa interactivo.

### 3.2. Objetivos Específicos

* **Consolidar una fuente de verdad multi-origen:** Cruzar observaciones terrestres, alertas oficiales, datos satelitales y pronósticos globales mediante reglas de validación y consenso, asignando métricas explícitas de confiabilidad.
* **Garantizar extensibilidad sin fricción:** Permitir la incorporación de nuevas fuentes de datos, organismos o regiones mediante contratos declarativos y adaptadores independientes, sin modificar el núcleo del sistema.
* **Acotar inteligentemente cada consulta:** Modelar la conectividad física del territorio mediante un grafo hidrológico que identifique automáticamente qué ríos aguas arriba, qué drenajes locales y qué nodos de retención o remanso aguas abajo inciden sobre cualquier localidad consultada.
* **Maximizar el preprocesamiento mecánico:** Delegar a procesos deterministas la limpieza, la alineación temporal física, el cálculo de indicadores hidrológicos y la traducción geométrica de niveles de agua a áreas inundables, reduciendo la carga y complejidad de los modelos predictivos.
* **Ofrecer predicción localizada bajo demanda con rigor científico:** Diferenciar visual y analíticamente el estado actual, el avance de crecidas a corto plazo y los escenarios probabilísticos a mediano y largo plazo, mostrando siempre bandas de incertidumbre y factores causales.
* **Asegurar auditabilidad y mejora continua:** Preservar la trazabilidad completa de cada dato y evaluar sistemáticamente las predicciones pasadas frente a eventos reales observados por sensores y satélites.

---

## 4. Principios Rectores de Diseño

1. **Arquitectura Centrada en los Datos (*Data-Centric*):** El activo central del sistema es la calidad, consistencia, semántica y trazabilidad de los datos. Los modelos predictivos y las interfaces visuales son componentes sustituibles que consumen una base de datos limpia y estandarizada.
2. **Conectividad Hidrológica por sobre Proximidad Geográfica:** El riesgo de inundación de una localidad no se determina por un radio arbitrario en kilómetros, sino por su pertenencia a una red hidrográfica real que contempla aportes aguas arriba, drenaje propio y efectos de remanso aguas abajo.
3. **Determinismo Mecánico Primero, Aprendizaje Automático Acotado:** Todo fenómeno que pueda resolverse con reglas físicas, topografía o álgebra determinista debe ejecutarse de forma mecánica. Los modelos predictivos se concentran exclusivamente en estimar las dinámicas no lineales que las reglas simples no capturan.
4. **Extensibilidad Desacoplada (*Plug-and-Play*):** Ninguna fuente externa dicta el diseño interno de la plataforma. Toda integración ocurre en los bordes mediante contratos canónicos; la caída o modificación de una fuente nunca detiene la operación global.
5. **Honestidad Científica y Transparencia:** Toda medición fusionada expone su nivel de confianza y sus fuentes contribuyentes. Toda predicción comunica explícitamente su horizonte de validez, su rango de incertidumbre y los límites físicos de la predictibilidad meteorológica.
6. **Eficiencia Computacional Bajo Demanda:** El monitoreo general opera de forma continua y liviana, mientras que el esfuerzo de predicción se activa únicamente para la unidad hidrológica solicitada y se reutiliza mediante políticas de caché inteligente.
7. **Naturaleza Abierta y Reproducible:** Todos los esquemas, reglas de limpieza, flujos de transformación y criterios de evaluación son transparentes, documentados y reproducibles por terceros.

---

## 5. Alcance Funcional y Horizontes Temporales

Para garantizar utilidad práctica y rigor técnico, la plataforma distingue explícitamente tres horizontes de análisis y visualización:

| Horizonte | Ventana Temporal | Naturaleza del Resultado | Propósito para el Usuario |
| --- | --- | --- | --- |
| **Estado Actual (*Near Real-Time*)** | 0 a 24 horas | Observacional y fusionado | Conocer niveles actuales de ríos, lluvias recientes, alertas vigentes y grado de concordancia entre fuentes. |
| **Avance de Crecida (Corto Plazo)** | 1 a 15 días | Predictivo con bandas de incertidumbre | Visualizar día a día cómo se desplaza una onda de crecida hacia la localidad y qué sectores del terreno podrían cubrirse de agua. |
| **Panorama y Escenarios (Mediano / Largo Plazo)** | Semanas a 4 meses | Probabilístico y simulativo | Evaluar la probabilidad de superar umbrales de alerta o evacuación y explorar escenarios condicionales según tendencias estacionales. |

### Límites Explícitos del Sistema

* La plataforma **no** realiza predicciones deterministas de tormentas puntuales ni de anegamiento calle por calle con meses de anticipación, dado que ello excede los límites físicos de la atmósfera.
* La plataforma **no** reemplaza a los organismos oficiales de protección civil, defensa civil ni alertas gubernamentales de evacuación; opera como una herramienta abierta de análisis, visualización y apoyo a la toma de decisiones informada.

---

## 6. Arquitectura Conceptual de Alto Nivel

El sistema se organiza en cinco pilares lógicos desacoplados: Ingesta Contractual, Arquitectura de Datos Medallón, Motor Mecánico y Grafo Hidrológico, Motor Predictivo Bajo Demanda y Ciclo de Auditoría Continua.

### 6.1. Modelo de Ingesta Extensible y Contratos de Datos

La recolección de datos se desacopla en conectores independientes ejecutados según la cadencia natural de cada fenómeno:

* **Cadencia alta:** Precipitaciones satelitales casi en tiempo real y alertas meteorológicas tempranas.
* **Cadencia media:** Lecturas de estaciones hidrométricas y meteorológicas terrestres.
* **Cadencia baja:** Pronósticos hidrológicos globales, ensambles meteorológicos y tendencias estacionales.
* **Cadencia esporádica o estática:** Modelos digitales de elevación del terreno, cartografía de cuencas, umbrales oficiales locales e imágenes satelitales históricas de inundaciones pasadas.

Cada conector implementa un **contrato declarativo** que traduce el origen externo hacia un conjunto cerrado de **entidades canónicas** (*medición puntual hídrica*, *campo espacial de precipitación*, *pronóstico externo*, *alerta institucional* y *evidencia espacial de inundación*) e incluye una ficha de metadatos con su cobertura, latencia esperada, licencia y confiabilidad inicial. Registrar un nuevo adaptador conforme al contrato habilita automáticamente su paso por la limpieza, la fusión y el consumo analítico.

### 6.2. Arquitectura de Datos Medallón con Fusión Multi-Fuente

El ciclo de vida del dato se estructura en tres capas progresivas con responsabilidades estrictamente separadas:

* **Capa Bronce (Crudo, Inmutable y Auditable):** Almacena las cargas originales exactamente tal como ingresan por cada adaptador, particionadas por origen y marca temporal de extracción, junto con metadatos completos de linaje. Permite reprocesar toda la historia ante correcciones retroactivas de organismos oficiales o mejoras en las reglas de calidad.
* **Capa Plata (Saneamiento, Armonización y Consenso Multi-Fuente):** Transforma registros heterogéneos en series y grillas confiables mediante cinco procesos sistemáticos:
1. *Armonización temporal:* Estandarización a tiempo universal y diferenciación estricta entre fecha de ocurrencia del evento, fecha de emisión del pronóstico y fecha objetivo proyectada, previniendo fugas de información temporal en los modelos.
2. *Armonización espacial y vertical:* Unificación de sistemas de referencia geográfica y equivalencia entre los "ceros locales" de cada puerto o estación y la referencia vertical topográfica del terreno.
3. *Control de calidad mecánico:* Detección y marcado de saltos físicamente imposibles, sensores congelados, datos fuera de rango y huecos temporales, aplicando imputaciones únicamente de forma trazable y explícita.
4. *Fusión multi-fuente por consenso dinámico:* Cuando múltiples fuentes informan sobre la misma ubicación o fenómeno, el sistema genera un valor consolidado mediante pesos dinámicos de confiabilidad que priorizan mediciones directas validadas sobre estimaciones indirectas y penalizan fuentes con demora o ruido histórico reciente.
5. *Cálculo de índice de confianza:* Cada dato consolidado incorpora un puntaje de concordancia entre fuentes, visible para el usuario final y consumible por el motor predictivo.


* **Capa Oro (Productos de Conocimiento y Consumo):** Organiza la información consolidada en tres productos especializados:
1. *Estado Actual Consolidado:* Vistas geoespaciales ligeras y multinivel optimizadas para la visualización fluida del mapa en tiempo casi real.
2. *Grafo Hidrológico Maestro:* Estructura topológica que conecta localidades, subcuencas, tramos fluviales, estaciones de aporte aguas arriba, drenajes locales y nodos de confluencia o remanso aguas abajo.
3. *Almacén de Indicadores Mecánicos y Catálogo Topográfico:* Variables físicas precalculadas y actualizadas continuamente, junto con bibliotecas precomputadas de polígonos de inundación calibrados con evidencia satelital histórica.

### 6.3. Motor Mecánico Previo y Grafo Hidrológico Maestro

Para descargar al motor predictivo de todo cálculo evitable, el sistema mantiene activos cuatro procesos deterministas:

1. **Delimitación por Grafo:** Traduce cualquier punto o localidad consultada en su unidad hidrológica exacta, seleccionando automáticamente únicamente las subcuencas, cauces, estaciones aguas arriba y nodos de remanso con influencia física real.
2. **Alineación Temporal Física:** Calcula de manera determinista los tiempos de tránsito estimados del agua según longitud de cauce y pendiente, entregando las series aguas arriba ya desfasadas y alineadas respecto al punto objetivo.
3. **Generación Continua de Indicadores Físicos:** Mantiene actualizadas por subcuenca métricas de lluvia acumulada en múltiples ventanas temporales (como indicador indirecto de saturación del suelo), velocidades de ascenso y descenso de niveles, anomalías respecto a la climatología histórica y proximidad relativa a umbrales oficiales de alerta y evacuación.
4. **Mapeo Determinista de Inundación:** Traduce cualquier altura estimada del río a superficie potencialmente inundada consultando un catálogo pregenerado basado en elevación relativa respecto al cauce de drenaje más cercano, corregido mediante manchas históricas reales captadas por satélites de radar para contemplar defensas, terraplenes y obstáculos urbanos.

### 6.4. Flujo de Predicción Localizada Bajo Demanda

La predicción se desacopla en dos etapas lógicas —una **Etapa Hidrológica 1D** (predicción numérica de niveles e índices de escurrimiento) y una **Etapa de Inundación 2D** (proyección geométrica determinista sobre el mapa)— ejecutadas únicamente al recibir una consulta:

1. **Selección territorial:** El usuario elige una localidad, región o coordenada y selecciona el horizonte deseado.
2. **Resolución topológica y consulta de caché:** El Grafo Hidrológico identifica la unidad hidrológica correspondiente. Si existe una predicción vigente para esa unidad y la Capa Oro no registró actualizaciones relevantes desde su cálculo, el resultado se entrega de inmediato desde caché.
3. **Extracción acotada de contexto:** En ausencia de caché vigente, se recorta exclusivamente el subconjunto de indicadores mecánicos, series alineadas y pronósticos externos pertenecientes a esa unidad hidrológica.
4. **Inferencia especializada:**
* *Corto plazo:* Un modelo hidrológico generalizable consciente de las propiedades físicas de la cuenca proyecta la evolución del nivel de agua y sus bandas de incertidumbre (escenario bajo, esperado y severo) combinando el contexto local recortado y las referencias globales.
* *Mediano y largo plazo:* Un calibrador estadístico ajusta las perspectivas estacionales globales al comportamiento histórico de las estaciones locales de la unidad hidrológica, devolviendo probabilidades de superación de umbrales y habilitando simulaciones de escenarios condicionales.


5. **Proyección cartográfica y explicación causal:** Los valores numéricos resultantes activan las geometrías del catálogo topográfico únicamente dentro del recorte geográfico consultado. Junto con la línea de tiempo interactiva, el sistema desglosa la contribución relativa de cada factor (lluvia local, onda de crecida aguas arriba y efecto remanso aguas abajo).

### 6.5. Ciclo de Auditoría, Validación Histórica y Calibración Continua

Toda predicción emitida queda archivada con su marca temporal de emisión y las condiciones de entrada utilizadas. Cuando el tiempo objetivo transcurre, procesos automáticos comparan las proyecciones pasadas contra las mediciones reales validadas de las estaciones y, ante eventos de inundación significativos, contra mapas satelitales post-evento. Los resultados retroalimentan de manera transparente dos mecanismos: el ajuste dinámico de los pesos de confiabilidad de las fuentes en la Capa Plata y las métricas públicas de desempeño de los modelos predictivos.

---

## 7. Requerimientos del Dominio y de Negocio

* **RD-01 (Cobertura Hidrológica Realista):** El sistema debe modelar cuencas de llanura, sistemas con confluencias complejas y drenajes locales, contemplando explícitamente tanto la propagación aguas abajo como los efectos de remanso hidráulico.
* **RD-02 (Independencia de Proveedores Únicos):** La operación del sistema no debe depender críticamente de una única fuente gubernamental o privada; debe poder degradarse con gracia cuando un proveedor presente interrupciones.
* **RD-03 (Utilidad Dual):** La solución debe ofrecer una lectura intuitiva y directa para ciudadanos sin formación técnica, al tiempo que expone trazabilidad, series consolidadas, incertidumbre y métricas de error para analistas e investigadores.
* **RD-04 (Sostenibilidad Comunitaria):** La estructura de datos, documentación y adaptadores debe permitir que colaboradores externos integren nuevas regiones, cuencas o fuentes locales con esfuerzo mínimo y validación automatizada.

---

## 8. Requisitos Funcionales

### 8.1. Gestión de Fuentes e Ingesta

* **RF-01:** El sistema debe permitir registrar, activar, desactivar y versionar conectores de fuentes de datos mediante contratos declarativos estandarizados, sin requerir modificaciones en las capas posteriores de procesamiento.
* **RF-02:** El sistema debe ejecutar la recolección de datos de manera desacoplada y planificada según la cadencia propia de cada fuente, registrando estado de ejecución, latencia y volumen capturado.
* **RF-03:** El sistema debe almacenar intacta cada respuesta recibida en la Capa Bronce junto con metadatos de linaje (identificador de fuente, versión de contrato, fecha de extracción y licencia de uso).
* **RF-04:** El sistema debe permitir reingestar o reprocesar rangos históricos completos desde la Capa Bronce hacia las capas superiores ante cambios en las reglas de limpieza o correcciones retroactivas de origen.

### 8.2. Limpieza, Normalización y Fusión Multi-Fuente

* **RF-05:** El sistema debe normalizar todas las marcas temporales a una referencia universal y preservar separadamente la fecha del fenómeno observado, la fecha de emisión y la fecha objetivo en todo dato predictivo.
* **RF-06:** El sistema debe ejecutar reglas automáticas de validación física por variable (rangos admisibles, gradientes máximos por unidad de tiempo, detección de valores estancados y duplicados), etiquetando cada registro con banderas explícitas de calidad.
* **RF-07:** El sistema debe gestionar tablas de equivalencia vertical y espacial que permitan relacionar lecturas locales de estaciones hidrométricas con el sistema de referencia topográfico común.
* **RF-08:** El sistema debe fusionar observaciones coincidentes provenientes de distintas fuentes aplicando pesos dinámicos de confiabilidad basados en el tipo de sensor, frescura del dato y precisión histórica.
* **RF-09:** El sistema debe calcular y exponer un índice de confianza para cada medición consolidada, alertando visualmente cuando exista divergencia significativa entre fuentes o ausencia de sensores primarios.

### 8.3. Grafo Hidrológico y Preprocesamiento Mecánico

* **RF-10:** El sistema debe mantener un Grafo Hidrológico Maestro que represente subcuencas, tramos de ríos, confluencias, estaciones de medición y localidades, diferenciando relaciones de aporte aguas arriba, drenaje local y remanso aguas abajo.
* **RF-11:** Ante una consulta por nombre de localidad, división administrativa o coordenada geográfica, el sistema debe determinar mecánicamente su unidad hidrológica de influencia y el conjunto exacto de ríos y estaciones relevantes.
* **RF-12:** El sistema debe calcular y actualizar de forma continua indicadores hidrológicos mecánicos por subcuenca y estación (lluvias acumuladas en múltiples ventanas, tasas de variación de caudal o altura, anomalías históricas y cercanía a umbrales de alerta y evacuación).
* **RF-13:** El sistema debe alinear temporalmente de manera determinista las series históricas y recientes de estaciones aguas arriba según tiempos de tránsito estimados hacia cada punto de interés.
* **RF-14:** El sistema debe administrar un catálogo precomputado de polígonos de inundación por incrementos discretos de nivel de agua, calibrable mediante evidencia satelital histórica de inundaciones reales.

### 8.4. Visualización Cartográfica Interactiva (*Near Real-Time*)

* **RF-15:** El sistema debe ofrecer un mapa interactivo con carga progresiva de detalle según el nivel de acercamiento, mostrando el estado consolidado casi en tiempo real de precipitaciones, niveles fluviales, alertas oficiales y zonas comprometidas.
* **RF-16:** El usuario debe poder activar, desactivar y superponer capas temáticas independientes (lluvia reciente, estado de estaciones, alertas meteorológicas, cuencas, zonas de riesgo histórico y nivel de confianza de los datos).
* **RF-17:** Al seleccionar una estación o tramo fluvial, el sistema debe desplegar su serie temporal reciente e histórica, sus umbrales de referencia, las fuentes utilizadas en la fusión y el indicador de confiabilidad.
* **RF-18:** El sistema debe permitir explorar el comportamiento reciente mediante controles de línea de tiempo para observar la evolución de lluvias y niveles en los días previos.

### 8.5. Predicción Localizada Bajo Demanda y Explicabilidad

* **RF-19:** El usuario debe poder solicitar una predicción bajo demanda para cualquier localidad o coordenada cubierta, eligiendo entre horizonte de corto plazo o panorama probabilístico de mediano y largo plazo.
* **RF-20:** El sistema debe verificar primero la disponibilidad de un resultado vigente en caché para la unidad hidrológica resuelta, ejecutando la inferencia únicamente cuando no exista un cálculo actualizado.
* **RF-21:** Para el horizonte de corto plazo, el sistema debe generar y visualizar en el mapa el avance proyectado día a día mediante un deslizador temporal, permitiendo alternar entre el escenario esperado y los límites inferior y superior de incertidumbre.
* **RF-22:** Para el horizonte de mediano y largo plazo, el sistema debe presentar probabilidades de superación de umbrales críticos y permitir al usuario simular escenarios condicionales ("qué áreas se verían afectadas si el río alcanza un nivel determinado").
* **RF-23:** Toda predicción mostrada debe incluir un panel de explicabilidad hidrológica que indique qué ríos y estaciones fueron evaluados por el grafo y cuál es la incidencia relativa de la lluvia local, la crecida aguas arriba y el remanso aguas abajo.

### 8.6. Auditoría, Validación y Acceso Abierto

* **RF-24:** El sistema debe registrar cada predicción generada y ejecutar evaluaciones periódicas comparando las proyecciones pasadas contra las observaciones reales posteriores, publicando métricas históricas de precisión por cuenca y horizonte.
* **RF-25:** El sistema debe permitir a usuarios técnicos exportar los datos consolidados, indicadores mecánicos, series temporales y resultados predictivos consultados junto con sus metadatos de trazabilidad y atribución de fuentes.
* **RF-26:** La plataforma debe mostrar de manera persistente y clara la atribución de cada fuente oficial y un aviso informativo sobre el carácter orientativo de las predicciones frente a comunicaciones oficiales de emergencia.

---

## 9. Requisitos No Funcionales

### 9.1. Rendimiento y Eficiencia

* **RNF-01 (Fluidez Cartográfica):** La navegación por el mapa en tiempo casi real y la reproducción de la línea de tiempo deben responder de forma fluida sin ejecutar cálculos pesados sobre el terreno durante la interacción del usuario, apoyándose en geometrías precomputadas y simplificadas por escala.
* **RNF-02 (Latencia de Predicción Bajo Demanda):** Las consultas resueltas desde caché deben responder de manera casi inmediata; las consultas que requieran inferencia nueva deben completarse en tiempos adecuados para uso interactivo gracias al recorte previo por grafo y al trabajo mecánico precalculado.
* **RNF-03 (Austeridad Operativa):** La arquitectura debe operar de forma sostenible con recursos computacionales acotados, evitando el procesamiento continuo de regiones no consultadas y escalando el cómputo de inferencia solo en proporción a la demanda activa.

### 9.2. Escalabilidad y Extensibilidad

* **RNF-04 (Escalabilidad Geográfica):** La incorporación de nuevas cuencas, países o jurisdicciones debe lograrse cargando su topología en el Grafo Hidrológico Maestro, sus catálogos topográficos y sus adaptadores de fuentes, sin rediseñar el núcleo del software.
* **RNF-05 (Evolución de Modelos):** El motor predictivo debe estar desacoplado de la Capa Oro y de la interfaz visual, permitiendo reemplazar, versionar o ejecutar en paralelo distintos enfoques predictivos sin alterar las tuberías de datos ni el mapa.
* **RNF-06 (Escalabilidad de Concurrencia):** El mecanismo de caché por unidad hidrológica debe absorber picos de consulta concentrados sobre una misma localidad durante eventos climáticos críticos sin multiplicar el cómputo redundante.

### 9.3. Confiabilidad, Resiliencia y Disponibilidad

* **RNF-07 (Aislamiento de Fallas Externas):** La indisponibilidad, lentitud o cambio de formato de una fuente externa debe aislarse en su conector correspondiente, registrando la incidencia sin interrumpir la actualización del resto de las fuentes ni la disponibilidad del mapa.
* **RNF-08 (Degradación Controlada):** Ante la pérdida temporal de sensores locales prioritarios, el sistema debe continuar operando con las fuentes secundarias disponibles, ajustando automáticamente a la baja el índice de confianza mostrado al usuario.
* **RNF-09 (Idempotencia):** Todos los procesos de ingesta, limpieza y consolidación deben ser idempotentes, garantizando que su reejecución ante fallos parciales no duplique ni corrompa datos.

### 9.4. Calidad de Datos, Trazabilidad y Rigor Científico

* **RNF-10 (Linaje Completo):** Todo punto, alerta o polígono visible en la interfaz debe ser rastreable hasta los registros exactos de la Capa Bronce, las reglas de transformación aplicadas y la versión del modelo que lo produjo.
* **RNF-11 (Prevención de Fuga Temporal):** El diseño de almacenamiento y consulta debe impedir estructuralmente que los modelos predictivos accedan a datos futuros o correcciones retrospectivas no disponibles en la fecha de emisión simulada.
* **RNF-12 (Reproducibilidad):** Cualquier predicción histórica debe poder reproducirse exactamente utilizando la instantánea correspondiente de la Capa Oro y la versión archivada del modelo.

### 9.5. Usabilidad y Accesibilidad

* **RNF-13 (Claridad Visual Multinivel):** La interfaz debe comunicar estado de riesgo, incertidumbre y confianza mediante escalas visuales intuitivas y accesibles (incluyendo paletas distinguibles para personas con daltonismo), sin exigir conocimientos de hidrología para su lectura básica.
* **RNF-14 (Diseño Responsivo):** La experiencia cartográfica y de consulta bajo demanda debe adaptarse correctamente tanto a pantallas de escritorio como a dispositivos móviles, priorizando el acceso rápido a la información crítica en situaciones de emergencia climática.
* **RNF-15 (Internacionalización):** La estructura textual, las unidades de medida y las convenciones locales deben estar preparadas para soportar múltiples idiomas y sistemas de unidades.

### 9.6. Mantenibilidad, Portabilidad y Gobernanza Legal

* **RNF-16 (Independencia de Plataforma):** El diseño debe evitar dependencias cerradas con proveedores propietarios, permitiendo desplegar la solución completa en entornos locales, académicos o comunitarios.
* **RNF-17 (Observabilidad Integral):** Todos los conectores, procesos de curación, consultas de grafo, tasas de acierto de caché e inferencias deben emitir registros y métricas operativas estructuradas para diagnóstico temprano.
* **RNF-18 (Cumplimiento de Licencias y Ética):** La plataforma debe validar y preservar las licencias de cada fuente abierta integrada, garantizar atribución automática en interfaz y exportaciones, y abstenerse de recolectar datos personales sensibles innecesarios de los ciudadanos que consultan ubicaciones.

---

## 10. Actores y Perfiles de Usuario

| Perfil | Objetivo Principal | Interacciones Clave |
| --- | --- | --- |
| **Ciudadano / Residente Local** | Conocer si su localidad corre riesgo de inundación hoy o en las próximas semanas en términos claros. | Búsqueda de ciudad, visualización del mapa en tiempo real, ejecución de predicción bajo demanda, lectura del panel explicativo y nivel de confianza. |
| **Analista / Investigador Hidrológico** | Auditar datos multi-fuente, evaluar modelos y analizar dinámicas de cuenca con rigor técnico. | Inspección de fuentes contribuyentes, consulta de métricas de validación histórica, exploración de bandas de incertidumbre y exportación de datos trazables. |
| **Colaborador Open Source** | Ampliar la plataforma incorporando nuevas fuentes de datos, cuencas o mejoras en los modelos. | Creación de adaptadores según contratos declarativos, aporte de topologías o catálogos de calibración satelital y revisión de pruebas automatizadas de calidad. |
| **Mantenedor del Sistema** | Asegurar la salud operativa, la integridad de las tuberías y la evolución ordenada de contratos y modelos. | Monitoreo de salud de conectores, auditoría de pesos de confiabilidad, gestión de versiones de esquemas y recalibración periódica. |

---

## 11. Criterios de Calidad y Éxito de la Solución

El éxito de la plataforma en operación plena se evalúa en cuatro dimensiones complementarias:

1. **CE-01 (Integridad y Fusión de Datos):** Continuidad operativa ante caídas parciales de organismos externos, reducción comprobable de ruido frente a fuentes individuales sin curar y transparencia total del índice de confianza.
2. **CE-02 (Pertinencia Hidrológica del Recorte):** Capacidad demostrada del Grafo Hidrológico para identificar correctamente los factores causales reales de una localidad (aportes aguas arriba, drenaje local y efectos de remanso) sin reglas manuales específicas por ciudad.
3. **CE-03 (Desempeño Predictivo Calibrado):** Precisión medible en predicciones de corto plazo frente a líneas base simples, calibración estadística consistente en probabilidades de mediano plazo (donde las frecuencias observadas coincidan con las probabilidades emitidas) y concordancia espacial de las manchas proyectadas frente a registros satelitales reales.
4. **CE-04 (Adopción y Extensibilidad Abierta):** Facilidad verificable para integrar una nueva fuente de datos o incorporar una nueva cuenca siguiendo únicamente la documentación de contratos y guías de contribución del proyecto.

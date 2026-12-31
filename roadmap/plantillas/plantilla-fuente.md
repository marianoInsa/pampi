# Plantilla de Ficha de Fuente

> Usar en `docs/FUENTES_LISTA_BLANCA.md`, `docs/FUENTES_LISTA_NEGRA.md` y `docs/FUENTES_CANDIDATAS.md`. Mantener evidencia verificable: URL oficial, fecha/hora UTC, código HTTP y cita breve; no inventar licencias ni URLs.

## Ficha de fuente habilitada / candidata

### `<ID>` — `<Nombre>`

- **Categoría:** `<hidrometría | meteorología | pronóstico | alerta | DEM | SAR | hidrografía | ...>`
- **Origen / institución:** `<organismo, país, proveedor>`
- **Descripción breve:** `<una o dos líneas>`
- **Página web:** `<URL>`
- **API / documentación:** `<URL, formato, endpoints relevantes o "sin API pública">`
- **Contenido:** `<variables, productos, unidades>`
- **Cobertura espacial / temporal:** `<área, resolución, profundidad histórica>`
- **Cadencia:** `<tiempo real, horaria, diaria, mensual, estática>`
- **Formato / autenticación:** `<JSON, CSV, NetCDF, GeoTIFF, HTML, credenciales, API key>`
- **Acceso:** `<público anónimo | registro gratuito | solicitud previa | restringido>`
- **Medio de solicitud:** `<URL, formulario, email institucional, portal de acceso a la información, pasos; o "no aplica">`
- **Licencia / términos:** `<identificador/URL, resumen, última actualización si surge>`
- **Atribución requerida:** `<texto o requisito>`
- **Restricciones:** `<uso comercial, redistribución, obras derivadas, rate limits, otros>`
- **Compatibilidad PAMPI (`Apache-2.0` + `CC-BY-4.0`):** `<compatible | compatible con condiciones | incompatible | requiere revisión legal>`
- **Evidencia:** `<URLs consultadas, fecha/hora UTC, HTTP, SHA-256 si aplica, cita breve>`
- **Estado:** `<Lista blanca activa | Lista blanca condicional | Pendiente de solicitud>`
- **Observaciones:** `<riesgos, limitaciones, próximos pasos>`

## Ficha de fuente en lista negra

### `<ID>` — `<Nombre>`

- **Motivo de rechazo:** `<sin acceso público | sin canal público de solicitud | licencia incompatible | acceso pago cerrado | otro>`
- **Origen / institución:** `<...>`
- **Página web:** `<URL>`
- **Acceso / medio de solicitud:** `<resultado verificado>`
- **Licencia / términos:** `<resultado verificado>`
- **Evidencia:** `<URLs, fecha/hora UTC, HTTP, cita breve>`
- **Condición de reevaluación:** `<qué cambio habilitaría revisar la decisión>`

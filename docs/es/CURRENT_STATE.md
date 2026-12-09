# Estado actual

[English](../../CURRENT_STATE.md) · [Inicio en español](../../README.es.md)

**Estado: completado y publicado.** La fase 5 cerró el 25 de noviembre de 2026 y la fase 3 se cerró en Jira el 5 de diciembre. Las seis fases están cerradas.

- **Adquisición.** PULSE-12 implementó la captura acotada de SPAR 8702 y Kaufland 5630, con analizadores específicos y pruebas sintéticas. Las pruebas directas recuperaron un archivo del 17 de noviembre por cadena. PULSE-13 añadió límites de espera y reintentos, clasificación de fallos y rechazo de respuestas incompletas. PULSE-14 cubrió casos de contratos y esquemas.
- **Integración continua.** PULSE-44 añadió comprobaciones en GitHub Actions. PULSE-19 amplió la validación y recuperación operativa. La versión examinada pasó 62 pruebas locales y comprobaciones alojadas.
- **Fase 2.** Se implementó la carga de CSV en PostgreSQL. La revisión privada volvió a cargar un archivo histórico por cadena, concilió los recuentos y aprobó cuatro de 6.418 pares elegibles del 17 de noviembre. La vista SQL concilió los precios revisados.
- **Fase 3.** Hay registro de ejecuciones, colección por lotes para tres tiendas, comprobación de integridad, alertas provisionales y recuperación explícita de la carga. La ejecución automática del 25 de noviembre a las 12:20 de Bogotá obtuvo Kaufland y Konzum y quedó incompleta por un cambio de formato de SPAR. El analizador actualizado acepta ambos formatos y un reintento independiente recuperó los 32.329 precios de SPAR. El 26 y 27 de noviembre, SPAR y Kaufland completaron la captura. Los dos lotes quedaron incompletos porque el índice de Konzum no devolvió ningún archivo coincidente para la tienda y fecha seleccionadas. El responsable descartó la prueba de las 06:20 de Bogotá. Se confirmó que Konzum publica ahora enlaces en un CDN. El colector aplica una excepción acotada al HTTP 403 de robots.txt del CDN oficial. El lote manual del 27 de noviembre completó las tres tiendas y validó 26.641 precios de Konzum. En Windows, una prueba aislada con datos sintéticos verificó la conservación del marcador y el reintento.
- **Fase 4.** La revisión privada original de dos tiendas y dos fechas cubrió 112.170 precios, 17.803 comparaciones dentro de una tienda y cuatro diferencias verificadas entre tiendas. El libro de tres tiendas reemplazó ese paquete. Quedan pendientes más revisiones de pares y la actualización automática del libro.
- **Fase 5.** Se validó el flujo de extremo a extremo con la cohorte original, se comprobó una instalación reproducible de Windows y PostgreSQL y se publicó el portafolio de tres tiendas con verificación propia en Tableau Desktop.
- **PULSE-46.** Konzum 1280 se incorporó a las colecciones manuales y programadas. Las bases existentes requieren aplicar el esquema actualizado antes de cargar datos de la nueva fuente. El portafolio cubre 165.322 precios, 41.363 comparaciones dentro de una tienda y 13.700 códigos compartidos consultables. Cuatro productos pasaron revisión manual. Lidl quedó fuera del lanzamiento.

El 24 de noviembre, la tarea instalada obtuvo los tres archivos, terminó con código 0 y no generó alertas. El registro de [validación](VALIDATION.md) explica el límite para identificar el disparador de esa ejecución.

## Cierre de la fase 3

El 8 de diciembre de 2026, el propietario confirmó que la captura programada se ejecutó automáticamente al encender el equipo después de la hora prevista. La confirmación documenta un caso en que la tarea arrancó en una ejecución posterior elegible. La evidencia publicada sigue sin establecer una línea base medida de varios días. [Registro de cierre](../../VALIDATION.md#phase-3-closeout-and-owner-confirmation)

La [épica de la fase 3](https://angel231995.atlassian.net/browse/PULSE-4) y las tareas [PULSE-18](https://angel231995.atlassian.net/browse/PULSE-18), [PULSE-19](https://angel231995.atlassian.net/browse/PULSE-19) y [PULSE-20](https://angel231995.atlassian.net/browse/PULSE-20) figuran como Done.

# Mapas del IMSS

Dos mapas gratuitos de clínicas y hospitales del IMSS en México, por región y sección sindical, con médicos por especialidad.

**Ábrelos aquí: https://marvintron.github.io/imss-mapas/**

- `index.html`: los 32 estados, 37 regiones y 1,455 unidades. Con un interruptor también muestra IMSS-Bienestar (9,316 unidades) e IMSS rural (3,740).
- `bienestar.js` y `rural.js`: esas dos listas. Solo se descargan al activarlas.
- `historial.js`: médicos por unidad y tipo (2012 a 2025, sin 2014 ni 2015), pacientes por clínica (2011 a noviembre de 2026) y estimación para 2026.
- `sistema.html`: cómo se creó el sistema de salud público, quién lo paga y cuántos médicos tiene cada institución.
- `cdmx.html`: Ciudad de México, con tiempos en transporte público desde cualquier punto de partida, turnos, escuelas cercanas y escuelas de la UNAM.

Las páginas no necesitan compilarse. Para publicarlas, activa GitHub Pages en la rama `main`.

## Fuentes
- Médicos, consultorios y camas: Secretaría de Salud, Recursos en Salud Sectorial, 31 de diciembre de 2025
- Pacientes: datos abiertos del IMSS, noviembre de 2026 (https://datos.imss.gob.mx/dataset/pda-2026); por año hasta 2024, Memoria Estadística 2025 del IMSS, cuadro II.16
- Ubicaciones: DENUE del INEGI, colaboradores de OpenStreetMap (ODbL) y catálogo CLUES de la Secretaría de Salud
- Transporte de la Ciudad de México: horarios oficiales GTFS
- Contornos de las regiones: Natural Earth
- Secciones sindicales: directorio del SNTSS

Las vacantes no son públicas, así que los mapas no las muestran. Algunas secciones y ubicaciones son inferidas, y los mapas lo indican. Proyecto no oficial, sin relación con el IMSS ni con el SNTSS.

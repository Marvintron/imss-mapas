# Mapas del IMSS

Dos mapas gratuitos de clínicas y hospitales del IMSS en México, por región y sección sindical, con médicos por especialidad.

**Ábrelos aquí: https://marvintron.github.io/imss-mapas/**

- `index.html`: los 32 estados, 37 regiones y 1,455 unidades. Con un interruptor también muestra IMSS-Bienestar (9,316 unidades) e IMSS rural (3,740).
- `bienestar.js` y `rural.js`: esas dos listas. Solo se descargan al activarlas.
- `historial.js`: médicos por unidad y tipo (2012 a 2025, sin 2014 ni 2015), pacientes por clínica (2011 a noviembre de 2026) con estimaciones de médicos para 2026 y de pacientes para 2027 y 2028; pasantes, internos y residentes de 2025.
- `servicios.js`: servicios, equipo y enfermería por unidad. Lo usa la herramienta de cambio o permuta, que compara dos unidades (`index.html#permuta`).
- `sistema.html`: cómo se creó el sistema de salud público, quién lo paga y cuántos médicos tiene cada institución.
- `sueldos.html`: sueldo mensual por puesto en el IMSS, IMSS rural e IMSS-Bienestar, y plazas vacantes por región y unidad.
- `plazas.js`: plazas ocupadas y vacantes de cada unidad. Lo usan los dos mapas.
- `sntss.html`: cómo funciona el sindicato, cuánto dinero recibe, cuánto paga el IMSS por categoría, qué pasa con la antigüedad al cambiarse y directorio de las 37 secciones.
- `cdmx.html`: Ciudad de México, con tiempos en transporte público desde cualquier punto de partida, turnos, escuelas cercanas y escuelas de la UNAM.

Las páginas no necesitan compilarse. Para publicarlas, activa GitHub Pages en la rama `main`.

## Licencia
Copyright (C) 2026 Marvintron.

Puedes usar, copiar y cambiar este proyecto gratis. Si compartes o publicas tu versión, incluso solo como página web, di de dónde salió y déjala abierta con la misma licencia.

- **Código y textos:** [GNU AGPL 3.0 o posterior](LICENSE). Sin garantía de ningún tipo.
- **Datos reunidos** (los archivos `.js` y las listas dentro de las páginas): [Open Database License 1.0](LICENSE-DATOS). Contienen información de OpenStreetMap, © colaboradores de OpenStreetMap, disponible con la misma licencia.
- **Lo que no es mío:** los datos oficiales siguen las condiciones de cada fuente. Leaflet y Tailwind CSS conservan sus propias licencias.

## Fuentes
- Médicos, consultorios y camas: Secretaría de Salud, Recursos en Salud Sectorial, 31 de diciembre de 2025
- Pacientes: datos abiertos del IMSS, noviembre de 2026 (https://datos.imss.gob.mx/dataset/pda-2026); por año hasta 2024, Memoria Estadística 2025 del IMSS, cuadro II.16
- Ubicaciones: DENUE del INEGI, colaboradores de OpenStreetMap (ODbL) y catálogo CLUES de la Secretaría de Salud
- Transporte de la Ciudad de México: horarios oficiales GTFS
- Contornos de las regiones: Natural Earth
- Secciones sindicales: directorio y estatutos del SNTSS (septiembre de 2026)
- Reglas de cambio y permuta, sueldos y aportaciones al sindicato: Contrato Colectivo de Trabajo IMSS–SNTSS 2025–2027 e Informe de los Servicios Personales en el IMSS 2025 (Diario Oficial, 30 de junio de 2026)
- Plazas ocupadas y vacantes (30 de septiembre de 2026), sueldos por puesto y dinero entregado al sindicato: Plataforma Nacional de Transparencia. Sueldos de altos mandos: Presupuesto de Egresos de la Federación 2026

Los únicos nombres son los de titulares, directores, subdirectores, subdelegados y jefes de Prestaciones Médicas, tomados de listas públicas del IMSS; no se publican los del resto del personal. Algunas secciones y ubicaciones son inferidas, y los mapas lo indican. Proyecto no oficial, sin relación con el IMSS ni con el SNTSS.

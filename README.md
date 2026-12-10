# JUANJO CRM — Prospección comercial

CRM estático para GitHub Pages. Está organizado alrededor de una rutina comercial diaria, no solo de una base de contactos.

## Publicar o actualizar en GitHub Pages

1. Descomprime el ZIP.
2. Sube **el contenido de la carpeta** directamente a la raíz del repositorio: `index.html`, `styles.css`, `app.js` y `README.md`.
3. Si ya tienes una versión anterior, reemplaza esos archivos. No crees otra carpeta dentro del repositorio.
4. En GitHub abre **Settings → Pages**. Mantén `Deploy from a branch`, rama `main` y carpeta `/ (root)`.
5. En **Actions**, revisa que `pages build and deployment` termine en verde.
6. Abre la URL de GitHub Pages de tu repositorio y recarga la página. Si ves la versión anterior, fuerza una recarga del navegador.

## Qué incluye

- **Dashboard / checklist del día:** 6 bloques y 28 acciones marcables: buscar 15 empresas, calificar 10, contactar 10–15, dar seguimiento a 10, preparar una propuesta y contactar 2 aliados.
- En cada tarea se explica qué hacer y se ofrecen accesos directos a las fuentes correspondientes.
- **Guía comercial:** enlaces a Google Maps, Meta Ads Library, Google Ads Transparency Center, LinkedIn Jobs, Computrabajo, Aldaba, cámaras empresariales, búsquedas de aperturas, Instagram y YouTube.
- Industrias prioritarias, nichos menos evidentes, criterios para calificar empresas, distribución de contactos por sector, mensaje de entrada, alianzas y visitas presenciales.
- Base de prospectos, pipeline Kanban, agenda de actividades, clientes e ingresos, exportación CSV y respaldo/importación JSON.

## Cómo usarlo cada día

1. Abre Dashboard y ejecuta las acciones en orden. Usa los enlaces para abrir la fuente en otra pestaña.
2. Cuando termines una acción, marca su casilla. El avance del checklist se guarda por fecha.
3. Por cada empresa prometedora, pulsa **Nuevo prospecto** y registra sector, fuente, contacto, necesidad detectada y próximo seguimiento.
4. Actualiza la etapa en Prospectos o Pipeline. Registra llamadas, respuestas y fechas en Actividades.
5. Usa Guía comercial para revisar sectores, señales de compra, búsquedas y aliados cuando necesites decidir dónde prospectar.

## Metas y criterios incluidos

- Meta comercial: 3–4 clientes recurrentes.
- Paquete de referencia: RD$20,000 mensuales por 4 reels + 8 piezas estáticas y asesoría de marketing; adaptar el alcance a cada caso.
- Búsqueda diaria: 5 empresas en Google Maps, 3 anunciantes en Meta, 3 empresas con vacantes relevantes, 2 empresas de directorios y 2 negocios en apertura o expansión.
- Calificación: ticket alto, actividad comercial, inversión publicitaria, comunicación mejorable y material para contar historias.
- Contacto diario: referencia de 5 WhatsApp/teléfono, 3 correos, 3 Instagram y 2 LinkedIn (13 en total; ajustar a 10–15).

La guía también señala que 15 empresas nuevas por día equivalen a 75 por semana laboral, mientras que la distribución semanal alternativa suma 60. Para evitar mezclar metas, el dashboard usa 15 por día como objetivo principal y presenta 60 por semana como mínimo alternativo sostenible.

## Almacenamiento y respaldo

Esta versión guarda los datos en `localStorage` del navegador. No hay sincronización entre dispositivos ni usuarios. Las casillas del checklist se guardan por día en el navegador. Los prospectos, tareas y clientes permanecen hasta que se borren los datos del navegador.

Descarga periódicamente un respaldo JSON desde **Datos y ajustes**. Para usar el CRM en varios dispositivos con la misma información se necesita conectar una base de datos y autenticación; GitHub Pages por sí solo no ofrece esa sincronización.

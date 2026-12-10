# Juanjo CRM — Sales Workspace

CRM ligero de prospección comercial para GitHub Pages.

## Publicar en GitHub Pages

1. Crea un repositorio nuevo en GitHub, por ejemplo `juanjo-crm`.
2. Descomprime este ZIP.
3. Sube `index.html`, `styles.css`, `app.js` y `README.md` a la raíz del repositorio.
4. En GitHub abre **Settings → Pages**.
5. En **Build and deployment**, selecciona **Deploy from a branch**.
6. Selecciona la rama `main` y la carpeta `/ (root)`. Guarda.
7. Espera unos minutos. GitHub mostrará la URL pública del CRM.

## Funciones

- Dashboard con métricas y rutina diaria.
- Base de prospectos con búsqueda, filtros y edición.
- Pipeline Kanban con cambio de etapa.
- Agenda de actividades y seguimientos.
- Registro de clientes e ingresos recurrentes.
- Exportación de prospectos CSV.
- Respaldo e importación de datos JSON.

## Importante: almacenamiento

Esta primera versión no usa servidor ni base de datos en la nube. Los datos se guardan en `localStorage` del navegador y dispositivo donde uses el CRM. Publicarlo en GitHub Pages publica la aplicación, **no sincroniza los registros** entre dispositivos o usuarios.

Descarga un respaldo JSON con frecuencia desde **Datos y ajustes**. Para sincronización real entre teléfono y computadora se debe conectar una base de datos/autenticación, por ejemplo Supabase.

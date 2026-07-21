# Cypress Hill — RSVP Album Release

Landing page de RSVP para el release party del álbum de Cypress Hill (presentado por HYBE Latin America).

## Configurar el envío de respuestas

El formulario envía cada RSVP a un endpoint de Google Apps Script. Antes de publicar:

1. Crea un Google Apps Script (Web App) que reciba `POST` con JSON `{ name, attending, guests, message, submittedAt }` y lo guarde donde quieras (Sheets, etc).
2. Despliega el script como Web App y copia la URL.
3. En [`index.html`](index.html), reemplaza el placeholder:

   ```js
   const ENDPOINT_URL = "PASTE_YOUR_APPS_SCRIPT_URL_HERE";
   ```

   por la URL real del Web App.

## Publicar con GitHub Pages

Si Pages está activo en este repo, el sitio queda disponible en:

`https://<usuario>.github.io/cypress-hill-rsvp/`

# VOLANDO · PWA para fútbol 7

Aplicación web progresiva estática, en español, sin registro, sin backend y con almacenamiento local.

## Publicación gratuita en GitHub Pages
1. Crea un repositorio público en GitHub.
2. Sube el contenido de esta carpeta (index.html, manifest.webmanifest, sw.js e iconos).
3. En Settings → Pages, selecciona Deploy from a branch, `main` y `/ (root)`.
4. Abre la URL HTTPS que GitHub Pages te proporcione.
5. En iPhone: abre la URL en Safari → Compartir → Añadir a pantalla de inicio.

## Uso sin conexión
Abre la PWA una vez con conexión para que el service worker almacene la app. Después, la interfaz funciona offline. Los datos se guardan en localStorage del navegador/dispositivo. Usa Exportar copia para conservar una copia.

## Importante
- La app no diagnostica ni valida la aptitud deportiva.
- El usuario eligió no imponer bloqueo técnico por autorización médica. La app muestra advertencias, pero no sustituye el criterio del médico/fisio.
- Si aparece dolor agudo, detén la sesión y solicita valoración.
- Si la molestia al día siguiente supera 3/10, se recomienda repetir semana con menos volumen y revisar el caso.
- Desde semana 5 no se generan progresiones ni cargas nuevas.
- Las notificaciones web no son fiables como alarmas de fondo en iOS; el navegador puede suspender la app.
- No se envían datos a ningún servidor. Si borras los datos del sitio, puedes perder registros.

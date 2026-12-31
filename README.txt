GYMFIT PRO - VERSION PWA CORREGIDA
==================================

ARCHIVOS
- index.html: aplicación principal.
- manifest.json: configuración PWA.
- sw.js: caché y soporte offline.
- icons/icon-192.png: icono PWA 192x192.
- icons/icon-512.png: icono PWA 512x512 (también declarado maskable).
- icono.png: copia PNG del logo suministrado.

PUBLICACIÓN EN GITHUB PAGES
1. Subí TODO el contenido de esta carpeta a la raíz del repositorio (o mantené la estructura de carpetas).
2. En GitHub, entrá a Settings > Pages.
3. Elegí Deploy from a branch, seleccioná la rama y la carpeta que contiene index.html.
4. Esperá la publicación y abrí la URL HTTPS.
5. Abrí la app una vez con conexión para que se almacenen los recursos externos.
6. En Chrome o Edge, usá el botón “Instalar aplicación” de la app cuando el navegador lo habilite; si no aparece, buscá “Instalar aplicación” en el menú del navegador.

NOTAS IMPORTANTES
- No abras index.html con doble clic (file://). El Service Worker y la instalación PWA requieren HTTPS o localhost.
- La app conserva su sistema de datos local (LocalStorage). Los datos no se sincronizan entre dispositivos ni navegadores.
- El diseño original usa Tailwind CDN y Google Fonts. El Service Worker intenta guardar esos recursos después de cargarlos online; para una experiencia offline más sólida y totalmente independiente de terceros, el siguiente paso sería compilar Tailwind y alojar las fuentes localmente.
- La disponibilidad de la instalación depende del navegador, el dispositivo y sus criterios de instalación. En iPhone/iPad, Safari permite “Compartir” > “Agregar a pantalla de inicio”.

PRUEBA RECOMENDADA
1. Publicá la carpeta por HTTPS.
2. Abrí la app y navegá por todas las pantallas con conexión.
3. Recargá una vez y esperá a que termine de cargar.
4. Activá modo avión y probá abrirla de nuevo.
5. Probá agregar/editar/eliminar un ejercicio y recargar para comprobar LocalStorage.

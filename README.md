# Mi Rutina – Recuperando mi independencia

Aplicación web de apoyo para organizar, planificar y realizar actividades cotidianas. HTML, CSS y JavaScript puro, sin dependencias externas.

## Abrir
Abre `index.html` en un navegador moderno. Para probar el modo sin conexión y la instalación PWA, usa un servidor local (por ejemplo Live Server de VS Code) o GitHub Pages por HTTPS.

## Publicar en GitHub Pages
1. Crea un repositorio público llamado `mi-rutina`.
2. Sube **todos los archivos de esta carpeta** a la raíz del repositorio (no la carpeta contenedora ni el ZIP).
3. En Settings → Pages, selecciona Deploy from a branch, rama `main`, carpeta `/ (root)` y Save.
4. Abre el enlace que GitHub Pages indique en esa misma sección.

## Funciones
- Rutina diaria: crear, editar, eliminar, completar actividades y configurar instrucciones.
- Recordatorios: nombre, hora, habilitación y sonido. Avisos diarios mientras el navegador mantenga la aplicación activa; no garantizan alertas si está cerrada o suspendida. No son un sistema de alarmas médicas.
- Paso a paso: instrucciones visuales y voz del navegador, navegación y finalización.
- Concentración: iniciar, pausar, continuar y completar una actividad, sin límite de tiempo.
- Progreso diario y configuración accesible.
- Datos guardados en localStorage de cada navegador; no se sincronizan ni se envían a GitHub. Los ejemplos son ficticios. Las tareas se conservan y las marcas se reinician para cada fecha local.
- PWA: manifest y service worker para uso sin conexión después de una carga exitosa por HTTPS (o localhost), en navegadores compatibles.

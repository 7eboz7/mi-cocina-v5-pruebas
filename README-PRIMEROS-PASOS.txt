MI COCINA V5.2 — PAQUETE PWA PARA ANDROID
=========================================

ARCHIVOS (todos en la raíz, sin carpetas):
index.html, styles.css, app.js, manifest.webmanifest, sw.js,
icon-192.png e icon-512.png.

PUBLICAR EN GITHUB PAGES
1. Descomprime este ZIP.
2. En el repositorio mi-cocina-v5-pruebas, sube los 7 archivos a la raíz.
3. Si GitHub pregunta si deseas reemplazar archivos existentes, confirma.
   No es necesario borrar primero los archivos con el mismo nombre.
4. Conserva icon.svg si ya está en el repositorio; esta versión utiliza
   icon-192.png e icon-512.png, por lo que icon.svg no es requerido.
5. En Settings > Pages verifica Deploy from a branch, main y /(root).
6. Espera a que GitHub Pages termine de publicar y abre la URL en Chrome Android.
7. Instala desde el menú ⋮ > Instalar aplicación / Añadir a pantalla de inicio.

FUNCIONES
- Inventario con estados HAY, QUEDA POCO, AGOTADO y SIN REVISAR.
- Compras integradas con la lista pendiente y registro por establecimiento.
- Productos extraordinarios, cantidad o gasto por dinero, unidades y promociones.
- Comparación de precio normal con hasta las tres compras históricas comparables.
- Historial por jornada/establecimiento, reportes por categoría y cierre de jornada.
- Lista maestra editable y respaldo/restauración JSON.
- PWA con caché para abrir la interfaz sin conexión después de cargarla.

DATOS
Los datos se guardan localmente en el navegador del dispositivo (localStorage).
No hay cuenta, servidor ni sincronización entre dispositivos. Exporta respaldos
periódicamente. Borrar datos del navegador o desinstalar puede hacer perderlos.

NOTAS DE PRUEBA
Esta versión conserva el almacenamiento local y no migra datos desde otra
instalación. La comparación histórica solo se hace cuando la unidad es
comparable (unidad, gramos, mililitros o paquete); no se infiere el contenido
de paquetes. El cálculo es orientativo y el usuario debe verificar cantidades
 y valores pagados. El ZIP no publica automáticamente la app: debes subir los
archivos a GitHub Pages.

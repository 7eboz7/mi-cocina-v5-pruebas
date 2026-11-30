MI COCINA V5 — PAQUETE DE PRUEBA PARA ANDROID
==============================================

CONTENIDO (TODOS LOS ARCHIVOS EN LA RAÍZ)
- index.html, styles.css, app.js: aplicación.
- manifest.webmanifest: instalación PWA.
- sw.js: caché y funcionamiento sin conexión después de la primera carga.
- icon-192.png e icon-512.png: iconos raíz (no existe carpeta icons/).

INSTALAR EN EL CELULAR
1. Descomprime este ZIP en un computador.
2. Crea un repositorio nuevo en GitHub, por ejemplo mi-cocina-v5-pruebas.
3. Sube individualmente TODOS los archivos de este paquete a la raíz del repositorio.
   No crees carpetas. index.html debe quedar directamente en la raíz.
4. En GitHub abre Settings > Pages.
5. En Build and deployment elige Deploy from a branch; rama main y carpeta /(root).
6. Guarda y espera la publicación. La dirección será:
   https://TU-USUARIO.github.io/mi-cocina-v5-pruebas/
7. Abre esa dirección en Chrome Android. Menú ⋮ > Instalar aplicación / Añadir a pantalla de inicio.
8. Abre la aplicación instalada. La primera carga necesita internet; después se almacena la caché de la interfaz.

FUNCIONES INCLUIDAS
- Inventario semanal con estados HAY, QUEDA POCO, AGOTADO y SIN REVISAR.
- Lista de compras integrada en una sola pantalla con el registro de compras.
- Establecimientos administrables y compras de varios establecimientos dentro de una jornada.
- Productos por categoría; registro de cantidad, unidad, precio normal, promoción y pago real opcional.
- Unidades: unidad, docena, libra (500 g), gramo, kilo, paquete, litro y mililitro.
- Conversión de precios históricos entre unidades comparables de peso/volumen.
- Comparación automática con las tres compras históricas más recientes comparables.
- Historial de movimientos y reportes de gasto por categoría.
- Cierre de jornada con registro del dinero entregado por establecimiento.
- Respaldo JSON y restauración local.

DATOS Y PRIVACIDAD
La aplicación guarda los datos en el almacenamiento local del navegador (localStorage). No hay servidor ni sincronización entre dispositivos. Los datos solo están en ese navegador/dispositivo. Descarga respaldos periódicamente desde Configuración.

IMPORTANTE SOBRE ESTA VERSIÓN
Esta es una versión funcional inicial para pruebas de uso real, susceptible de mejoras. El botón "Registrar compras diligenciadas" registra los formularios completos de la tienda seleccionada; también se puede guardar un movimiento individual. Las funciones de cierre registran el efectivo entregado, pero no procesan pagos bancarios. Los datos de demostración no se precargan: la lista maestra sí incluye los productos habituales, pero todos empiezan SIN REVISAR.

LIMITACIONES CONOCIDAS PARA LA PRUEBA
- El precio histórico se compara solo cuando las unidades comparten una base compatible (unidad, g, ml o paquete). No se comparan paquetes con gramos si no se conoce el contenido del paquete.
- No hay sincronización en nube ni multiusuario.
- El respaldo JSON es manual; no sustituye una copia externa.

ACTUALIZAR
Para publicar una nueva versión, reemplaza los archivos del repositorio. El service worker tiene una clave de caché versionada; si el celular conserva la versión anterior, cierra la PWA y vuelve a abrirla con internet.

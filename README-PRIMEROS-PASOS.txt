MI COCINA · V5.2 INTEGRAL 1

CONTENIDO
- Inventario semanal con estados HAY, POCO, AGOTADO y SIN REVISAR.
- Compras con vistas Pendientes y Comprados de la jornada.
- Registro individual por producto, con cantidad o dinero, unidad, promoción y pago real opcional.
- Varias tiendas dentro de una jornada; cierre con registro de dinero entregado y cambio.
- Histórico de movimientos y reportes dentro de Reportes.
- Presupuesto mensual básico.
- Administración de productos, categorías y establecimientos.
- Respaldo y restauración completa en JSON.
- Datos guardados localmente en el navegador del dispositivo.

INSTALACIÓN EN GITHUB PAGES
1. Descomprime el ZIP.
2. Sube los archivos a la raíz del repositorio de pruebas. No crees una carpeta para los iconos.
3. Conserva juntos index.html, app.js, styles.css, sw.js, manifest.webmanifest, icon-192.png e icon-512.png.
4. Espera a que GitHub Pages publique los cambios.
5. En Android abre la dirección publicada, recarga y usa el menú del navegador para instalar la aplicación.
6. Si ves la versión anterior, cierra la PWA y vuelve a abrirla después de que el nuevo service worker se active.

IMPORTANTE SOBRE LOS DATOS
- Los datos viven en el almacenamiento local del navegador; no se sincronizan entre dispositivos.
- Descarga periódicamente el respaldo JSON desde Inventario > Administración > Respaldos de Mi Cocina.
- Restaurar un respaldo reemplaza los datos actuales del dispositivo; conserva primero una copia si necesitas volver atrás.
- El reinicio semanal cambia los estados del inventario, pero no borra el historial de compras.

VALIDACIÓN
Esta entrega pasó comprobación sintáctica de JavaScript y verificación estructural del paquete. Debe probarse en el teléfono antes de sustituir la versión que usas habitualmente. Los reportes de temporadas y tendencias requieren historial suficiente; no se inventan cifras cuando no existen datos.

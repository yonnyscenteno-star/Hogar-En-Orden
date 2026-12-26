# Hogar en Orden — versión inicial

Aplicación web progresiva (PWA) para registrar ingresos y gastos del hogar desde un solo celular.

## Incluye
- Resumen mensual de ingresos, gastos y balance.
- Registro de movimientos en pesos colombianos.
- Categorías del hogar, mercado, gastos hormiga, transporte, salud, educación y obligaciones.
- Presupuestos mensuales con indicador visual de uso y exceso.
- Control separado de carro y motocicleta, con kilometraje.
- Exportación e importación de respaldos JSON.
- Almacenamiento local mediante IndexedDB y caché para uso sin conexión después de la primera carga.

## Privacidad y límites
Los datos permanecen en el navegador del dispositivo. No hay cuenta, nube, sincronización, pagos, suscripciones ni cobros automáticos. Si se borran los datos del navegador o se cambia de celular, los registros podrían perderse: exporta respaldos periódicamente y consérvalos fuera del teléfono.

Las alertas de presupuesto son indicadores dentro de la aplicación. Esta versión no envía notificaciones push ni programa recordatorios cuando la aplicación está cerrada.

## Publicar gratis con GitHub Pages
1. Descomprime este ZIP.
2. Entra a tu repositorio `hogar-en-orden` en GitHub.
3. Selecciona **Add file → Upload files**.
4. Sube el contenido de esta carpeta (no la carpeta contenedora): `index.html`, `styles.css`, `app.js`, `manifest.webmanifest`, `sw.js`, `icons/` y `README.md`.
5. Confirma con **Commit changes**.
6. En el repositorio abre **Settings → Pages**.
7. En **Build and deployment**, elige **Deploy from a branch**; rama `main`, carpeta `/ (root)` y guarda.
8. Cuando GitHub Pages publique el sitio, aparecerá una dirección en esa misma sección.

## Instalar en el celular
- Android: abre la dirección publicada en Chrome; menú ⋮ → **Instalar aplicación** o **Añadir a pantalla principal**.
- iPhone: abre la dirección en Safari; botón Compartir → **Añadir a pantalla de inicio**.

## Actualizar
Cuando haya una nueva versión, reemplaza los archivos del repositorio por los nuevos y confirma los cambios. La aplicación descargará la actualización al conectarse.

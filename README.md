# Dandadan: Cosmic Drift — Developer Hub 0.2.0

## Qué incluye
- Dashboard de estado del proyecto.
- Catálogo de personajes con rangos B, A, S, SS y SSS.
- Rangos futuros visibles como planificación: S+, US y LS.
- Campos de estado, tipo, nivel, fragmentos por copia y notas.
- Banner Manager para registrar personaje destacado, estado y temporada.
- Registro de resultados de pruebas Gacha y contador acumulado del banner.
- Reglas de referencia visibles: B garantizado en x10, A en x30 y S destacado en x100.
- Asset Library local para catalogar archivos e imágenes.
- Inventario de recursos.
- Lista de misiones, eventos y pendientes.
- Consola de desarrollo con notas y auditoría.
- Exportación e importación de respaldos JSON.
- Diseño adaptable a móvil y escritorio.
- Manifest, icono y service worker para PWA.

## Cómo abrir
1. Extrae el ZIP.
2. Abre `Dandadan_Cosmic_Drift_Developer_Hub/index.html` en un navegador moderno.
3. Para instalarlo como PWA, publica la carpeta completa en un hosting HTTPS y usa la opción de instalación del navegador.

## Migración
Al abrir por primera vez, la aplicación intenta migrar los registros básicos del prototipo 0.1 guardados en el mismo navegador (`ddh-prototype-v1`). Se recomienda exportar un respaldo desde el prototipo anterior antes de actualizar.

## Limitaciones conocidas
- Esta versión funciona localmente en el navegador; no tiene cuentas, backend ni sincronización en la nube.
- Los archivos de imagen agregados a Asset Library se guardan como datos locales del navegador. Los archivos que no son imágenes se catalogan por nombre y tamaño, pero no se almacenan dentro de la aplicación.
- El registro Gacha es una herramienta de pruebas/manual; no ejecuta el sistema Gacha real del juego ni calcula probabilidades.
- La interfaz no representa todavía la Player Edition.
- Es un prototipo de desarrollo independiente de fans, no afiliado oficialmente con Dandadan ni con otros videojuegos.

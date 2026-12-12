# RutaAccesible — prototipo web

## Contenido
- `index.html`: estructura y pantallas.
- `styles.css`: identidad visual y adaptación responsive.
- `script.js`: interacciones de demostración y almacenamiento local.

## Cómo abrir
1. Descomprime la carpeta.
2. Abre `index.html` en un navegador.
3. Para editar el proyecto, abre la carpeta en Visual Studio Code.

## Funcionalidades de esta versión
- Navegación entre mapa, rutas, nuevo reporte, mis reportes y perfil.
- Búsqueda y filtros de reportes.
- Detalle de reportes, confirmación, marcado como resuelto y denuncia simulada.
- Creación de reportes con validación de campos.
- Comparación demostrativa y guardado local de rutas.
- Edición de perfil y modo de alto contraste.
- Diseño adaptable a escritorio, tablet y móvil.
- Persistencia local mediante `localStorage`.

## Alcance y limitaciones
Esta entrega es un prototipo front-end. Los reportes y preferencias se guardan en el navegador utilizado. No incluye backend, cuentas reales, base de datos compartida, GPS, mapas cartográficos reales, notificaciones push ni cálculo real de rutas. Los datos de mapa, distancias y tiempos son demostrativos. Estas capacidades requieren integrar servicios y un backend en una siguiente etapa.

## Publicación en GitHub Pages
1. Crea un repositorio público llamado `rutaaccesible`.
2. Sube `index.html`, `styles.css`, `script.js` y este README a la raíz del repositorio.
3. En GitHub entra a Settings → Pages.
4. En Build and deployment selecciona `Deploy from a branch`.
5. Selecciona `main` y `/ (root)`, y guarda.
6. Espera a que GitHub Pages publique la URL que aparece en esa misma sección.


## Versión 2 — mejoras y trazabilidad
Se agregaron: vista de mapa/lista, filtros persistentes, etiquetas de vigencia, categorías específicas de obstáculos, controles de tamaño de texto, preferencias de movilidad guardadas, modo de alto contraste persistente, confirmaciones con límite local de 24 horas, marcas de resolución, eliminación de reportes propios, formulario de cuenta de prueba y matriz de trazabilidad de 30 HU.

Consultar `TRAZABILIDAD_30_HU.md` para ver el estado real de cada historia y las limitaciones pendientes.


## Versión 3 — ajuste visual según mockups Web/Desktop
Se reorganizó la interfaz para aproximarla a las pantallas del Capítulo IV: paleta del documento (#2E7D32, #1565C0, #F57C00, #C62828, #616161 y #FAFAFA), tipografía Inter, mapa/reportes en Explorar, formulario y mapa en Nuevo reporte, mapa y panel de rutas en Mis rutas, resumen lateral en Mis reportes, perfil con tarjeta de impacto y detalle como panel lateral.

Nota: los mapas siguen siendo esquemáticos y los datos/rutas demostrativos. La interfaz se aproxima a los mockups del informe, pero no es una exportación exacta de Figma; no se incorporaron las fotografías originales del prototipo.

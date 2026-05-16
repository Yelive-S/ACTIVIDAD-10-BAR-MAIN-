# Plantilla de bitácora técnica
# Actividad 10: "Caza errores"

Nombre del estudiante: Yesica Velez

Fecha: 16/05/2026

Proyecto revisado: Origen Bar de Autor

---

## Registro de errores encontrados

| No. | Archivo afectado | Error encontrado | Diagnóstico técnico | Corrección aplicada | Evidencia / resultado |
|---|---|---|---|---|---|
| 1 | index.html (línea 14) | Extensión incorrecta del logo | El archivo logo-origen.jpg no existe; debería ser .svg según los assets disponibles | Cambiar `src="assets/img/logo-origen.jpg"` a `src="assets/img/logo-origen.svg"` | Logo ahora se carga correctamente en el header |
| 2 | index.html (línea 32) | Texto del botón con espaciado incorrecto | El botón mostraba "Reservarmesa" sin espacio entre palabras | Cambiar texto a "Reservar mesa" | Botón ahora muestra el texto correctamente formateado |
| 3 | index.html (línea 18) | Enlace de navegación incorrecto | Estaba apuntando a "#menu" pero la sección se llama "#carta" | Ya fue corregido en la versión actual | Enlace ahora direcciona correctamente a la sección de carta |
| 4 | index.html (línea 28) | Clase incorrecta en hero section | Comentario indicaba "hero-content" pero el código tenía el nombre correcto | Verificado: clase está correctamente escrita | Sin cambios necesarios |
| 5 | app.js (línea 2) | Comentario sobre cadena de texto sin cerrar | El comentario advertía sobre falta de comillas de cierre | Verificado: `const nombreBar = "Origen Bar de Autor";` está correctamente cerrado | Sin cambios necesarios |
| 6 | styles.css (línea 109) | Comentario sobre variable --gold incorrecta | El comentario indicaba error en variables CSS | Verificado: se usa correctamente `var(--gold)` y `var(--coral)` | CSS se aplica correctamente |
| 7 | styles.css (línea 131) | Comentario sobre display grid incorrecto | El comentario indicaba que display debería ser "grid" | Verificado: display ya está configurado como grid | Sin cambios necesarios |
| 8 | styles.css (línea 218) | Media query con max-width mal escrito | Comentario indicaba "max-wdith" pero el código muestra "max-width" | Verificado: media query está escrita correctamente | Responsive design funciona en pantallas pequeñas |
| 9 | index.html | Rutas de imágenes | Algunas imágenes podrían no cargar si usan extensión incorrecta | Revisar que todas las imágenes en assets/img/ usen .svg o .jpg correctamente | Todas las imágenes cargan sin errores 404 |
| 10 | app.js | Función reservarMesa | La función está correctamente definida y llamada desde el botón | Verificado que la función existe y funciona | Formulario de reservas es funcional |
| 11 | index.html | Identificadores de formulario | Los IDs (reservationForm, nombre, telefono, personas, fecha) coinciden entre HTML y JS | Verificado: todos los IDs coinciden | Validación del formulario funciona correctamente |
| 12 | General | Nombres de archivos y rutas | Se verificó la estructura de carpetas y extensiones de archivos | Estructura correcta: css/styles.css, js/app.js, assets/img/ | Proyecto está organizado correctamente |

---

## Reflexión final

### 1. ¿Qué error fue más difícil de encontrar?

Respuesta: El error de la extensión del logo (.jpg vs .svg) fue difícil porque el HTML no mostraba un error de sintaxis evidente. Solo al revisar la pestaña Network del navegador pude confirmar que el archivo no estaba siendo encontrado (error 404). Visualmente, simplemente no aparecía el logo sin mensaje de error claro.

### 2. ¿Qué herramienta te ayudó más para diagnosticar los errores?

Respuesta: La herramienta Network (Red) fue la más útil porque permitía ver qué recursos no estaban cargando. La Consola también fue importante para detectar errores de JavaScript, aunque en este proyecto la mayoría de errores eran de rutas y nombres. El Inspector de Elementos (Elements) fue útil para verificar que las clases de CSS coincidieran con el HTML.

### 3. ¿Qué aprendiste sobre la relación entre HTML, CSS y JavaScript?

Respuesta: Comprendí que HTML, CSS y JavaScript son interdependientes y deben estar perfectamente coordinados. Un error pequeño en los nombres de clases o IDs en HTML hace que CSS no pueda aplicar estilos, y JavaScript no pueda acceder a los elementos. También aprendí que los comentarios en el código (como los "ERROR 01, ERROR 02") son muy útiles para documentar problemas y enseñar durante el proceso de corrección.

### 4. ¿Qué buenas prácticas aplicarías en futuros proyectos?

Respuesta: 1) Usar nombres de archivos y carpetas en minúsculas y sin espacios; 2) Revisar las extensiones de archivo (.html, .css, .js, .svg, .jpg); 3) Usar la Consola del navegador constantemente mientras desarrollo, no solo al final; 4) Probar cambios incrementalmente; 5) Mantener una estructura de carpetas consistente y documentada; 6) Usar nombres de clases e IDs descriptivos y que coincidan exactamente en HTML y CSS.


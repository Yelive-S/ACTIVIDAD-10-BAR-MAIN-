# Plantilla para mapa mental o notas técnicas

## Tema central

**Errores frecuentes en HTML y CSS: diagnóstico, corrección y documentación**

---

## Rama 1. Errores en HTML

- **Rutas incorrectas**: Usando `.jpg` en lugar de `.svg` o rutas que no coinciden con la estructura de carpetas
- **Nombres de clases mal escritos**: Inconsistencia entre los nombres en HTML y los selectores CSS (ej: `hero-contnet` vs `hero-content`)
- **IDs duplicados o mal nombrados**: No coinciden con las referencias en JavaScript o en los enlaces internos (ej: `#menu` vs `#carta`)
- **Atributos onclick mal llamados**: Llamar funciones de JavaScript con nombres incorrectos (ej: `reservarMesa()` debe estar bien escrita)
- **Etiquetas mal cerradas**: Faltar comillas, paréntesis o etiquetas de cierre
- **Enlaces internos incorrectos**: Enlaces ancla que no apuntan a secciones existentes en la página

---

## Rama 2. Errores en CSS

- **Variables CSS inexistentes**: Usar `var(--dorado)` cuando la variable definida es `var(--gold)`
- **Selectores que no coinciden**: Clase escrita de forma diferente en HTML y CSS
- **Propiedades mal escritas**: `display: grips;` en lugar de `display: grid;`
- **Media queries mal escritas**: `max-wdith` en lugar de `max-width` (evita que se apliquen estilos responsive)
- **Rutas de fuentes o recursos**: Archivos de fuentes que no cargan correctamente
- **Especificidad CSS**: Estilos que no se aplican porque otros selectores tienen mayor especificidad

---

## Rama 3. Errores en JavaScript

- **Archivos JS no enlazados correctamente**: Ruta incorrecta en la etiqueta `<script>`
- **Errores de sintaxis**: Comillas sin cerrar, paréntesis mal balanceados, punto y coma faltante
- **Funciones llamadas con nombre incorrecto**: Botón intenta llamar `reservarMesa()` pero en el JS se define de otro modo
- **Identificadores del DOM que no coinciden**: JavaScript busca `id="telefono"` pero en HTML está como otro nombre
- **Variables no definidas**: Intentar usar variables que no existen en el scope actual
- **Event listeners incorrectos**: Elementos que no tienen los eventos programados correctamente

---

## Rama 4. Herramientas de diagnóstico

- **Pestaña Network/Red**: Identifica archivos que no cargan (errores 404), rutas incorrectas, tiempos de carga
- **Consola del navegador**: Muestra errores de JavaScript, warnings, permite ejecutar comandos para probar
- **Inspector de Elementos**: Revisa HTML, CSS aplicado, estructura del DOM, hace cambios temporales para probar
- **Responsive Design Mode**: Prueba la página en diferentes tamaños de pantalla y dispositivos
- **Validadores online**: W3C HTML Validator, CSS Validator para verificar sintaxis
- **Búsqueda en el código**: Ctrl+F para encontrar rápidamente clases, IDs y nombres de archivos

---

## Rama 5. Proceso de corrección

1. **Observar el problema**: Abre la página en el navegador y nota qué no funciona (logo no aparece, estilos no se aplican, botones no responden)
2. **Identificar el archivo afectado**: Usa las herramientas del navegador para saber si es HTML, CSS o JS (Network para rutas, Consola para JS, Elements para estilos)
3. **Diagnosticar la causa**: Revisa las rutas de archivo, nombres de clases, IDs, extensiones, nombres de variables
4. **Corregir el código**: Modifica el archivo con el error de forma incremental (uno a la vez)
5. **Guardar los cambios**: Asegúrate de guardar el archivo en el editor
6. **Recargar la página**: Usa F5 o Ctrl+Shift+R para limpiar caché y ver los cambios
7. **Documentar la solución**: Anota qué error encontraste, dónde estaba, cómo lo corregiste y verificaste que funcionara

---

## Rama 6. Buenas prácticas

- **Usar nombres claros**: Archivos, carpetas, clases e IDs descriptivos en minúsculas (ej: `logo-header`, `nav-links`, `btn-primary`)
- **Revisar extensiones**: Asegurarse de usar la extensión correcta (.html, .css, .js, .svg, .jpg, .png)
- **Mantener estructura organizada**: Carpetas para CSS, JS, imágenes, assets separadas y consistentes
- **Probar incrementalmente**: Hacer cambios pequeños y probar cada uno antes de continuar
- **Usar la Consola constantemente**: No solo al final; revisar errores mientras desarrollas
- **Comentar el código**: Documentar secciones importantes y errores encontrados
- **Verificar responsive design**: Probar en diferentes tamaños de pantalla durante el desarrollo
- **Documentar errores**: Mantener una bitácora de lo que encontraste y cómo lo solucionaste

---

## Reflexión final

Durante la corrección del proyecto "Origen Bar de Autor", aprendí que los errores más comunes en desarrollo web son pequeños detalles que pueden ser difíciles de encontrar sin usar las herramientas correctas. El error de la extensión del logo (`.jpg` vs `.svg`) fue especialmente instructivo porque no generaba un error de sintaxis obvia, pero impacta directamente la funcionalidad.

Comprendí que HTML, CSS y JavaScript deben trabajar en perfecta sincronización: si un ID en HTML no coincide exactamente con el nombre usado en CSS o JavaScript, nada funcionará correctamente. Las herramientas del navegador (especialmente Network y Consola) son imprescindibles para diagnosticar eficientemente.

Para futuros proyectos, aplicaré estas prácticas: mantendré una estructura clara de carpetas, usaré nombres consistentes en minúsculas, probaré cambios uno por uno en lugar de hacer correcciones masivas, mantendré la Consola abierta mientras desarrollo, y documentaré cada paso importante del proceso. Esto evitará muchos errores y hará que sea más fácil depurar cuando algo no funcione correctamente.

El proceso de "caza errores" fue valioso porque me enseñó a pensar como un desarrollador que debe diagnosticar y resolver problemas sistemáticamente, no solo escribir código inicial.


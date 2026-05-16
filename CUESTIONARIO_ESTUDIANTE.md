# Cuestionario de la Actividad 10: “Caza errores”

## Datos del estudiante

- Nombre completo: Yesica Velez
- Grupo: 01
- Fecha: 12/05/2026
- Nombre del proyecto revisado: ACTIVIDAD10_BAR-MAIN

---

# Parte A. Reconocimiento de sintaxis y estructura HTML

Responde con tus propias palabras. Cuando sea necesario, copia el fragmento de código corregido.

## 1. Estructura básica

¿Cuáles son las partes mínimas que debe tener un archivo HTML para que el navegador lo interprete correctamente?

**Respuesta:**
Un archivo HTML mínimo debe incluir:
- `<!DOCTYPE html>` para indicar que es HTML5.
- `<html lang="es">` como etiqueta raíz.
- `<head>` con metadatos como `<meta charset="UTF-8">`, `<meta name="viewport" content="width=device-width, initial-scale=1.0">` y `<title>`.
- `<link rel="stylesheet" href="css/styles.css">` si se usa CSS externo.
- `<body>` con el contenido visible, seguido de `</body>` y `</html>`.

Ejemplo:

```html
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Origen Bar de Autor</title>
  <link rel="stylesheet" href="css/styles.css">
</head>
<body>
  <!-- Contenido aquí -->
</body>
</html>
```

---

## 2. Etiquetas y cierre correcto

Explica qué puede ocurrir en una página web cuando una etiqueta HTML queda mal cerrada o mal anidada.

**Respuesta:**
Una etiqueta mal cerrada o mal anidada puede romper la estructura del documento. El navegador puede mostrar contenido fuera de lugar, los estilos pueden no aplicarse correctamente y algunos elementos pueden desaparecer o comportarse de forma extraña.

---

## 3. Rutas de archivos

En el proyecto, algunos recursos no cargan correctamente. Explica qué es una ruta de archivo y por qué una ruta incorrecta puede impedir que aparezca una imagen, un estilo o un script.

**Respuesta:**
Una ruta de archivo es la dirección que indica dónde se encuentra un recurso dentro del proyecto. Si la ruta no coincide con la ubicación real, el navegador no encontrará el recurso y el archivo no se cargará.

---

## 4. Enlace de CSS

Observa este fragmento:

```html
<link rel="stylesheet" href="css/style.css">
```

Si el archivo real se llama `styles.css`, ¿cuál es el error y cómo se corrige?

**Respuesta:**
El error es el nombre del archivo en el atributo `href`. Debe corregirse a:

```html
<link rel="stylesheet" href="css/styles.css">
```

---

## 5. Atributos HTML

Explica para qué sirven los atributos `src`, `href`, `id`, `class` y `alt`.

**Respuesta:**
- `src`: indica la ubicación de un recurso, por ejemplo en `<img>` o `<script>`.
- `href`: indica la dirección de un enlace `<a>` o de un archivo CSS en `<link>`.
- `id`: identifica de forma única un elemento.
- `class`: agrupa elementos que comparten estilos o comportamiento.
- `alt`: proporciona texto alternativo para imágenes.

---

# Parte B. Reconocimiento de errores frecuentes en CSS

## 6. Selectores CSS

¿Cuál es la diferencia entre un selector de clase y un selector de identificador?

Incluye un ejemplo de cada uno.

**Respuesta:**
Un selector de clase se escribe con `.` y puede aplicarse a varios elementos. Un selector de identificador se escribe con `#` y debe ser único en la página.

Ejemplo de clase:

```css
.menu-card {
  border: 1px solid var(--line);
}
```

Ejemplo de identificador:

```css
#reservas {
  padding: 40px 0;
}
```

---

## 7. Clases mal escritas

Si en HTML aparece:

```html
<div class="hero-contnet">
```

pero en CSS aparece:

```css
.hero-content {
  max-width: 600px;
}
```

¿Qué problema se genera y cómo se corrige? 

**Respuesta:**
El problema es que el elemento no recibe el estilo porque la clase está escrita de forma diferente en el HTML. Se corrige usando el mismo nombre en ambos lugares: `hero-content`.


---

## 8. Propiedades inválidas

Observa este fragmento:

```css
.menu-grid {
  display: grips;
}
```

¿Qué error tiene y cuál debe ser la corrección?

**Respuesta:**
El valor `grips` no es válido para la propiedad `display`. La corrección es usar `grid`:

```css
.menu-grid {
  display: grid;
}
```


---

## 9. Variables CSS

Observa este fragmento:

```css
.primary {
  background: linear-gradient(135deg, var(--dorado), var(--coral));
}
```

Si la variable `--dorado` no existe, ¿qué efecto puede tener en el diseño? ¿Cómo lo diagnosticarías?

**Respuesta:**
Si `--dorado` no está definida, el gradiente no podrá calcularse correctamente y el estilo quedará incompleto. Para diagnosticarlo, uso las herramientas del navegador y verifico en el panel de CSS si la variable existe en `:root` y si hay algún error en su nombre.


---

## 10. Diseño responsive

¿Qué función cumple una media query en CSS? Explica qué error tiene este ejemplo:

```css
@media (max-wdith: 760px) {
  .menu-grid {
    grid-template-columns: 1fr;
  }
}
```

**Respuesta:**
Una media query permite aplicar estilos diferentes según el tamaño de la pantalla. El error del ejemplo es que `max-width` está mal escrito como `max-wdith`, por lo que la regla no se aplica.


---

# Parte C. Diagnóstico técnico

## 11. Herramientas del navegador

Menciona tres herramientas o pestañas del navegador que puedes usar para diagnosticar errores y explica para qué sirve cada una.

**Respuesta:**
1. Network/Red: permite ver si los archivos se cargan correctamente y detectar errores 404.
2. Console/Consola: muestra errores y advertencias de JavaScript, y permite ejecutar comandos para probar soluciones.
3. Elements/Elementos: permite inspeccionar el HTML y CSS, ver los selectores aplicados y modificar estilos en vivo.



---

## 12. Error 404

¿Qué significa que en la pestaña Network/Red aparezca un error 404 al cargar un archivo CSS, JS o una imagen?

**Respuesta:**
Un error 404 significa que el recurso solicitado no se encontró en el servidor. Esto puede deberse a una ruta incorrecta, un nombre de archivo mal escrito o que el archivo no exista en la ubicación especificada. En el caso de un archivo CSS, JS o una imagen, esto hará que esos recursos no se carguen correctamente, lo que puede afectar la apariencia y funcionalidad de la página web.


---

## 13. Consola del navegador

¿Para qué sirve la consola del navegador durante la corrección de un proyecto web?

**Respuesta:**
La consola del navegador es una herramienta esencial para la corrección de proyectos web porque nos permite ver los errores de JavaScript, mensajes de depuración y advertencias que pueden afectar el funcionamiento de la página. Además, nos permite probar cambios en el código en tiempo real, lo que facilita la identificación y solución de problemas sin tener que modificar los archivos originales cada vez. Es especialmente útil para detectar errores que no son evidentes a simple vista, como problemas de lógica en el código o conflictos entre scripts.


---

## 14. Método de corrección

¿Por qué no es recomendable corregir todos los errores al mismo tiempo sin probar cada cambio?

**Respuesta:**
Corregir todos los errores al mismo tiempo sin probar cada cambio puede generar confusión y dificultar la identificación de qué corrección solucionó un problema específico. Si se hacen múltiples cambios a la vez, es posible que se introduzcan nuevos errores o que no se pueda determinar cuál de las correcciones fue efectiva. Probar cada cambio de manera incremental permite verificar que cada corrección funcione correctamente antes de pasar a la siguiente, lo que facilita el proceso de depuración y garantiza que el proyecto se vaya mejorando de manera ordenada y eficiente.


---

# Parte D. Documentación y buenas prácticas

## 15. Bitácora técnica

¿Qué información debe contener una buena bitácora de errores?

**Respuesta:**
Una buena bitácora de errores debe contener la siguiente información:
1. Descripción del error: una explicación clara y concisa de lo que está mal.
2. Ubicación del error: el archivo y la línea de código donde se encuentra el error
3. Causa del error: una breve explicación de por qué ocurre el error.
4. Solución aplicada: una descripción de cómo se corrigió el error, incluyendo el código
corregido.
5. Fecha y hora: el momento en que se identificó y corrigió el error.
6. Herramientas utilizadas: las herramientas del navegador o software que se usaron para diagnost
icar y corregir el error.
7. Resultados: una nota sobre si la corrección funcionó o si se necesitan ajustes



---

## 16. Buenas prácticas

Escribe cinco buenas prácticas que aplicarías en tus próximos proyectos HTML y CSS para evitar errores similares.

**Respuesta:**

1. Verificar todas las rutas de archivos: Asegurarme de que las rutas a CSS, JS e imágenes sean correctas y usen la extensión correcta (.svg, .jpg, .png, etc.).
2. Mantener consistencia entre HTML y CSS: Escribir nombres de clases e IDs claramente en HTML y asegurarme de que coincidan exactamente con los selectores en CSS.
3. Revisar la sintaxis regularmente: Usar las herramientas del navegador (Consola y Elements) para detectar errores temprano, no al final del proyecto.
4. Usar nombres descriptivos y organizados: Nombrar archivos, carpetas, clases e IDs de manera clara y en minúsculas para evitar confusiones.
5. Probar cambios incrementalmente: Realizar cambios pequeños en el código y probarlos inmediatamente antes de continuar, evitando corregir todo al mismo tiempo.

---

## 17. Reflexión final

Después de corregir el proyecto, responde:

- ¿Qué error fue el más difícil de encontrar?
- ¿Qué aprendiste sobre la relación entre HTML, CSS y JavaScript?
- ¿Qué harías diferente al crear tu próximo proyecto web?

**Respuesta:**

- **Error más difícil de encontrar:** El error de la extensión del logo (cambiar .jpg por .svg) fue el más difícil porque visualmente no mostraba un error claro en la consola. Solo al revisar la pestaña Network del navegador pude confirmar que el archivo no se estaba cargando correctamente.

- **Aprendizaje sobre HTML, CSS y JavaScript:** Comprendí que estos tres lenguajes trabajan juntos de manera dependiente. HTML define la estructura, CSS da el estilo, y JavaScript proporciona interactividad. Un error pequeño en uno afecta al funcionamiento de todos. Además, aprendí que las rutas de archivo y los nombres de clases/IDs deben coincidir perfectamente para que todo funcione correctamente.

- **Diferente en próximos proyectos:** Usaría una estructura de carpetas más clara desde el inicio, revisar la consola del navegador mientras desarrollo (no solo al final), documentar cada cambio que hago, y probar frecuentemente en diferentes tamaños de pantalla para asegurarme de que el responsive design funciona correctamente.

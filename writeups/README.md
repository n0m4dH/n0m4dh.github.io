# Write-ups — n0m4dH

Este directorio contiene las publicaciones técnicas personales. Cada artículo se publica como una página HTML independiente, enlazada desde la sección Write-ups de la página principal.

## Nueva entrada

1. Crear un archivo `YYYY-MM-DD-titulo.html` en este directorio. Usar una URL estable y no reutilizar nombres.
2. Redactar el artículo, incluyendo fecha, contexto del laboratorio autorizado, procedimiento, resultados verificables, lecciones aprendidas y referencias cuando corresponda. Sanear evidencias, secretos, identificadores y datos de terceros.
3. En `../index.html`, añadir una tarjeta con la clase `post-card` en el elemento `#post-list`, en orden cronológico inverso. La tarjeta debe contener la fecha, el título, un resumen y el enlace al nuevo archivo. El estado vacío se oculta automáticamente al existir una tarjeta.
4. Verificar los enlaces y revisar el contenido antes de publicar.

Ejemplo de marcado de una tarjeta (plantilla, no entrada publicada):

```html
<article class="post-card">
  <time datetime="YYYY-MM-DD">YYYY-MM-DD</time>
  <h3><a href="writeups/YYYY-MM-DD-titulo.html">Título del artículo</a></h3>
  <p>Resumen del contenido.</p>
  <a class="text-link" href="writeups/YYYY-MM-DD-titulo.html">Leer write-up →</a>
</article>
```

Cada entrada debe indicar el idioma del artículo. Para mantener los artículos visualmente coherentes, adaptar los estilos de la página principal y añadir un enlace de regreso a `../index.html#writeups`. No es necesario instalar un CMS.

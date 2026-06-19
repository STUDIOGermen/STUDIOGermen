# GERMEN - web para GitHub Pages

## Publicar

1. Extrae primero el ZIP en una carpeta normal. No subas archivos directamente desde la vista interna del ZIP de Windows.
2. Sube `index.html`, `.nojekyll` y la carpeta completa `assets` a la raiz de tu repositorio.
3. En GitHub, abre `Settings > Pages`.
4. Elige `Deploy from a branch`, la rama `main` y la carpeta `/ (root)`.

## Contenido actual

- La portada contiene 30 posiciones en la ruleta: una imagen activa por proyecto y el resto quedan vacías para futuros proyectos.
- Los huecos vacíos son visibles; al hacer clic muestran el aviso `Estará en el futuro`.
- Las imágenes optimizadas están dentro de `assets/portfolio`.
- `assets/portfolio/SOURCE-MANIFEST.txt` indica el archivo original utilizado para cada imagen.
- Los títulos, descripciones, materiales y años se editan al final de `index.html`, dentro de `const projects`.
- Los textos generales y enlaces de contacto están directamente en el HTML.
- El Archivo tiene tarjetas animadas: entrada con movimiento, imagen con deriva sutil, giro 3D al pasar el cursor y texto de proyecto en la parte trasera.

En la portada, pasar el cursor por una miniatura muestra una sola imagen de fondo. Un clic abre directamente su ficha de producto.

`GERMEN.Studio™` abre una segunda portada clara mediante `#studio`, con una selección de proyectos dispuesta en arco. La portada principal entra con una explosión radial y Studio conserva su animación en abanico.

Los enlaces reaccionan al clic izquierdo del ratón con el verde original del logo y un breve brillo; la sección abierta mantiene su enlace destacado.

## Fichas de producto

- Cada miniatura abre la ficha del proyecto al que pertenece mediante `#producto-01`, `#producto-02`, etc.
- ARC01, Waterloo, Marcel, Lux Stelar y Daysea usan laminas estaticas de producto, sin animacion ni giro.
- Waterloo contiene dos laminas seguidas dentro de la misma ficha.
- En las fichas de producto hay un logo fijo arriba a la derecha; al pasar el cursor se abre un panel con GERMEN, Archivo e Info, cada uno con sus subapartados.
- Dentro de `const projects` puedes cambiar `description`, `gallery` y `kickstarter` para cada pieza.
- `gallery` admite tantas rutas de imagen como necesites.
- Deja `kickstarter` vacío (`''`) para ocultar el botón de Kickstarter.
- El logo de `assets/logo-germen.png` aparece en las páginas interiores y se anima al abrir la web.

La web no necesita framework, compilacion ni dependencias.

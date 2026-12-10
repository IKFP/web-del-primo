# Casa en Orden

Abre `index.html` para ver la web. Es una propuesta en español para un negocio ficticio de electricidad y fontanería a domicilio.

## Cambios según las issues

| Issues | Cambio |
| --- | --- |
| #1–#4 | Nombre, cabecera, navegación y portada con acceso al presupuesto. La hoja externa usa una paleta verde, crema y lima. |
| #5–#8 | Servicios agrupados, presentación, horario de atención y precios de ejemplo. |
| #9–#12 | Galería, página de consejos, cinco preguntas frecuentes y proceso de trabajo. |
| #13–#17 | Cobertura y correo ficticios, formulario simulado, pie compartido en estructura y estilos, enlace para subir y campaña preventiva. |
| #18 | Jerarquía de encabezados, textos alternativos, foco visible, etiquetas de formulario, tablas con encabezados y diseño flexible. |

Flexbox deja pasar los bloques a la siguiente línea cuando falta espacio. Grid ajusta la cantidad de imágenes por fila. El enlace «Volver arriba» queda en el flujo del pie para evitar superposiciones. El formulario usa la validación del navegador. Los campos carecen de atributo `name`, así que sus valores no se incluyen en la URL de confirmación.

El nombre, los precios, el horario, la cobertura y el correo son de ejemplo. Se usó ChatGPT para el diseño, los textos y el código, e ImageGen para las imágenes ilustrativas de portada y galería.

Esta carpeta es una propuesta para revisar. Antes de integrar en el repositorio de clase, coordina las secciones con quienes trabajan en las issues afectadas.

## Comprobaciones

Probado en Chromium con ventanas de 1440, 390 y 320 píxeles. En los tres tamaños se verificó que no hay desplazamiento horizontal, que cargan las imágenes, que los enlaces internos tienen destino y que el formulario valida los campos y llega a la confirmación sin introducir datos en la URL. Las capturas de portada a 1440 y 390 píxeles están en `capturas/`.

# Altura Cowork

Landing page para Altura Cowork, un espacio de trabajo colaborativo diseñado para conectar profesionales, emprendedores y equipos de trabajo.

El proyecto busca presentar los servicios, espacios y beneficios del coworking mediante una página web moderna, accesible y adaptable a diferentes dispositivos.

## Objetivo del proyecto

Construir una landing page utilizando HTML5 y CSS3 tradicional, aplicando buenas prácticas de desarrollo web, organización del código, accesibilidad y diseño responsive.

## Tecnologías utilizadas

- HTML5: estructura y contenido semántico.
- CSS3: estilos visuales y diseño responsive.
- Git: control de versiones.
- GitHub: almacenamiento y seguimiento del proyecto.

## Estructura del proyecto

```text
altura-cowork/
│
├── index.html
│
├── css/
│   └── styles.css
│
└── README.md
```

## Avances del desarrollo

### Paso 1. Estructura HTML inicial

Se creó la estructura básica del documento HTML5.

Elementos implementados:

- Declaración del documento HTML5.
- Configuración del idioma español.
- Configuración de caracteres UTF-8.
- Configuración de viewport para dispositivos móviles.
- Título de la página.
- Vinculación de la hoja de estilos CSS.
- Estructura semántica inicial con `header`, `main`, `section` y `footer`.

### Paso 2. Encabezado y navegación

Se construyó el encabezado principal de la página.

Elementos implementados:

- Logotipo textual Altura.
- Menú de navegación.
- Lista de enlaces internos.
- Botón de reserva.
- Uso de etiquetas semánticas `nav`, `ul` y `li`.
- Identificación de enlaces mediante atributos `href`.

### Paso 3. Sección Hero

Se construyó la sección principal de presentación de Altura Cowork.

Elementos implementados:

- Título principal mediante la etiqueta `h1`.
- Texto introductorio y descripción del servicio.
- Botón de navegación hacia los espacios disponibles.
- Imagen representativa del coworking.
- Texto alternativo `alt` para mejorar la accesibilidad.
- Organización del contenido mediante contenedores `div`.

### Paso 4. Sección Nosotros

Se agregó una sección informativa para presentar la identidad y propuesta de valor de Altura Cowork.

Elementos implementados:

- Subtítulo de presentación.
- Título secundario mediante la etiqueta `h2`.
- Párrafo descriptivo del servicio.
- Enlace de navegación hacia la futura sección de reservas.
- Organización del contenido mediante un contenedor `div`.

Se mantiene la jerarquía de encabezados HTML utilizando un único `h1` principal y encabezados `h2` para las demás secciones.

### Paso 5. Sección de espacios

Se creó una sección para presentar los diferentes espacios disponibles en Altura Cowork.

Elementos implementados:

- Tres tarjetas de espacios.
- Espacio compartido.
- Oficina privada.
- Sala de reuniones.
- Imágenes descriptivas con atributos `alt`.
- Etiquetas semánticas `article` para organizar cada tarjeta.
- Jerarquía de encabezados mediante etiquetas `h2` y `h3`.

### Paso 6. Preguntas frecuentes

Se implementó una sección de preguntas frecuentes para resolver las dudas habituales de los usuarios.

Elementos implementados:

- Cuatro preguntas relacionadas con los servicios.
- Respuestas descriptivas.
- Etiqueta `details` para crear elementos desplegables.
- Etiqueta `summary` para identificar cada pregunta.
- Interacción nativa de HTML sin utilizar JavaScript.

### Paso 7. Sección de testimonios

Se agregó una sección para presentar experiencias y opiniones de clientes de Altura Cowork.

Elementos implementados:

- Tres tarjetas de testimonios.
- Opiniones de clientes.
- Nombre y profesión de cada persona.
- Etiqueta `blockquote` para representar las citas.
- Etiqueta `article` para organizar cada testimonio.
- Encabezados `h3` para identificar a los autores.

### Paso 8. Formulario de reservas

Se implementó un formulario para que los visitantes puedan solicitar espacios de trabajo.

Elementos implementados:

- Campo de nombre completo.
- Campo de correo electrónico.
- Selector de tipo de espacio.
- Campo para seleccionar fecha.
- Etiquetas `label` asociadas a sus respectivos campos mediante `for` e `id`.
- Atributo `required` para establecer campos obligatorios.
- Botón de envío del formulario.
- Validaciones nativas del navegador mediante HTML.

### Paso 9. Newsletter y Footer

Se completó la estructura HTML principal de la landing page.

Elementos implementados:

- Sección de suscripción al newsletter.
- Campo de correo electrónico con validación HTML.
- Botón de suscripción.
- Footer con identidad de marca.
- Enlaces de navegación internos.
- Información de contacto y ubicación.
- Organización del pie de página mediante contenedores.

### Paso 10. Variables y estilos generales CSS

Se creó la base de estilos globales para Altura Cowork.

Elementos implementados:

- Variables CSS mediante `:root`.
- Paleta de colores de la marca.
- Tipografía general.
- Reset CSS para eliminar márgenes y rellenos predeterminados.
- Uso de `box-sizing: border-box`.
- Desplazamiento suave mediante `scroll-behavior`.
- Estilos generales para imágenes, enlaces y listas.
- Contenedor reutilizable con ancho máximo.

### Paso 11. Encabezado, botones y Hero

Se implementaron los primeros estilos de las secciones principales.

Elementos implementados:

- Encabezado con distribución mediante Flexbox.
- Navegación horizontal.
- Estilos para el logotipo.
- Botones principales con efectos hover.
- Hero organizado en dos columnas.
- Imagen adaptable mediante `object-fit`.
- Espaciados, colores y bordes redondeados.

### Paso 12. Diseño de secciones y tarjetas

Se desarrollaron los estilos visuales de las secciones informativas.

Elementos implementados:

- Estilos generales para las secciones.
- Diseño de tarjetas mediante CSS Grid.
- Tres columnas para espacios y testimonios.
- Efectos hover en las tarjetas.
- Sombras mediante `box-shadow`.
- Bordes redondeados con `border-radius`.
- Organización de preguntas frecuentes.
- Espaciados mediante `padding`, `margin` y `gap`.

### Paso 13. Formularios y Footer

Se desarrollaron los estilos visuales de los formularios y el pie de página.

Elementos implementados:

- Diseño del formulario de reservas.
- Estilos para campos de texto y listas desplegables.
- Estados visuales de los campos mediante `:focus`.
- Diseño del formulario de newsletter con Flexbox.
- Organización del footer mediante CSS Grid.
- Efectos hover en los enlaces.
- Uso de variables CSS para mantener la identidad visual.

### Paso 14. Diseño Responsive

Se adaptó la página a diferentes tamaños de pantalla mediante Media Queries.

Elementos implementados:

- Adaptación para computadores, tabletas y celulares.
- Breakpoints de 992px, 768px y 480px.
- Reorganización del encabezado y la navegación.
- Adaptación del Hero mediante Flexbox.
- Cambio de columnas en las tarjetas mediante CSS Grid.
- Adaptación de formularios y footer.
- Ajustes de espaciado y tipografía para pantallas pequeñas.

### Paso 15. Accesibilidad y revisión final

Se incorporaron mejoras de accesibilidad y se revisaron los elementos principales del sitio.

Elementos implementados:

- Indicadores de navegación mediante teclado.
- Estados visuales con `:focus-visible`.
- Respeto por la preferencia de movimiento reducido.
- Revisión de etiquetas semánticas HTML.
- Verificación de textos alternativos en imágenes.
- Revisión de etiquetas asociadas a campos de formularios.

## Secciones previstas

La landing page contará con las siguientes secciones:

1. Encabezado y navegación.
2. Hero o presentación principal.
3. Nosotros.
4. Espacios disponibles.
5. Preguntas frecuentes.
6. Testimonios.
7. Formulario de reservas.
8. Boletín de noticias.
9. Pie de página.

## Decisiones técnicas

- Se utiliza HTML semántico para mejorar la organización y comprensión del contenido.
- Se emplean enlaces internos para facilitar la navegación entre secciones.
- Se separan los archivos HTML y CSS para mantener el código organizado.
- Se utiliza CSS tradicional, sin frameworks.
- Se prioriza la accesibilidad y la adaptación a diferentes tamaños de pantalla.

## Control de versiones

El desarrollo se organiza mediante commits progresivos para registrar cada etapa del proyecto.

## Características del proyecto

- Página web de coworking.
- Navegación entre secciones.
- Presentación de espacios disponibles.
- Preguntas frecuentes interactivas mediante HTML.
- Sección de testimonios.
- Formulario de reservas con validación HTML.
- Formulario de suscripción al newsletter.
- Diseño adaptable a dispositivos móviles.
- Mejoras de accesibilidad.

## Tecnologías utilizadas

- HTML5.
- CSS3.
- Flexbox.
- CSS Grid.
- Media Queries.
- Variables CSS.
- Git y GitHub.

## Diseño Responsive

Se utilizaron tres puntos de interrupción:

- 992px: adaptación para tabletas.
- 768px: adaptación para celulares.
- 480px: adaptación para celulares pequeños.

## Accesibilidad

Se implementaron:

- Etiquetas semánticas HTML.
- Textos alternativos en imágenes.
- Etiquetas asociadas a los campos de formularios.
- Indicadores de navegación mediante teclado.
- Estados `:focus-visible`.
- Preferencia de movimiento reducido.

## Ejecución del proyecto

1. Clonar el repositorio.
2. Abrir la carpeta del proyecto.
3. Abrir el archivo index.html en un navegador.

## Limitaciones

Los formularios cuentan con validación nativa de HTML, pero no tienen conexión con un backend ni almacenan información.

## Repositorio

https://github.com/selenwing-wq/altura-cowork
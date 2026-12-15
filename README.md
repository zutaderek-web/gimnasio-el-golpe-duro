# Gimnasio El Golpe Duro — Sitio Web (PA3)

Proyecto web integrador desarrollado con **HTML5 y CSS3 puro** (sin JavaScript) para el **Producto Académico 3 (PA3)** del curso **Desarrollo Web / Programación Web** en **ISIL**[cite: 1, 2].

## Información académica
* **Proyecto:** Gimnasio El Golpe Duro (empresa ficticia en Lima enfocada en fuerza, boxeo y entrenamiento funcional)[cite: 1, 2]
* **Estudiante:** Derek Dustin Zuta Fernandez[cite: 1]
* **Docente:** Jorge Eduardo Rebaza Chumacero[cite: 1]
* **NRC / Sección:** 1668[cite: 1]
* **Institución:** ISIL[cite: 1]
* **Fecha:** 3 de noviembre de 2026[cite: 1]

## Objetivo del proyecto
Desarrollar un sitio web multipágina, adaptable (*responsive*) y visualmente coherente aplicando estructura semántica, navegación, formularios, tablas, contenido multimedia, posicionamiento, transiciones, filtros y animaciones CSS.

Como extra resuelto únicamente con HTML y CSS, incluye modales de acceso, registro y suscripción a planes (**Básico**, **Boxeo**, **Pro** y **Élite**) mediante la pseudoclase `:target`, selección de planes con `input[type="radio"]` y `:checked`, y validaciones nativas de HTML5 (demostración de interfaz en el cliente, sin backend ni persistencia real en servidor).

## Estructura del proyecto

```text
proyecto-web/
├── index.html
├── nosotros.html
├── contacto.html
├── css/
│   └── style.css
└── img/
    ├── nosotros.jpg
    ├── banner.jpg
    ├── coaches.jpg
    ├── maquinas.jpg
    └── comunidad.jpg
## Páginas y funcionalidades

### `index.html` (Inicio)
* Cabecera `sticky` con logotipo y menú de navegación.
* Banner principal con titular, descripción y llamado a la acción (*CTA*).
* Presentación del gimnasio y tarjetas de servicios (**Musculación**, **Boxeo**, **Funcional** y **Nutrición**).
* Planes de suscripción (**Básico** S/ 79/mes, **Boxeo** S/ 99/mes, **Pro** S/ 119/mes y **Élite** S/ 169/mes).
* Barra lateral (`<aside>`) con horarios y consejo del día.
* Sección multimedia con video de YouTube integrado, pie de página y botón flotante de WhatsApp.

### `nosotros.html` (Nosotros)
* Historia del gimnasio e imagen institucional con atributo `alt`.
* Misión y visión.
* Valores corporativos en lista desordenada (`<ul>`) y proceso de trabajo en lista ordenada (`<ol>`).
* Sección *¿Por qué elegirnos?* con fotografías de coaches, máquinas y comunidad.

### `contacto.html` (Contacto)
* Datos de contacto y formulario con `<label>`, `<input>`, `<select>` y `<textarea>`, validación nativa (`required`, `type="email"`, `minlength`) y estilos `:focus`.
* Tabla de tarifas estructurada con `<thead>` y `<tbody>`.
* Mapa interactivo de Google Maps y botón flotante de WhatsApp.

### Elementos compartidos
* Cabecera `sticky`, menú de navegación, `<footer>`, botón flotante de WhatsApp y ventanas de acceso/suscripción (`:target`).

## Recursos HTML5 y CSS3 destacados
* **Semántica HTML5:** `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<aside>` y `<footer>`.
* **Estilos y variables (`css/style.css`):** reseteo con `box-sizing: border-box`, variables personalizadas en `:root` y media query `@media (max-width: 768px)`.
* **Maquetación adaptable:** CSS Grid y Flexbox.
* **Posicionamiento CSS:** `static`, `relative`, `absolute`, `fixed` y `sticky`.
* **Efectos y animaciones:** `:hover`, `:focus`, `:target`, `:checked`, `transition`, `transform` (`scale()`, `translate()`), `opacity`, `grayscale()` y `@keyframes`.

## Pruebas y validación
* Validación de estructura, rutas relativas, etiquetas semánticas, atributos `alt`, listas `<ul>`/`<ol>`, propiedades CSS y ausencia de JavaScript (sin etiquetas `<script>` ni atributos `on*`).
* Comprobación visual en Chromium tanto en escritorio (`1280 px`) como en móvil (`390 px`), verificando la carga de recursos externos con conexión a Internet (Google Fonts, Font Awesome, video de YouTube y Google Maps).

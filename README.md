# Proyecto ElectroHouse

Sitio web estático con **5 secciones** (Inicio, Galería, Tienda, Sobre nosotros, Contacto).

## Tecnologías
- HTML5 semántico
- CSS3 (estilos/estilo.css) — compilado desde **SASS** (estilos/estilo.scss)
- Bootstrap 5 (CDN) para grillas y componentes (navbar/carrusel, utilidades responsive)

## SEO y Accesibilidad
- Metatags por página (title, description, viewport, canonical, Open Graph).
- `robots.txt` y `sitemap.xml` incluidos.
- Imágenes con `alt` y `loading="lazy"`, enlaces con `aria-current`, *skip link* a `<main>`, y manejo de `prefers-reduced-motion`.

## Responsive
- Grids y Flexbox nativos + utilidades de Bootstrap.
- Sin overflow-x, medios fluidos (`img, video, iframe { max-width: 100% }`).

## Animaciones
- Transiciones y `@keyframes fadeInUp` sutiles (respetan *reduced motion*).

## Cómo correrlo localmente
1. Clonar o descargar el repo.
2. Abrir `index.html`.

## Publicación
- Subir todo el contenido a tu hosting (InfinityFree, 000webhost, etc.).
- El archivo de entrada es **index.html**.
- Revisar rutas relativas de imágenes y hojas de estilo después de subir.
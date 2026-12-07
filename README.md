# Amores de Época · SPA SEO sobre novelas de amor históricas

Single Page Application (SPA) sobre **novelas de amor históricas** (romance de época), desarrollada para la actividad *COM-317 Posicionamiento y Optimización Web* y optimizada para SEO tradicional, SEO técnico, SEO semántico y uso de IA generativa.

🔗 **Web publicada:** `https://TU-USUARIO.github.io/NOMBRE-DEL-REPOSITORIO/` *(sustituir por la URL real)*

## Contenido de la SPA

La navegación funciona por *hash* (`#/novelas`, `#/epocas`…) sin recargar la página. El router actualiza en cada vista el `title`, la meta description, las etiquetas Open Graph y Twitter, el canonical y el `h1`.

| Vista | Ruta | Contenido |
|---|---|---|
| Inicio | `#/` | Resumen, definición, características, subgéneros y datos clave |
| Novelas | `#/novelas` | 5 novelas con filtro por época y tabla comparativa |
| Épocas | `#/epocas` | Regencia, época victoriana y Edad Media |
| Preguntas | `#/preguntas` | 5 preguntas frecuentes en formato P/R |
| Contacto | `#/contacto` | Correo de contacto |

## Requisitos de la actividad

### 1. SEO On-Page (`<head>`)
- Title de 57 caracteres con la keyword principal
- Meta description de 159 caracteres con CTA
- Meta keywords, meta robots y canonical
- Favicons y Apple Touch Icon
- Etiquetas Open Graph y Twitter Card

### 2. Contenido SEO estructurado
- Un único `<h1>` alineado con el title
- `<h2>` y `<h3>` con palabras clave secundarias
- Estructura semántica (`main`, `section`, `article`, `figure`, `nav`)
- 9 imágenes con atributo `alt` descriptivo, nombres de archivo descriptivos, `width`/`height` y carga diferida
- Listas, lista numerada, lista de definiciones y tabla comparativa

### 3. SEO técnico y datos estructurados (JSON-LD)
- `Organization`, `WebSite`, `Article`, `ItemList` de `Book` y `FAQPage` (5 preguntas, coincidentes con las visibles)
- `robots.txt` y `sitemap.xml`

### 4. Accesibilidad y buenas prácticas
- Navegación clara (menú, migas de pan y menú en el pie) y enlaces internos funcionales
- Enlace "Saltar al contenido", `aria-current`, `aria-pressed` y región `aria-live`
- Gestión del foco al cambiar de vista
- Contraste por encima de 4,5:1 y respeto de `prefers-reduced-motion`

### 5. Integración de IA
- Tabla comparativa de datos estructurados (autora, año, época, tono)
- Preguntas y respuestas en formato P/R
- Datos concretos y verificables (años de publicación, periodos históricos)
- Resumen rápido para asistentes de IA, pasos numerados y `llms.txt`

## Estructura del proyecto

```
├── index.html
├── robots.txt
├── sitemap.xml
├── llms.txt
├── README.md
└── img/
    ├── favicon.ico, favicon-16x16.png, favicon-32x32.png
    ├── apple-touch-icon.png, icon-192.png
    ├── og-image.jpg
    └── portadas y épocas (.jpg)
```

## Tecnologías

- HTML5, CSS3 y JavaScript sin dependencias de compilación
- [Bootstrap 5.3](https://getbootstrap.com/) (cargado desde CDN)

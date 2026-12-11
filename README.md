# Propuesta Malbec

Propuesta de rediseño del sitio web de Malbec S.A., empresa chilena de mantención técnica de edificios (climatización, electricidad, sistemas de incendio, prevención de riesgos y repuestos).

Es una **demostración**: no es el sitio oficial, que está en [malbec.cl](https://malbec.cl/sitio/index.php). Cada página lo indica en su título y en un aviso arriba, los formularios están desactivados y `robots.txt` pide a los buscadores no indexar el sitio.

## Cómo verlo

Es un sitio estático, sin dependencias ni paso de compilación. Para verlo en tu computador, abre `index.html` en el navegador o sírvelo desde la carpeta del proyecto:

```bash
python3 -m http.server 8000
```

y abre <http://localhost:8000>.

## Estructura

| Archivo | Contenido |
| --- | --- |
| `index.html` | Inicio |
| `mision.html`, `vision.html`, `valores.html`, `politica-calidad.html`, `historia.html`, `certificaciones.html` | Nosotros |
| `servicios.html`, `climatizacion.html`, `electricidad.html`, `incendios.html`, `prevencion.html`, `repuestos.html` | Servicios |
| `areas-de-accion.html`, `sucursales.html`, `contactenos.html`, `soporte.html`, `trabaja-con-nosotros.html` | Otras páginas |
| `tokens.css` | Variables de diseño: colores, tipografías, espaciados |
| `base.css` | Estilos base de los elementos HTML |
| `styles.css` | Tema y componentes del sitio |
| `img/` | Logo y fotografías |

Cada página carga los tres CSS en este orden: `tokens.css`, `base.css`, `styles.css`.

## Recursos externos

- Tipografías: Chakra Petch, IBM Plex Sans e IBM Plex Mono, desde Google Fonts.
- Las fotos de `index.html` (Dietmar Rabich) y de `areas-de-accion.html` (Tyler Frew MD) se cargan desde Wikimedia Commons, con licencia CC BY-SA 4.0. Cada página da el crédito en su pie.

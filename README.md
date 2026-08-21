# Freelance Web — Landing Page

Landing page para servicios de diseño web freelance. Sitio estático (HTML + Tailwind CDN), listo para desplegar en Vercel sin configuración adicional.

## Estructura

- `index.html` — página principal
- `privacidad.html`, `aviso-legal.html`, `cookies.html` — páginas legales
- `DESIGN.md` — sistema de diseño (colores, tipografía, espaciado)
- `screen.png` — captura de referencia del diseño original

## Desarrollo local

No requiere Node ni build. Sirve la carpeta con cualquier servidor estático, por ejemplo:

```bash
npx serve .
```

## Despliegue

Este repo está pensado para conectarse directamente a Vercel como proyecto estático (sin framework).

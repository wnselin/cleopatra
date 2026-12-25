# Clínica Cleopatra - Página de aterrizaje

[English](README.md) | [Русский](README.ru.md) | [Español](README.es.md)

![GitHub Pages](https://img.shields.io/github/deployments/wnselin/cleopatra/github-pages?label=GitHub%20Pages)
![License](https://img.shields.io/github/license/wnselin/cleopatra)
![Release](https://img.shields.io/github/v/release/wnselin/cleopatra)

Una página de aterrizaje limpia y rápida para la clínica de belleza y salud "Cleopatra" (Stary Oskol y Oriol, Rusia). Solo HTML y CSS, sin paso de compilación, sin frameworks de JavaScript ni dependencias.

**Sitio en vivo:** https://wnselin.github.io/cleopatra/

## Características

- Logotipo vectorial propio: un loto combinado con una línea de pulso, dibujado en SVG
- Fondo multicapa de estilo médico: degradado suave con un patrón sutil de cruces y una línea de pulso animada en la sección principal
- Iconos SVG en línea dibujados a mano con un estilo de trazo coherente (sin emoji)
- Lista editorial de servicios en lugar de una cuadrícula de tarjetas idénticas
- SEO completo: meta description, URL canónica, tarjetas Open Graph y Twitter con imagen de vista previa generada, datos estructurados JSON-LD (`MedicalClinic`), `robots.txt` y `sitemap.xml`
- Página `404.html` con el mismo estilo (GitHub Pages la usa automáticamente)
- Juego de favicons: SVG, ICO, PNG de respaldo y Apple touch icon
- Diseño adaptable, encabezado fijo, soporte de `prefers-reduced-motion`
- Los datos de contacto son marcadores de posición: sustitúyelos por datos reales antes de usar en producción

## Estructura del proyecto

```
cleopatra/
├── index.html              # Página principal
├── 404.html                # Página de error 404
├── style.css               # Todos los estilos
├── robots.txt              # Reglas para rastreadores
├── sitemap.xml             # Mapa del sitio
├── assets/
│   ├── logo-mark.svg       # Emblema del logotipo (loto + pulso)
│   ├── logo.svg            # Logotipo completo con texto
│   ├── favicon.svg         # Favicon vectorial
│   ├── favicon.ico         # Favicon clásico (16/32/48)
│   ├── favicon-32.png      # Favicon PNG de respaldo
│   ├── apple-touch-icon.png
│   ├── og-image.png        # Imagen para redes sociales (1200x630)
│   └── bg-pattern.svg      # Patrón de cruces del fondo
└── .github/workflows/
    └── deploy.yml          # Despliegue en GitHub Pages
```

## Ejecución local

No se necesitan herramientas de compilación. Abre `index.html` directamente en el navegador o sirve la carpeta:

```bash
python3 -m http.server 8080
# después abre http://localhost:8080
```

## Despliegue

Cada push a `main` activa el workflow de GitHub Actions que publica el sitio en GitHub Pages. Para activarlo en un fork: Settings del repositorio -> Pages -> Source: "GitHub Actions".

## Antes de producción

1. Sustituye los teléfonos de ejemplo (`tel:#`, `+7 (XXX) XXX-XX-XX`) por números reales.
2. Sustituye las direcciones de ejemplo ("ул. Улица") por direcciones reales.
3. Configura el enlace real de Telegram.
4. Actualiza la URL canónica, las URL de Open Graph, `robots.txt` y `sitemap.xml` si usas un dominio propio.
5. Actualiza en consecuencia el bloque JSON-LD en `index.html`.

## Licencia

[MIT](LICENSE) - Copyright (c) 2026 wnselin
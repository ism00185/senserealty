# sense. — Panama Real Estate

Sitio web estático (HTML + CSS + JS, sin frameworks ni dependencias) de **sense. Panama Real Estate**.
Estructura inspirada en un sitio inmobiliario de referencia; diseño, textos, ilustraciones y logo son propios.

**Páginas (5):** Inicio · Quiénes somos · Propiedades · Servicios · Contáctanos

## Ver la vista previa en GitHub Pages

1. Crea un repositorio nuevo en GitHub (por ejemplo `sense-panama`).
2. Sube todo el contenido de esta carpeta (los archivos `.html` deben quedar en la raíz del repositorio).
3. En el repositorio: **Settings → Pages → Build and deployment → Source: "Deploy from a branch"**,
   rama `main`, carpeta `/ (root)` → **Save**.
4. En 1–2 minutos el sitio queda en `https://TU-USUARIO.github.io/sense-panama/`. Ese es el enlace para tu socio.

Con la terminal:

```bash
cd sense-panama-real-estate
git init -b main && git add . && git commit -m "Sitio sense. Panama Real Estate"
git remote add origin https://github.com/TU-USUARIO/sense-panama.git
git push -u origin main
```

> Si el repositorio es privado, GitHub Pages requiere un plan que lo permita; si no, hazlo público mientras dure la revisión.

## Qué es contenido de ejemplo (reemplazar antes de publicar)

| Qué | Dónde |
|---|---|
| 14 propiedades, precios, zonas y fotos (ilustraciones SVG con etiqueta "Ejemplo") | `js/properties.js` |
| Cifras 100+ / 200+ / 5+ / 98 % | `src/index.html`, `src/quienes-somos.html` |
| Testimonio (marcado "Texto de ejemplo") | `src/index.html` |
| Equipo (nombres y fotos) | `src/quienes-somos.html` |
| Teléfono `+507 0000-0000`, correo `info@sensepanama.com`, dirección, horario, redes (`#`) | `src/_foot.html`, `src/contacto.html` |
| WhatsApp `wa.me/5070000000` | `src/contacto.html` |

Para usar fotos reales de una propiedad, cambia `art: 1` por la ruta de la imagen, p. ej. `art: "assets/mi-foto.jpg"`.

## Editar y regenerar

Las páginas se ensamblan desde `/src` (cabecera y pie compartidos). **Edita `/src`, no los `.html` de la raíz**, y ejecuta:

```bash
python3 tools/build.py        # regenera los .html de la raíz
python3 tools/gen_assets.py   # regenera ilustraciones, favicon y logos SVG (opcional)
```

## Marca

- Logo: palabra **sense** en blanco/negro + punto en **azul eléctrico `#1448FF`** (`assets/logo-negro.svg`, `assets/logo-blanco.svg`, `assets/favicon.svg`).
- Colores: tinta `#0B0B0C`, blanco `#FFFFFF`, gris cálido `#F5F5F2`, azul eléctrico `#1448FF`.
- Tipografías (Google Fonts): Instrument Serif (títulos) y Manrope (interfaz y logo).

## Formulario de contacto

En la vista previa abre el correo del visitante con el mensaje ya redactado (`mailto:`), porque GitHub Pages no ejecuta código de servidor.
Para recibir los mensajes directamente: crea un formulario gratuito en [Formspree](https://formspree.io) o Netlify Forms y apunta el `<form>` a su URL.

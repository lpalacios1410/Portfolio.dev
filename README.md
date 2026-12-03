# 🥢 Makoto Sushi — Web Oficial

> **Adictos al Verdadero Sabor Japonés.** Sitio web de presentación y pedidos para Makoto Sushi / Letsgo Sushi, una de las mejores barras de sushi de Venezuela, con presencia en múltiples sedes.

Sitio web estático de presentación y pedidos por WhatsApp para **Makoto Sushi / Letsgo Sushi**, una barra de sushi en Caracas con cuatro sedes. Construido con Astro 7 + Sanity.

🔗 [Repositorio en GitHub](https://github.com/lpalacios1410/MakotoSushi) · `Astro 7` `TypeScript` `Tailwind CSS 4` `Sanity 6` `Cloudflare` `pnpm`

## Capturas 📸

> Guarda las capturas en `docs/screenshots/` y descomenta el bloque de abajo.

<!--
![Inicio](docs/screenshots/home.png)

![Menú](docs/screenshots/menu.png)

![Sede](docs/screenshots/sede.png)

![Carrito](docs/screenshots/cart.png)
-->

## Descripción 📄

Este proyecto reemplaza la antigua página de Google Sites del negocio con un sitio rápido, estático y totalmente operativo. Se construyó con dos objetivos en mente:

1. **Vender online** — Que el cliente consulte el menú real, revise horarios y modalidades de cada sede, arme su pedido y lo envíe al WhatsApp correcto con un solo clic.
2. **Seguir evolucionando** — Darle al personal un CMS para editar platos, precios y sedes sin tocar código, manteniendo el sitio gratuito de alojar y fácil de mantener.

Todas las páginas se generan en el build. El carrito vive en `localStorage`, el checkout es un mensaje formateado de WhatsApp y no hay backend de aplicación, pasarela de pago ni servidor propio que administrar.

## Stack tecnológico 💻

| Categoría              | Tecnología                                                                         |
| ---------------------- | ---------------------------------------------------------------------------------- |
| **Framework**          | [Astro 7](https://astro.build) + [TypeScript 5.9](https://www.typescriptlang.org)  |
| **Estilos**            | [Tailwind CSS 4](https://tailwindcss.com) + sistema de diseño propio "Japanese UI" |
| **Diseño**             | Papel washi, tinta sumi y un único acento vermellón — ver [`DESIGN.md`](DESIGN.md) |
| **Interactividad**     | TypeScript vanilla + `localStorage` (carrito, revelado al hacer scroll)            |
| **CMS**                | [Sanity 6](https://www.sanity.io) Studio para menú, sedes y platos destacados      |
| **Validación**         | [Zod](https://zod.dev) vía `astro/zod`                                             |
| **SEO**                | `@astrojs/sitemap`, JSON-LD, Open Graph y Twitter Cards                            |
| **Hosting**            | [Cloudflare Workers](https://workers.cloudflare.com) (assets estáticos)            |
| **Gestor de paquetes** | pnpm 11 (workspace: sitio raíz + `sanity/`)                                        |

## Características ⛓️

- **Landing** — Hero, historia de la marca, pilares, platos destacados, promociones y reseñas
- **Catálogo completo** — 11 categorías y 106 platos agrupados en Menú Ejecutivo, Entradas, Sushi, Platos Calientes y Combos
- **Páginas de categoría** — Ruta propia por categoría con migas de pan y datos estructurados `ItemList`
- **Páginas de sede** — 4 sedes (Alta Florida, Chacao, La Candelaria, San Ignacio) con horarios, dirección, mapa, opciones de delivery/pick-up y JSON-LD `Restaurant`
- **Carrito → WhatsApp** — Carrito lateral, edición de cantidades, datos del cliente (nombre, teléfono, cédula, método de pago) y selección de delivery o pick-up; el pedido se envía al WhatsApp de la sede elegida
- **Sin backend** — Los pedidos se cierran por WhatsApp, así que el sitio sigue siendo estático y gratuito de alojar
- **CMS para el personal** — Sanity Studio para categorías, platos, fotos, sedes y destacados; el contenido publicado se trae en el build
- **Sistema de diseño japonés** — Paleta washi/sumi, títulos en Mincho, sello hanko, enso y trazos de pincel, escala tipográfica fluida
- **Día / noche** — Sigue el esquema de color del sistema operativo; no hay dos temas que mantener
- **Accesible** — WCAG 2.2 AA: enlace de salto, foco visible, carrito como diálogo modal real con foco atrapado y cierre con `Escape`, y respeto por `prefers-reduced-motion`
- **SEO listo** — URLs canónicas, sitemap, `robots.txt`, JSON-LD `Restaurant` / `WebSite` / `ItemList` / `BreadcrumbList`, Open Graph y Twitter Cards
- **Responsive** — Diseño mobile-first, desde teléfonos pequeños hasta escritorio

## Estructura del proyecto

```
MakotoSushi/
├── src/
│   ├── pages/                  # Landing, menú, sedes, páginas legales, robots.txt
│   │   ├── index.astro
│   │   ├── menu/               # Carta completa + páginas [slug] por categoría
│   │   ├── sedes/              # Listado de sedes + detalle [slug]
│   │   ├── terminos.astro
│   │   ├── privacidad.astro
│   │   ├── 404.astro
│   │   └── robots.txt.ts
│   ├── components/             # Hero, catálogo, cards de platos, carrito, navbar, footer...
│   ├── layouts/                # Layout.astro (head, SEO, navbar, footer, carrito)
│   ├── content/
│   │   ├── menu/               # 11 categorías JSON — respaldo local
│   │   ├── sedes/              # 4 sedes JSON — respaldo local
│   │   ├── destacados/         # 6 platos destacados — respaldo local
│   │   └── para-respaldo/      # Copias locales del CMS (ignorado por git)
│   ├── lib/                    # Tipos, esquemas Zod, capa de contenido, horarios → schema.org
│   ├── scripts/                # Núcleo del carrito y revelado al hacer scroll
│   ├── styles/                 # Tema de Tailwind + componentes del sistema Japanese UI
│   ├── config.ts               # Marca, WhatsApp, redes y URL del sitio
│   └── content.config.ts       # Colecciones de contenido de Astro
├── sanity/                     # Workspace del Studio de Sanity
│   ├── schemas/                # categoriaMenu, sede, destacado, plato, badge, horario
│   ├── sanity.config.ts
│   └── sanity.cli.ts
├── public/                     # Favicon y archivos estáticos
├── astro.config.mjs            # Configuración de Astro (Tailwind, sitemap, prefetch)
├── wrangler.jsonc              # Configuración de assets estáticos en Cloudflare
├── DESIGN.md                   # Tokens, tipografía y componentes del design system
├── .env.example                # Plantilla de variables de entorno
└── package.json
```

## Cómo ejecutar 🚀

> Este proyecto usa **pnpm** (no npm). Astro 7 requiere Node.js 22.23.4 o superior.

```bash
git clone https://github.com/lpalacios1410/MakotoSushi.git

cd MakotoSushi

pnpm install
pnpm dev
```

Abre [http://localhost:4321](http://localhost:4321) en el navegador.

### Comandos

| Comando              | Acción                                                        |
| -------------------- | ------------------------------------------------------------- |
| `pnpm dev`           | Inicia el servidor de desarrollo de Astro en `localhost:4321` |
| `pnpm build`         | Genera el sitio estático de producción en `./dist/`           |
| `pnpm preview`       | Previsualiza el build de producción localmente                |
| `pnpm check`         | Ejecuta la verificación de tipos de Astro + TypeScript        |
| `pnpm studio`        | Inicia Sanity Studio localmente                               |
| `pnpm studio:deploy` | Publica Sanity Studio en `*.sanity.studio`                    |

### Variables de entorno

El sitio compila sin credenciales: la capa de contenido usa por defecto el proyecto público de Sanity del negocio. Crea un `.env` a partir de `.env.example` solo para sobrescribirlo.

| Variable                | Descripción                                                                                                                       |
| ----------------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| `SITE_URL`              | Origen público usado en URLs canónicas, sitemap y metadatos sociales. Por defecto `https://makotosushive.com.ve`                  |
| `SANITY_PROJECT_ID`     | Project ID de Sanity. Por defecto usa el del negocio; define una cadena vacía para compilar desde el JSON local en `src/content/` |
| `SANITY_DATASET`        | Nombre del dataset de Sanity. Por defecto `production`                                                                            |
| `SANITY_API_READ_TOKEN` | Solo necesario si el dataset de Sanity es privado                                                                                 |

El Studio lee su propio `sanity/.env`:

```bash
SANITY_STUDIO_PROJECT_ID=<project-id>
SANITY_STUDIO_DATASET=production
```

## Flujo de contenido ✏️

El personal edita el menú y las sedes en **Sanity Studio**; el sitio público permanece 100 % estático.

- `src/lib/contenido.ts` es la única capa de contenido. Trae los documentos publicados de Sanity en el build, los valida con los mismos esquemas Zod que el JSON local y devuelve la misma forma en ambos casos.
- Si un documento viene mal, el build falla con un error claro en lugar de publicar datos incorrectos.
- Los archivos JSON de `src/content/` son respaldos locales tipados, así que el repositorio siempre compila sin acceso al CMS.

**Publicación de cambios:** crea un Deploy Hook en Cloudflare y regístralo como webhook en Sanity, para que cada publicación en el Studio reconstruya el sitio automáticamente.

## Despliegue ☁️

El build genera archivos estáticos en `./dist/`, listos para Cloudflare.

```bash
pnpm build
npx wrangler deploy
```

`wrangler.jsonc` apunta Wrangler a `./dist/`, sirve `dist/404.html` en rutas desconocidas y normaliza las barras finales.

- Define `SITE_URL` en el entorno de build al desplegar en un dominio propio.
- Añade `SANITY_PROJECT_ID` / `SANITY_DATASET` solo si el sitio en producción debe usar un proyecto distinto al de por defecto.
- Conecta el webhook de Sanity a un Deploy Hook de Cloudflare para reconstruir en cada publicación de contenido.

## Verificaciones de calidad ✅

```bash
pnpm check   # Astro + TypeScript, 0 errores
pnpm build   # Build estático completo, valida todo el contenido
```

Lighthouse reporta **Accesibilidad 100 · SEO 100** en la landing, el menú, las sedes y las páginas legales. Todavía no hay una suite de pruebas E2E automatizada; la verificación de tipos y el build de producción son las compuertas actuales.

## Roadmap 🗺️

| Fase   | Alcance                                                                | Estado        |
| ------ | ---------------------------------------------------------------------- | ------------- |
| **1**  | Astro + Tailwind, tokens del design system, landing y páginas de sedes | ✅ Completada |
| **2**  | Menú desde datos + carrito → checkout → WhatsApp                       | ✅ Completada |
| **3**  | SEO técnico (sitemap, JSON-LD, OG), WCAG 2.2 AA y páginas legales      | ✅ Completada |
| **4a** | CMS (Sanity) para el personal, con respaldo JSON local tipado          | ✅ Completada |
| **4b** | SEO local (Google Business Profile por sede) y analítica               | ⏳ Pendiente  |

## Autor

**Luis Palacios** — [@lpalacios1410](https://github.com/lpalacios1410)

[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat&logo=github&logoColor=white)](https://github.com/lpalacios1410)
[![Email](https://img.shields.io/badge/Email-EA4335?style=flat&logo=gmail&logoColor=white)](mailto:luisarmando20092009@gmail.com)
[![WhatsApp](https://img.shields.io/badge/WhatsApp-25D366?style=flat&logo=whatsapp&logoColor=white)](https://wa.me/584241624012)

---

© Makoto Sushi / Letsgo Sushi. Todos los derechos reservados.

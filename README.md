# 💈 Barbería "El Filo" — Landing Page

Este es el **Módulo 1** del Roadmap de aprendizaje Full-Stack (Astro → Go → Arquitectura). Es una landing page estática construida desde cero, enfocada en diseño pulcro, minimalista y conceptos fundamentales de tipado y componentes.

## 🚀 Tecnologías Usadas

- **[Astro](https://astro.build)** - Framework web rápido por defecto.
- **TypeScript** - Tipado estricto para lógica de Frontmatter.
- **Tailwind CSS** - (Instalado pero usamos CSS Vanilla + CSS Grid para aprendizaje profundo).
- **CSS Vanilla (Scoped & Global)** - Variables CSS, Grid, animaciones.

## 📚 Conceptos Clave Aprendidos en este Módulo

1. **`Layout.astro`:** Uso de `<slot />`, `Props` con interface, y `is:global`.
2. **Navegación:** `Scoped CSS`, scripts del navegador (`<script>`), y renderizado dinámico con `.map()`.
3. **Hero Section:** Diseño Above-the-fold, `clamp()` para tipografía responsiva sin media queries, y animaciones `@keyframes`.
4. **Tarjetas (Servicios/Precios):** Interfaces tipadas en TypeScript, `class:list` para estilos condicionales, y CSS Grid auto-fill.
5. **Formularios:** Validación HTML5 nativa, manejo de `e.preventDefault()`, action y method.
6. **Footer:** Interpolación dinámica (`new Date()`), renderizado seguro de SVG inline (`set:html`), y semántica de HTML5.

## 🧞 Comandos Locales

Todos los comandos se ejecutan desde la raíz del proyecto, en la terminal:

| Comando                   | Acción                                           |
| :------------------------ | :----------------------------------------------- |
| `npm install`             | Instala las dependencias (hazlo la primera vez). |
| `npm run dev`             | Inicia el servidor de desarrollo local en `localhost:4321`. |
| `npm run build`           | Compila tu sitio para producción en la carpeta `dist/`. |
| `npm run preview`         | Sirve tu sitio compilado de forma local para probarlo antes del deploy. |

## 📂 Estructura del Proyecto

```text
/
├── public/                 # Archivos estáticos directos (imágenes, favicon)
│   └── galeria/            # Fotos dinámicas de la barbería
├── src/
│   ├── components/         # Componentes aislados (Hero, Navbar, Footer...)
│   ├── layouts/            # Plantillas maestras (Layout.astro)
│   └── pages/              # Rutas del sitio (index.astro)
├── package.json            # Dependencias y scripts
└── astro.config.mjs        # Configuración del framework
```

## 🌐 Deploy

Este proyecto está configurado para un despliegue sin fricciones (Zero-Config) en **Vercel**. Cualquier push a la rama `main` de GitHub detonará una nueva compilación automáticamente.

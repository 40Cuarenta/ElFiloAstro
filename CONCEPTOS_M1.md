# 📚 M1 — Barbería "El Filo": Resumen de Conceptos Aprendidos

> **Proyecto:** Landing page completa para una barbería  
> **Stack:** Astro + TypeScript + Tailwind CSS  
> **Duración:** Módulo 1 del Roadmap Astro → Go  

---

## 🗂️ Archivos Creados en Este Proyecto

```
src/
├── layouts/
│   └── Layout.astro          ← Concepto #1 y #2
├── components/
│   ├── Navbar.astro          ← Concepto #2 y #3
│   ├── HeroSection.astro     ← Concepto #4
│   ├── ServiciosSection.astro← Concepto #5
│   ├── PreciosSection.astro  ← Concepto #6
│   ├── ContactoSection.astro ← Concepto #7
│   └── Footer.astro          ← Concepto #8
└── pages/
    └── index.astro           ← Punto de entrada del sitio
```

---

## 📖 Conceptos por Archivo

---

### 1. `Layout.astro` — La Base de Todo

#### ✅ Frontmatter (`---`)
El bloque entre `---` y `---` es TypeScript puro ejecutado en **servidor/build time**. Nunca llega al navegador.

```astro
---
// Esto es TypeScript. Se ejecuta al compilar, no en el browser.
const saludo = "Hola mundo";
---
<p>{saludo}</p>
```

#### ✅ Props con Interface
Definir la forma de los datos que recibe un componente desde afuera.

```typescript
interface Props {
  title: string;       // Obligatorio
  description?: string; // Opcional — el ? lo indica
}

const { title, description = "Valor por defecto" } = Astro.props;
```

Uso desde la página:
```astro
<Layout title="Inicio" description="Mi sitio web" />
```

#### ✅ `<slot />` — El "Agujero" del Layout
El slot es donde se inserta el contenido específico de cada página.

```astro
<!-- Layout.astro -->
<body>
  <slot /> <!-- Todo lo que va dentro de <Layout>...</Layout> aparece aquí -->
</body>

<!-- index.astro -->
<Layout title="Inicio">
  <h1>Esta h1 va dentro del slot</h1>
</Layout>
```

#### ✅ Variables CSS (Custom Properties)
Definir colores y fuentes una sola vez y reutilizarlos en todo el proyecto.

```css
:root {
  --color-dorado: #c9a84c;
  --fuente-titulo: "Montserrat", sans-serif;
}

/* Uso en cualquier componente */
.titulo {
  color: var(--color-dorado);
  font-family: var(--fuente-titulo);
}
```

#### ✅ `is:global` — Estilos Globales
Por defecto Astro aísla (scope) los estilos de cada componente. `is:global` aplica los estilos a todo el documento.

```astro
<style is:global>
  /* Esto afecta a TODA la página */
  * { box-sizing: border-box; }
  body { background: #0a0a0a; }
</style>
```

---

### 2. `Navbar.astro` — Componente de Navegación

#### ✅ Scoped CSS (Estilos con Alcance)
Los estilos en Astro por defecto solo afectan al componente donde están. Astro añade automáticamente un atributo único a cada elemento.

```astro
<style>
  /* Este .logo SOLO afecta al logo de Navbar, nunca a otro componente */
  .logo { color: gold; }
</style>
```

#### ✅ `<script>` — JavaScript en el Browser
El frontmatter va al servidor. El `<script>` va al **navegador** (para interactividad).

```astro
<script>
  // Esto SÍ ejecuta en el browser del usuario
  const btn = document.getElementById("menu-toggle");
  btn?.addEventListener("click", () => { /* ... */ });
</script>
```

#### ✅ `.map()` en Templates
Generar HTML dinámicamente desde un array de datos.

```typescript
const links = [
  { label: "Inicio", href: "#inicio" },
  { label: "Servicios", href: "#servicios" },
];
```

```astro
<ul>
  {links.map((link) => (
    <li><a href={link.href}>{link.label}</a></li>
  ))}
</ul>
```

#### ✅ Interpolación `{}` en HTML y Atributos
Las llaves `{}` evalúan TypeScript dentro del HTML.

```astro
const nombre = "El Filo";
const url = "#contacto";

<h1>{nombre}</h1>           <!-- En contenido de texto -->
<a href={url}>Link</a>      <!-- En atributos HTML -->
```

---

### 3. `HeroSection.astro` — Sección Principal

#### ✅ Props Opcionales con Valores por Defecto
```typescript
interface Props {
  titulo?: string;   // ? = opcional
}

const { titulo = "Título por defecto" } = Astro.props;
```

Permite dos formas de uso:
```astro
<HeroSection />                           <!-- Usa el default -->
<HeroSection titulo="Mi Título Custom" /> <!-- Sobreescribe el default -->
```

#### ✅ `clamp()` — Tipografía Fluida sin Media Queries
```css
font-size: clamp(2.5rem, 6vw, 4.5rem);
/*              mínimo  ideal  máximo  */
/* Escala automáticamente entre pantallas pequeñas y grandes */
```

#### ✅ `@keyframes` — Animaciones CSS
```css
@keyframes fadeUp {
  from { opacity: 0; transform: translateY(24px); }
  to   { opacity: 1; transform: translateY(0); }
}

.elemento {
  animation: fadeUp 0.5s ease forwards;
  animation-delay: 0.3s; /* Retraso para efecto cascada */
  opacity: 0;            /* Empieza invisible */
}
```

#### ✅ `inset: 0` — Shorthand Moderno de CSS
```css
/* Equivalentes exactos: */
inset: 0;
/* Es igual a: */
top: 0; right: 0; bottom: 0; left: 0;
```

#### ✅ "Above the Fold"
Todo lo que el usuario ve **sin hacer scroll**. Es el área más crítica del sitio — debes comunicar en ~3 segundos qué haces y por qué el usuario debería quedarse.

---

### 4. `ServiciosSection.astro` — Tarjetas de Servicios

#### ✅ `interface` de TypeScript
Contrato que define la estructura exacta que debe tener un objeto.

```typescript
interface Servicio {
  nombre: string;       // Obligatorio
  precio: number;       // Debe ser número, no string
  destacado?: boolean;  // Opcional
}

// Si alguien escribe precio: "caro" → Error de TypeScript inmediato
const s: Servicio = { nombre: "Corte", precio: 150 }; // ✅
```

#### ✅ Array Tipado
```typescript
// Servicio[] = array donde CADA elemento debe cumplir la interface
const servicios: Servicio[] = [
  { nombre: "Corte", precio: 150 },
  { nombre: "Barba", precio: 100 },
];
```

#### ✅ `class:list` — Clases Condicionales Limpias
```astro
<!-- Agrega 'destacado' solo si servicio.destacado === true -->
<article class:list={[{ 'destacado': servicio.destacado }]}>

<!-- Equivalente feo sin class:list: -->
<article class={`card ${servicio.destacado ? 'destacado' : ''}`}>
```

#### ✅ CSS Grid con `auto-fill` — Responsive Automático
```css
/* Sin una sola media query, el grid se adapta solo: */
/* Desktop → 3 columnas | Tablet → 2 | Móvil → 1 */
grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
```

#### ✅ `flex: 1` en Tarjetas
Hace que el cuerpo de la tarjeta tome todo el espacio disponible, empujando el footer siempre hacia abajo (igual height en todas las cards).

```css
.card-body { flex: 1; } /* Ocupa el espacio, empuja el footer */
```

---

### 5. `PreciosSection.astro` — Planes de Precios

#### ✅ Tipos Literales (Union Types)
Solo acepta valores específicos, no cualquier string.

```typescript
type PlanTipo = "basico" | "premium" | "elite";

// plan.tipo = "gold"   → ❌ Error de TypeScript
// plan.tipo = "elite"  → ✅ Válido
```

#### ✅ Objetos Anidados Tipados
TypeScript valida la estructura en todos los niveles de anidación.

```typescript
interface Beneficio {
  texto: string;
  incluido: boolean;
}

interface Plan {
  beneficios: Beneficio[]; // Array de otro interface
}
```

#### ✅ Tres Patrones de Renderizado Condicional

```astro
<!-- Patrón 1: && (mostrar si existe/es truthy) -->
{plan.etiqueta && <div class="badge">{plan.etiqueta}</div>}

<!-- Patrón 2: ternario (una cosa u otra) -->
<span>{plan.recomendado ? 'Reservar' : 'Elegir'}</span>

<!-- Patrón 3: class:list (clase condicional) -->
<div class:list={[{ 'activo': condicion }]}>
```

#### ✅ Lógica en el Frontmatter
```typescript
// Se ejecuta en BUILD TIME — antes de generar el HTML
const planRecomendado = planes.find(p => p.recomendado);
const ordenados = [...planes].sort((a, b) => a.precio - b.precio);
const disponibles = planes.filter(p => p.disponible);
```

#### ✅ Grid de Columnas Fijas vs. `auto-fill`
```css
/* Cuando SABES exactamente cuántas columnas habrá: */
grid-template-columns: 1fr 1fr 1fr; /* Siempre 3 */

/* Cuando es variable: */
grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
```

---

### 6. `ContactoSection.astro` — Formulario de Contacto

#### ✅ El Elemento `<form>` y sus Atributos Críticos

```html
<form action="/api/contacto" method="post">
  <!--
    action → ¿A qué URL se envían los datos?
             "#"              = ningún lugar (desarrollo)
             "/api/contacto"  = API Route de Astro (Módulo 5)
             "https://api.elfilo.ec/contacto" = API Go (Fase 2)

    method → ¿Cómo se envían?
             "get"  → Los datos van en la URL (?nombre=Juan)
                      Úsalo para búsquedas
             "post" → Los datos van en el cuerpo (privados)
                      Úsalo SIEMPRE para datos personales
  -->
</form>
```

#### ✅ `name` en Inputs — Obligatorio
```html
<input name="email" id="email" />
<!-- name="email" → el servidor recibe { email: "valor" } -->
<!-- Sin name, el dato NO se envía. El servidor no lo ve. -->
```

#### ✅ `label` + `for`/`id` — Accesibilidad
```html
<label for="nombre">Nombre</label>
<input id="nombre" name="nombre" />
<!-- for="nombre" conecta con id="nombre"
     Clic en el label → el input recibe foco
     Esencial para lectores de pantalla (accesibilidad) -->
```

#### ✅ Validación HTML5 Nativa (Sin JavaScript)
```html
<input required />                     <!-- No puede estar vacío -->
<input type="email" />                 <!-- Debe tener formato email -->
<input minlength="2" maxlength="100"/> <!-- Longitud mínima/máxima -->
<input type="tel" />                   <!-- Teclado numérico en móvil -->
<input type="date" />                  <!-- Selector de fecha nativo -->
```

#### ✅ `e.preventDefault()` — Interceptar el Form
```javascript
form.addEventListener("submit", (e) => {
  e.preventDefault(); // Sin esto: la página se recarga al enviar

  // Aquí irá el fetch() a tu API en Fase 2:
  // const res = await fetch("/api/contacto", {
  //   method: "POST",
  //   body: JSON.stringify(datos)
  // });
});
```

#### ✅ Protocolos de URI en `href`
```html
<a href="tel:+5935512345678">Llamar</a>      <!-- Abre app de llamadas -->
<a href="mailto:info@ejemplo.ec">Email</a>   <!-- Abre cliente de email -->
<a href="https://wa.me/593...">WhatsApp</a>  <!-- Abre WhatsApp -->
```

---

### 7. `Footer.astro` — Pie de Página

#### ✅ `new Date()` en el Frontmatter — Año Dinámico
```typescript
// En build time:
const año = new Date().getFullYear(); // → 2026

// En el HTML:
© {año} Barbería El Filo
// Cuando se recompile en 2027, automáticamente dice 2027
```

#### ✅ `set:html` — Renderizar SVG como String
```astro
const svg = `<svg>...</svg>`; // SVG como string TypeScript

<!-- Sin set:html: muestra el texto literal "<svg>..." -->
<span>{svg}</span>

<!-- Con set:html: renderiza el SVG real -->
<span set:html={svg} />
```
> ⚠️ Úsalo SOLO con strings que tú controlas. Nunca con datos del usuario.

#### ✅ `.map()` Anidado
```astro
{columnas.map((columna) => (
  <div>
    <h4>{columna.titulo}</h4>
    {columna.links.map((link) => (   // ← .map() dentro de .map()
      <a href={link.href}>{link.label}</a>
    ))}
  </div>
))}
```

#### ✅ Semántica HTML5 — Elementos con Significado
```html
<!-- ✅ Con semántica — Google y lectores de pantalla lo entienden -->
<header>  → cabecera
<nav>     → navegación
<main>    → contenido principal
<section> → sección temática
<article> → contenido independiente
<footer>  → pie de página

<!-- ❌ Sin semántica — visualmente igual pero ininteligible para bots -->
<div class="header">
<div class="nav">
<div class="main">
```

---

## 🔑 Conceptos Transversales (Aparecen en Múltiples Archivos)

### CSS Grid — Los Dos Patrones

| Patrón | Cuándo usarlo | Código |
|---|---|---|
| `auto-fill` | Cantidad variable de items | `repeat(auto-fill, minmax(300px, 1fr))` |
| Columnas fijas | Cantidad conocida de columnas | `1fr 1fr 1fr` |
| Dos columnas | Layout form + info | `1fr 380px` |

### Responsive Design — Las Media Queries Usadas

```css
@media (max-width: 900px) { /* Tablet → 1 columna */ }
@media (max-width: 768px) { /* Móvil  → hamburguesa */ }
@media (max-width: 640px) { /* Móvil pequeño → ajustes */ }
@media (max-width: 560px) { /* Móvil pequeño → form 1 col */ }
```

### El Flujo de Datos en Astro

```
Datos (array/objeto en frontmatter)
         ↓
Interface TypeScript (valida la forma del dato)
         ↓
.map() en el template (genera HTML por cada item)
         ↓
HTML estático (Astro compile → HTML puro, 0kb de JS por defecto)
```

---

## 🚧 Limitaciones que Encontraremos al Crecer

| Limitación | Descripción | Solución |
|---|---|---|
| **Formulario sin backend** | El form actual no guarda datos en ningún lado | Módulo 5: API Routes de Astro; Fase 2: API en Go |
| **Datos estáticos** | Los servicios/precios están en el código. Cambiarlos requiere editar el código | Base de datos en Fase 2 |
| **Sin estado global** | Astro no tiene Redux/Context propio. Para apps complejas se complica | Nanostores (librería oficial de Astro) |
| **No es para apps dinámicas** | Astro brilla en sitios de contenido, no en apps tipo dashboard/Notion | Next.js / SvelteKit para apps complejas |
| **TypeScript solo en build** | Los tipos no existen en runtime (en el browser). Si llega un dato raro, no hay validación | Zod para validación en runtime |

---

## 📋 Estructura Final del `index.astro`

```astro
---
import Layout from "../layouts/Layout.astro";
import Navbar from "../components/Navbar.astro";
import HeroSection from "../components/HeroSection.astro";
import ServiciosSection from "../components/ServiciosSection.astro";
import PreciosSection from "../components/PreciosSection.astro";
import ContactoSection from "../components/ContactoSection.astro";
import Footer from "../components/Footer.astro";
---

<Layout title="Inicio" description="...">
  <Navbar />
  <main>
    <HeroSection />
    <ServiciosSection />
    <PreciosSection />
    <ContactoSection />
  </main>
  <Footer />
</Layout>
```

---

## ⏭️ Lo que Viene en M2

En el siguiente miniproyecto (**Cafetería "La Taza"**) aprenderemos:
- TypeScript avanzado: `Record<>`, `Partial<>`, genéricos
- Colecciones de Contenido de Astro (`Content Collections`)
- Filtrado interactivo de productos con `client:load`
- Archivos JSON como fuente de datos externa
- El concepto de **Islands Architecture** en profundidad

---

*Proyecto construido como parte del Roadmap: Astro + TypeScript → Go → Arquitectura de Software*

```markdown
# Nexus — Landing Page 3D Interactiva

## 📖 Descripción del Proyecto

**Nexus** es una landing page de tipo *startup tech* diseñada para ser visualmente impactante, moderna y lista para funcionar como demo o MVP. El proyecto se caracteriza por un diseño oscuro y minimalista, acentuado por un color neón verde lima (`#00ff88`), que envuelve al usuario en una experiencia inmersiva desde el primer momento.

El núcleo de la página es una **esfera 3D interactiva compuesta por miles de partículas** que reaccionan en tiempo real al movimiento del ratón, combinada con microinteracciones CSS avanzadas y una sección visual de ondas animadas con perspectiva. Todo esto logrado sin depender de frameworks pesados, manteniendo un rendimiento fluido a 60fps.

### Secciones principales:
1. **Hero (Pantalla completa):** Esfera de partículas 3D (Three.js) con seguimiento de cursor, deformación orgánica y efecto de resplandor.
2. **Features (3 columnas):** Tarjetas con efecto *spotlight* (la luz sigue al cursor), microanimaciones en los iconos y líneas de acento luminosas.
3. **Sección Visual (Wave Grid):** Animación en Canvas 2D de una cuadrícula de puntos con efecto de profundidad y ondas sinusoidales superpuestas.
4. **CTA Final y Footer:** Llamada a la acción con botón luminoso y navegación de pie de página limpia.

---

## 🛠️ Stack Tecnológico

El proyecto está construido en un **único archivo `index.html`** para facilitar su despliegue inmediato, pero arquitectónicamente separa la lógica en tres capas (HTML, CSS y JS).

### Core Web
- **HTML5 Semántico:** Estructura accesible con etiquetas `<section>`, `<article>`, `<nav>` y atributos ARIA (`aria-label`, `aria-hidden`) para lectores de pantalla.
- **CSS3 Puro:** 
  - Variables CSS (`:root`) para el sistema de diseño completo (colores, bordes, fondos).
  - Flexbox y CSS Grid para layouts responsivos adaptables a desktop, tablet y mobile.
  - Animaciones `@keyframes` y transiciones `cubic-bezier` para movimientos suaves.
  - Efectos *Glassmorphism* en la barra de navegación (`backdrop-filter: blur`).
- **JavaScript Vanilla (ES6+):** Manipulación del DOM, gestión de eventos y `IntersectionObserver` para animaciones de scroll (Scroll Reveal).

### 3D y Gráficos
- **Three.js (v0.160.0):** Utilizado mediante **ES Modules** e `importmap` (sin necesidad de bundlers como Webpack o Vite).
  - `BufferGeometry` y `ShaderMaterial` personalizados para el renderizado eficiente de 2.000+ partículas.
  - `AdditiveBlending` para lograr el efecto de glow/neón sin post-procesamiento pesado.
  - Textura procedural generada con `Canvas 2D` para el aspecto difuminado de cada partícula.
- **Canvas 2D API:** Usado para la sección *Wave Grid*, calculando posiciones cartesianas y proyectándolas con una fórmula de perspectiva manual.

### Utilidades y Assets
- **Tailwind CSS (v3.4):** Cargado vía CDN únicamente para clases utilitarias de espaciado, flexbox y texto, acelerando el desarrollo del layout.
- **Google Fonts:** Tipografía *Space Grotesk* (geométrica, moderna, excelente para tech).
- **Font Awesome 6:** Iconografía vectorial para las tarjetas de características.

---

## ⚙️ Características Técnicas Destacadas

- **Rendimiento Optimizado:** El *devicePixelRatio* está limitado a `2` para evitar sobrecarga en pantallas de muy alta densidad. El *Wave Grid* se detiene automáticamente usando `IntersectionObserver` cuando sale del viewport.
- **Distribución Fibonacci:** Las partículas de la esfera no son aleatorias; usan el ángulo dorado para una distribución perfectamente uniforme en la superficie de la esfera.
- **Seguimiento Suavizado (Lerp):** El movimiento de la esfera no sigue al cursor de forma brusca, sino que aplica una interpolación lineal (`mouse.x += (target - mouse.x) * 0.04`) para un efecto orgánico.
- **Accesibilidad:** Respeta `prefers-reduced-motion: reduce` desactivando todas las animaciones para usuarios sensibles al movimiento. Incluye estados `:focus-visible` para navegación por teclado.

---

## 🚀 Cómo ejecutar

Debido a que Three.js se carga mediante **Módulos de ECMAScript (ES Modules)**, los navegadores bloquean su carga por políticas de CORS si abres el archivo directamente con `file://`.

Necesitas servir el archivo a través de un servidor HTTP local. Puedes usar cualquiera de estas opciones:

**Opción 1: VS Code (Recomendado)**
1. Instala la extensión **Live Server**.
2. Haz clic derecho en `index.html` y selecciona *"Open with Live Server"*.

**Opción 2: Node.js (npx)**
```bash
npx serve .
```

**Opción 3: Python**
```bash
# Python 3
python -m http.server 8000
# Luego abre http://localhost:8000 en tu navegador
```

---

## 📂 Estructura Lógica

Aunque es un solo archivo, el código está fuertemente estratificado:

```text
index.html
├── <head>
│   ├── Meta tags y fuentes
│   ├── Tailwind CSS (CDN)
│   └── <style> (Variables CSS, Reset, Componentes, Responsive, Accesibilidad)
├── <body>
│   ├── <nav> (Navegación glassmorphism)
│   ├── <section#hero> (Canvas 3D + Contenido tipográfico)
│   ├── <section#features> (Grid 3 columnas con spotlight)
│   ├── <section#visual> (Canvas 2D Wave Grid)
│   ├── <section> (CTA Final)
│   ├── <footer>
│   ├── <script type="importmap"> (Mapeo de Three.js)
│   ├── <script type="module"> (Lógica 3D: Escena, Esfera, Shaders, Loop)
│   └── <script> (Lógica UI: Wave Canvas, Scroll Reveal, Spotlight, Nav)
```
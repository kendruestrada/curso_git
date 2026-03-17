---
name: presentacion-udemy-html
description: Crear archivos HTML de presentaciones de diapositivas con el sistema de diseño oscuro definido. Usa esto cuando el usuario  solicite la creacion de diapositivas para cursos de udemy.
---
# SKILL: Generador de Presentaciones HTML — Sistema de Diseño Técnico

## Objetivo
Crear archivos HTML de presentaciones de diapositivas con el sistema de diseño oscuro definido, usando las clases CSS y patrones de animación del sistema base. La IA debe generar el archivo completo con todos los slides, navegación por teclado y animaciones al hacer clic.

---

## Sistema de Diseño — Variables CSS

Copiar siempre este bloque `:root` al inicio del `<style>`:

```css
:root {
  --bg-deep:       #090d14;
  --bg-surface:    #0f1623;
  --bg-card:       #141d2e;
  --bg-elevated:   #1a2540;
  --accent-green:  #00ff88;
  --accent-blue:   #3a8bff;
  --accent-cyan:   #00d4ff;
  --accent-amber:  #ffb830;
  --accent-red:    #ff4757;
  --col-text:      #e8edf5;
  --col-muted:     #6b7a99;
  --col-dim:       #3a4560;
  --font-display:  'Playfair Display', Georgia, serif;
  --font-mono:     'JetBrains Mono', 'Courier New', monospace;
  --font-body:     'DM Sans', system-ui, sans-serif;
  --slide-w:       1280px;
  --slide-h:       720px;
  --pad:           60px;
  --glow-green:    0 0 20px rgba(0, 255, 136, 0.35);
  --glow-blue:     0 0 20px rgba(58, 139, 255, 0.35);
  --line:          1px solid rgba(255,255,255,0.06);
}
```

Importar las fuentes desde Google Fonts:
```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=JetBrains+Mono:ital,wght@0,300;0,500;0,700;1,400&family=Playfair+Display:wght@700;900&family=DM+Sans:wght@300;400;500&display=swap" rel="stylesheet">
```

---

## Estructura Base de un Slide

Cada slide tiene esta estructura HTML:

```html
<div class="slide">
  <div class="slide-inner">

    <!-- Header: número de slide y sección/capítulo -->
    <div class="slide-header">
      <span class="slide-num">// 01</span>
      <span class="slide-section">Nombre del Módulo</span>
    </div>

    <!-- CONTENIDO DEL SLIDE aquí -->

  </div>

  <!-- Footer -->
  <div class="slide-footer">
    <span class="footer-brand">Nombre del Curso</span>
    <div class="footer-dots">
      <!-- Un dot por cada slide, el activo lleva class="footer-dot active" -->
      <div class="footer-dot active"></div>
      <div class="footer-dot"></div>
    </div>
  </div>
</div>
```

**Reglas:**
- Todos los slides comienzan con `display: none` — el JS gestiona cuál se muestra.
- El `slide-num` usa formato `// 01`, `// 02`, etc.
- El `slide-section` muestra el capítulo o módulo actual en mayúsculas.
- El `footer-brand` muestra el nombre del curso.
- Los `footer-dots` deben actualizarse dinámicamente con JS (ver sección de JavaScript).

---

## Tipos de Slides y Cómo Crearlos

### TIPO 1 — Portada de Módulo / Capítulo

**Cuándo usar:** Cuando el instructor indica `Capitulo`, `Módulo`, `Nombre del curso` y `Titulo`. Es la slide de introducción de un módulo.

**Estructura:**
```html
<div class="slide">
  <div class="slide-inner" style="justify-content: center;">
    <div class="slide-header">
      <span class="slide-num">// 01</span>
      <span class="slide-section">Módulo 1</span>
    </div>

    <div style="flex: 1; display: flex; flex-direction: column; justify-content: center;">
      <div class="label anim-fade reveal" style="margin-bottom: 24px;">Git en profundidad</div>
      <h1 class="title-hero anim-from-left reveal delay-1">
        <span class="highlight">Introducción</span>
      </h1>
      <p class="subtitle anim-fade reveal delay-2" style="margin-top: 20px;">
        Módulo 1 · Git en profundidad
      </p>
    </div>
  </div>
  <div class="slide-footer">...</div>
</div>
```

**Notas:**
- El `title-hero` puede tener palabras clave en `<span class="highlight">` (color verde).
- El `label` muestra el nombre del curso.
- Usar `justify-content: center` en `slide-inner` para centrar verticalmente.

---

### TIPO 2 — Lista de Puntos / Contenido

**Cuándo usar:** Cuando el instructor lista bullets o puntos de contenido con `*`.

**Estructura:**
```html
<div class="slide">
  <div class="slide-inner">
    <div class="slide-header">
      <span class="slide-num">// 02</span>
      <span class="slide-section">Módulo 1</span>
    </div>

    <div style="flex: 1; display: flex; flex-direction: column; justify-content: center;">
      <h2 class="title-main anim-from-left reveal" style="margin-bottom: 8px;">
        Fundamentos de git,<br><span style="color: var(--accent-blue);">el commit</span>
      </h2>
      <div class="divider anim-fade reveal delay-1"></div>

      <ul class="list-tech anim-rise reveal delay-2">
        <li>Un commit representa el estado de todo el repositorio en un momento dado</li>
        <li>No guarda los cambios, sino todos los archivos del repositorio en ese momento</li>
        <li>Un commit es un elemento en la base de datos que es Git</li>
      </ul>
    </div>
  </div>
  <div class="slide-footer">...</div>
</div>
```

**Notas:**
- El título puede dividir palabras clave en distintas líneas con `<br>`.
- Palabras de acento van en `<span style="color: var(--accent-blue);">` o `--accent-green`.
- La lista usa la clase `list-tech` (bullets verdes con `▸`).
- Cada `<li>` puede tener `<strong style="color: var(--col-text);">` para resaltar términos.

---

### TIPO 3 — Grafo de Commits (Diagrama SVG Interactivo)

**Cuándo usar:** Cuando el instructor pide un grafo de commits, DAG, o diagrama con nodos y flechas entre commits.

**Concepto:** Los commits se muestran como círculos con su hash corto. Las flechas apuntan hacia atrás (del commit más nuevo al padre). Si hay elementos que aparecen en un click posterior, se les agrega `anim-fade` (sin `reveal` inicial — el JS lo agrega al hacer clic).

**Estructura general:**

```html
<div class="slide">
  <div class="slide-inner">
    <div class="slide-header">
      <span class="slide-num">// 03</span>
      <span class="slide-section">Módulo 1</span>
    </div>

    <div style="flex: 1; display: flex; flex-direction: column; justify-content: center; align-items: center;">
      <h2 class="title-main anim-from-left reveal" style="margin-bottom: 40px; align-self: flex-start;">
        Grafo de <span style="color: var(--accent-green);">Commits</span>
      </h2>

      <!-- SVG del grafo de commits -->
      <div style="width: 100%; display: flex; align-items: center; justify-content: center; gap: 0; position: relative;">

        <!-- Commit 1 (más antiguo, izquierda) -->
        <div class="commit-node anim-scale reveal delay-1" data-hash="a1b2c3d">
          <div class="commit-circle">a1b2c3d</div>
        </div>

        <!-- Flecha hacia atrás (de commit 2 a commit 1) -->
        <div class="commit-arrow anim-fade reveal delay-2">←</div>

        <!-- Commit 2 -->
        <div class="commit-node anim-scale reveal delay-2" data-hash="e4f5g6h">
          <div class="commit-circle">e4f5g6h</div>
        </div>

        <!-- Flecha -->
        <div class="commit-arrow anim-fade reveal delay-3">←</div>

        <!-- Commit 3 -->
        <div class="commit-node anim-scale reveal delay-3" data-hash="i7j8k9l">
          <div class="commit-circle active">i7j8k9l</div>
        </div>

        <!-- Flecha -->
        <div class="commit-arrow anim-fade reveal delay-4">←</div>

        <!-- Commit 4 (más nuevo, derecha) -->
        <div class="commit-node anim-scale reveal delay-4" data-hash="m0n1o2p">
          <div class="commit-circle">m0n1o2p</div>
        </div>

        <!-- Commit adicional que aparece en el SEGUNDO click (rama desde commit 3) -->
        <!-- Para esto, NO incluir class reveal — el JS lo añadirá -->
        <div class="commit-branch-wrapper" style="position: absolute; right: 180px; top: -90px; display: flex; flex-direction: column; align-items: center;">
          <div class="commit-node anim-fade" data-hash="q3r4s5t">
            <div class="commit-circle" style="border-color: var(--accent-amber); color: var(--accent-amber);">q3r4s5t</div>
          </div>
          <div class="commit-arrow anim-fade" style="transform: rotate(90deg); margin: 4px 0;">←</div>
        </div>

      </div>

    </div>
  </div>
  <div class="slide-footer">...</div>
</div>
```

**CSS adicional para commits** (agregar al bloque `<style>`):
```css
.commit-node {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 8px;
}

.commit-circle {
  width: 90px;
  height: 90px;
  border-radius: 50%;
  border: 2px solid var(--accent-blue);
  background: var(--bg-elevated);
  display: flex;
  align-items: center;
  justify-content: center;
  font-family: var(--font-mono);
  font-size: 11px;
  color: var(--accent-blue);
  box-shadow: var(--glow-blue);
  transition: all 0.3s;
}

.commit-circle.active {
  border-color: var(--accent-green);
  color: var(--accent-green);
  box-shadow: var(--glow-green);
}

.commit-circle:hover {
  transform: scale(1.08);
}

.commit-arrow {
  font-size: 28px;
  color: var(--col-dim);
  margin: 0 8px;
  user-select: none;
}
```

**Lógica para elementos que aparecen en clicks posteriores:**

Si el instructor indica "con el segundo click debe aparecer X", el elemento debe:
1. Tener clases `anim-fade` pero **sin** `reveal` inicial.
2. El JS por defecto agrega `reveal` a todos los elementos `anim-*` secuencialmente con cada click. Esto funciona de forma natural.

Para elementos que deben aparecer en pasos específicos de animación, simplemente colócalos al final del orden de animación en el HTML (el JS los revela en secuencia).

---

### TIPO 4 — Dos Columnas: Texto + Código

**Cuándo usar:** Cuando hay código o terminal que acompaña explicación.

```html
<div class="slide">
  <div class="slide-inner">
    <div class="slide-header">...</div>
    <div class="flex gap-lg" style="flex: 1; align-items: flex-start;">

      <!-- Columna izquierda: explicación -->
      <div style="flex: 1;">
        <h2 class="title-main anim-from-left reveal" style="margin-bottom: 8px;">
          Título de la <span style="color: var(--accent-green);">slide</span>
        </h2>
        <p class="subtitle anim-fade reveal delay-1">Subtítulo o descripción</p>
        <div class="divider anim-fade reveal delay-2"></div>
        <div class="box box-info anim-rise reveal delay-2" style="margin-top: 28px;">
          <div class="box-title">Nota importante</div>
          <p class="body-text" style="font-size: 15px; margin-top: 8px;">Contenido de la nota.</p>
        </div>
      </div>

      <!-- Columna derecha: código -->
      <div style="flex: 1.3;" class="anim-from-right reveal delay-2">
        <div style="font-family: var(--font-mono); font-size: 11px; color: var(--col-muted);
                    background: rgba(0,0,0,0.3); padding: 8px 16px; border-radius: 8px 8px 0 0;
                    border: var(--line); border-bottom: none; letter-spacing: 0.1em;">
          nombre-archivo.py
        </div>
        <pre class="code-block" style="border-radius: 0 0 8px 8px;"><code><!-- código aquí con spans de color --></code></pre>
      </div>

    </div>
  </div>
  <div class="slide-footer">...</div>
</div>
```

**Colores de sintaxis en código:**
```html
<span class="kw">def</span>        <!-- keyword: color violeta -->
<span class="fn">nombre</span>    <!-- función: color cyan -->
<span class="str">"texto"</span>  <!-- string: color amber -->
<span class="cm"># comentario</span> <!-- comentario: muted -->
<span class="num">42</span>       <!-- número: color rojo -->
```

---

### TIPO 5 — Cards en Grid

**Cuándo usar:** Cuando hay 2 o 3 conceptos que comparar o presentar en paralelo.

```html
<div class="grid-2 anim-rise reveal delay-2" style="margin-top: 32px; flex: 1;">
  <div class="card">
    <div class="label" style="margin-bottom: 12px;">Concepto A</div>
    <h3 style="font-family: var(--font-display); font-size: 24px; margin-bottom: 8px;">Título</h3>
    <p class="body-text" style="font-size: 15px;">Descripción del concepto.</p>
  </div>
  <div class="card">
    <div class="label" style="margin-bottom: 12px;">Concepto B</div>
    <h3 style="font-family: var(--font-display); font-size: 24px; margin-bottom: 8px;">Título</h3>
    <p class="body-text" style="font-size: 15px;">Descripción del concepto.</p>
  </div>
</div>
```

Para 3 columnas usar `grid-3`.

---

### TIPO 6 — Diagrama de Flujo / Proceso

**Cuándo usar:** Cuando hay pasos secuenciales o flujos.

```html
<div class="diagram anim-rise reveal delay-2" style="margin-top: 32px; flex-wrap: wrap; gap: 8px;">
  <div class="d-node active">Paso 1</div>
  <div class="d-arrow">
    <svg width="32" height="16" viewBox="0 0 32 16">
      <line x1="0" y1="8" x2="24" y2="8" stroke="currentColor" stroke-width="1.5"/>
      <polyline points="18,3 24,8 18,13" fill="none" stroke="currentColor" stroke-width="1.5"/>
    </svg>
  </div>
  <div class="d-node">Paso 2</div>
  <div class="d-arrow"><!-- misma flecha SVG --></div>
  <div class="d-node">Paso 3</div>
</div>
```

---

## Clases de Animación

Agregar al elemento. El JS activa con `.reveal` al hacer clic:

| Clase           | Efecto                        |
|-----------------|-------------------------------|
| `anim-from-left`| Entra desde la izquierda      |
| `anim-from-right`| Entra desde la derecha       |
| `anim-rise`     | Sube desde abajo              |
| `anim-drop`     | Cae desde arriba              |
| `anim-scale`    | Escala desde el centro        |
| `anim-fade`     | Aparece con fade              |
| `anim-blink`    | Efecto parpadeo terminal      |

**Delays disponibles:** `delay-1`, `delay-2`, `delay-3`, `delay-4`, `delay-5`

```css
/* Incluir en el <style> */
.delay-1 { animation-delay: 0.1s; }
.delay-2 { animation-delay: 0.2s; }
.delay-3 { animation-delay: 0.3s; }
.delay-4 { animation-delay: 0.4s; }
.delay-5 { animation-delay: 0.5s; }
```

---

## Cajas de Contenido

```html
<div class="box box-info">   <!-- borde azul -->
<div class="box box-success"> <!-- borde verde -->
<div class="box box-warn">   <!-- borde amber -->
<div class="box box-danger"> <!-- borde rojo -->

<!-- Dentro de cualquier box: -->
<div class="box-title">Título de la caja</div>
<p class="body-text">Contenido...</p>
```

---

## JavaScript del Sistema (siempre igual)

Incluir este script al final del `<body>`. Gestiona navegación por teclado (Espacio/→) y revelación de animaciones por clic:

```html
<script>
  let currentSlide = 0;
  const slides = document.querySelectorAll('.slide');

  // Actualiza dots del footer dinámicamente
  function updateFooterDots() {
    slides.forEach((slide, i) => {
      const dots = slide.querySelectorAll('.footer-dot');
      dots.forEach((dot, j) => {
        dot.classList.toggle('active', j === i);
      });
    });
  }

  function showSlide(index) {
    slides.forEach((slide, i) => {
      slide.style.display = (i === index) ? 'flex' : 'none';
      if (i === index) {
        const anims = slide.querySelectorAll('[class*="anim-"]');
        anims.forEach(el => el.classList.remove('reveal'));
      }
    });
    updateFooterDots();
  }

  showSlide(currentSlide);

  // Espacio o → : siguiente slide
  document.addEventListener('keydown', e => {
    if (e.key === ' ' || e.key === 'ArrowRight') {
      e.preventDefault();
      currentSlide = (currentSlide + 1) % slides.length;
      showSlide(currentSlide);
    }
    // ← : slide anterior
    if (e.key === 'ArrowLeft') {
      currentSlide = (currentSlide - 1 + slides.length) % slides.length;
      showSlide(currentSlide);
    }
  });

  // Click: revelar animaciones secuencialmente (200ms entre cada una)
  document.addEventListener('click', () => {
    const queue = slides[currentSlide].querySelectorAll('[class*="anim-"]:not(.reveal)');
    if (queue.length === 0) return;
    let idx = 0;
    const revealNext = () => {
      if (idx < queue.length) {
        queue[idx++].classList.add('reveal');
        setTimeout(revealNext, 200);
      }
    };
    revealNext();
  });
</script>
```

**Notas del JS:**
- **Espacio** o **→**: avanza al siguiente slide. Reinicia animaciones.
- **←**: retrocede al slide anterior.
- **Click**: revela el siguiente elemento animado. Cada clic revela los elementos pendientes de forma secuencial.
- Los elementos con `anim-*` que **no tienen** `reveal` en el HTML comienzan invisibles y se revelan progresivamente con cada clic.

---

## CSS de Utilidades (incluir siempre)

```css
.flex { display: flex; }
.flex-col { flex-direction: column; }
.items-center { align-items: center; }
.gap-sm { gap: 12px; }
.gap-md { gap: 20px; }
.gap-lg { gap: 40px; }
```

---

## Instrucciones para la IA al Generar una Presentación

Cuando el usuario proporciona instrucciones de slides, sigue este proceso:

1. **Identifica el tipo de cada slide** según los indicadores:
   - `Capitulo + Nombre del curso + Titulo` → **Tipo 1 (Portada)**
   - `Titulo + lista de puntos con *` → **Tipo 2 (Lista)**
   - `grafo de commits`, `DAG`, `nodos con flechas` → **Tipo 3 (Grafo Commits)**
   - `código + explicación` → **Tipo 4 (Dos columnas con código)**
   - `comparar N conceptos` → **Tipo 5 (Cards)**
   - `flujo`, `proceso`, `pasos` → **Tipo 6 (Diagrama)**

2. **Genera el HTML completo** en un solo archivo con:
   - Las fuentes de Google Fonts
   - Todo el CSS del sistema (variables + animaciones + utilidades + tipos de componentes usados)
   - Un `<div class="slide">` por cada diapositiva
   - El bloque JavaScript al final

3. **Para animaciones por pasos** (ej. "con el segundo click aparece X"):
   - Los elementos que aparecen en el **primer grupo de clicks** llevan `anim-* reveal` desde el HTML.
   - Los elementos que aparecen **después** llevan solo `anim-*` (sin `reveal`). El JS los revelará en orden DOM al hacer clic.

4. **Footer dots**: genera tantos `.footer-dot` como slides hay. El JS actualiza cuál está activo dinámicamente.

5. **Numeración**: los slides se numeran `// 01`, `// 02`, etc. en `slide-num`.

6. **Nombre del curso**: va en `footer-brand` y como `label` en slides de portada.

7. **Paleta de colores por contexto sugerido:**
   - Conceptos clave en títulos → `var(--accent-green)` (verde)
   - Términos técnicos secundarios → `var(--accent-blue)` (azul)
   - Advertencias o notas → `var(--accent-amber)` (ámbar)
   - Errores o peligros → `var(--accent-red)` (rojo)
   - Labels/etiquetas de categoría → `var(--accent-cyan)` (cyan)

---

## Plantilla Mínima Completa

```html
<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Nombre del Curso</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=JetBrains+Mono:ital,wght@0,300;0,500;0,700;1,400&family=Playfair+Display:wght@700;900&family=DM+Sans:wght@300;400;500&display=swap" rel="stylesheet">
<style>
/* [Pegar aquí TODO el CSS del sistema: :root, .slide, animaciones, componentes] */
</style>
</head>
<body>

<!-- SLIDE 1 -->
<div class="slide">
  <!-- contenido -->
</div>

<!-- SLIDE 2 -->
<div class="slide">
  <!-- contenido -->
</div>

<script>
  /* [Pegar aquí el JS del sistema] */
</script>
</body>
</html>
```

---

## Ejemplo de Instrucciones → Output Esperado

**Instrucción del usuario:**
```
Diapositiva 1:
Capitulo: Módulo 1
Nombre del curso: Git en profundidad
Titulo: Introducción
```

**HTML generado (slide 1):**
```html
<div class="slide">
  <div class="slide-inner" style="justify-content: space-between;">
    <div class="slide-header">
      <span class="slide-num">// 01</span>
      <span class="slide-section">Módulo 1</span>
    </div>
    <div style="flex: 1; display: flex; flex-direction: column; justify-content: center;">
      <div class="label anim-fade reveal" style="margin-bottom: 24px;">Git en profundidad</div>
      <h1 class="title-hero anim-from-left reveal delay-1">
        <span class="highlight">Introducción</span>
      </h1>
      <p class="subtitle anim-fade reveal delay-2">Módulo 1 · Git en profundidad</p>
    </div>
  </div>
  <div class="slide-footer">
    <span class="footer-brand">Git en profundidad</span>
    <div class="footer-dots">
      <div class="footer-dot active"></div>
      <div class="footer-dot"></div>
      <div class="footer-dot"></div>
    </div>
  </div>
</div>
```

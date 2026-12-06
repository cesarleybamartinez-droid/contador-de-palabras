# CHRONICLE Studio — Analizador de Texto y Métricas de Redacción

![Vitest](https://img.shields.io/badge/Vitest-15%2F15%20passed-success)
![Playwright E2E](https://img.shields.io/badge/Playwright_E2E-7%2F7%20passed-blue)
![Lighthouse](https://img.shields.io/badge/Lighthouse-100%2F100%2F100%2F100-brightgreen)
![Architecture](https://img.shields.io/badge/Architecture-ES_Modules_%7C_Zero_Deps-9a3412)

> Aplicación web de análisis lingüístico, telemetría de redacción y estimación de tiempos de lectura en tiempo real construida con **HTML5 Semántico**, **CSS3 Modular (Design Tokens & CSS Grid)** y **Vanilla JavaScript (ES6+ Modules)** bajo la identidad visual editorial **CHRONICLE Studio**.

---

## Características Principales

- **Análisis en Tiempo Real (60 FPS):** Conteo instantáneo sincronizado con `requestAnimationFrame` (`rAF`) para mantener la interfaz fluida incluso con textos de decenas de miles de palabras.
- **Índice Métrico y Telemetría Léxica:**
  - **Volumen de palabras reales:** Ignora secuencias aisladas de signos de puntuación (`...`, `---`, `???`) mediante expresiones regulares Unicode (`\p{L}`, `\p{N}`), respetando tildes, eñes, apóstrofes y palabras compuestas con guion.
  - **Caracteres totales** (con espacios) y **caracteres netos** (sin espacios ni saltos de línea).
  - **Oraciones:** División protegida contra falsos positivos por números decimales (ej. `3.50`).
  - **Párrafos activos:** Ignora múltiples saltos de línea vacíos consecutivos.
  - **Tiempo de Lectura Silenciosa** (~200 palabras/min) y **Tiempo de Habla / Oratoria** (~130 palabras/min).
- **Control de Pauta Editorial (Límite de Caracteres):**
  - Preajustes listos para usar: *Sin límite*, *X / Microblog (280)*, *Columna breve (500)* y *Artículo corto (1,000)*.
  - Barra de progreso accesible (`role="progressbar"`, `aria-valuenow`) con semáforo de estado: Normal (`<85%`), Alerta (`85%–100%`) y Excedido (`>100%`).
- **Cinta de Herramientas Tipográficas:**
  - Conversión instantánea a **MAYÚSCULAS** y **minúsculas**.
  - Copiado al portapapeles con `navigator.clipboard` (con fallback de compatibilidad y confirmación visual temporal).
  - Limpieza segura con diálogo de confirmación cuando el manuscrito supera los 50 caracteres.
- **Sistema de Diseño Editorial — CHRONICLE Studio:**
  - **Modo Papel Claro (Pergamino & Terracota)** y **Modo Biblioteca Nocturna (Ébano Cálido)** persistidos en `localStorage`.
  - Tipografía editorial combinada: **Fraunces** (serif literaria), **Plus Jakarta Sans** (UI legible) e **IBM Plex Mono** (folios y contadores).
  - Layout asimétrico de doble columna (`1.45fr` / `1fr`) adaptable a tablets y móviles, con altura controlada del lienzo de escritura (`min-height: 310px`, `max-height: 600px` en escritorio; `240px–500px` en móvil).
  - Accesibilidad completa con landmarks semánticos, etiquetas `visually-hidden` y regiones `aria-live="polite"`.

---

## Suite Integral de Pruebas y Calidad (QA)

El proyecto está verificado mediante una pirámide completa de pruebas automatizadas:

### 1. Pruebas Unitarias de Lógica Pura (Vitest)
- **15 / 15 pruebas aprobadas** en [`analyzer.test.js`](analyzer.test.js) (`8 ms` de ejecución de tests).
- Cobertura de casos límite: texto vacío, espacios y tabulaciones, signos solitarios, palabras con guiones/apóstrofes, caracteres Unicode con tildes/eñes, decimales en oraciones y redondeo de tiempos de lectura/oratoria.

### 2. Pruebas End-to-End en Navegador Real (Playwright)
- **7 / 7 flujos aprobados** en Chromium ([`e2e/app.spec.js`](e2e/app.spec.js)):
  1. Carga inicial con contadores en `0` y `autofocus` en el editor.
  2. Actualización en tiempo real de palabras, oraciones, párrafos y tiempo de lectura.
  3. Transformación de texto a MAYÚSCULAS y minúsculas.
  4. Activación de la barra de progreso por límite y cambio a rojo (`rgb(239, 68, 68)`) al excederlo.
  5. Alternancia entre Modo Claro y Modo Oscuro (`data-theme`).
  6. Limpieza del manuscrito y reinicio de métricas.
  7. **Prueba de estrés E2E:** pegado, cálculo y renderizado de **50,000 palabras en Chromium en `172 ms`**.

### 3. Benchmark Algorítmico y Prueba de Carga
- **Benchmark en Memoria ([`analyzer.bench.js`](analyzer.bench.js)):** Procesamiento de **~100,000 palabras (`556.64 KB`)** a través de todo el pipeline en **`29.97 ms`**.
- **Prueba de Carga HTTP (Autocannon):** **100 conexiones concurrentes** durante 10 segundos — **1,771 peticiones/segundo** con **0% de errores** y latencia media de `55 ms`.

### 4. Auditoría Web (Google Lighthouse)
- **Performance:** `100 / 100`
- **Accessibility:** `100 / 100`
- **Best Practices:** `100 / 100`
- **SEO:** `100 / 100`

---

## Arquitectura del Proyecto

Separación estricta de responsabilidades sin dependencias de terceros en producción:

- **`analyzer.js` (Dominio Puro):** Funciones matemáticas y léxicas 100% desacopladas del DOM.
- **`script.js` (Controlador UI):** Caché de nodos del DOM, sincronización `requestAnimationFrame`, eventos, portapapeles y persistencia de tema.
- **`index.html` & `style.css` (Presentación):** Estructura semántica accesible y sistema de diseño editorial con CSS Custom Properties y CSS Grid.

```text
contador_de_palabras/
├── index.html            # Estructura semántica editorial y controles accesibles
├── style.css             # Tokens CHRONICLE Studio, Grid asimétrico y temas claro/oscuro
├── script.js             # Controlador de interfaz (rAF, eventos, portapapeles y tema)
├── analyzer.js           # Módulo de lógica pura de análisis léxico
├── analyzer.test.js      # 15 pruebas unitarias (Vitest)
├── analyzer.bench.js     # Benchmark de estrés para 100,000 palabras
├── e2e/
│   └── app.spec.js       # 7 pruebas End-to-End en Chromium (Playwright)
├── playwright.config.js  # Configuración de Playwright y servidor HTTP local
├── package.json          # Scripts de pruebas y dependencias de desarrollo
├── favicon.svg           # Sello vectorial editorial SVG
├── .gitignore            # Exclusión de node_modules y reportes temporales
└── README.md             # Documentación técnica y reporte de QA
```

---

## Instalación y Comandos de Ejecución

1. Clona el repositorio e ingresa a la carpeta:
   ```bash
   git clone https://github.com/cesarleybamartinez-droid/contador-de-palabras.git
   cd contador-de-palabras
   ```

2. Instala las dependencias de desarrollo:
   ```bash
   npm install
   ```

3. Comandos disponibles:
   ```bash
   # Levantar servidor local de desarrollo
   npx http-server -p 8080 -c-1 .

   # Pruebas unitarias (Vitest)
   npm test

   # Benchmark de estrés (100,000 palabras)
   npm run bench

   # Pruebas End-to-End en Chromium (Playwright)
   npm run test:e2e

   # Prueba de carga HTTP concurrente (Autocannon)
   npm run test:load
   ```

---

## Autor

Desarrollado por **Cesar Leyba Martinez** — Proyecto 02 de Formación en Ingeniería Frontend.

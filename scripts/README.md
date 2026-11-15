# Guiones didácticos y estructura de las lecciones del curso

Esta carpeta contiene los 6 guiones completos del curso **Fundamentos de Desarrollo Web**, diseñados para estudiantes de secundaria de 12 a 17 años sin experiencia previa en programación. Cada documento detalla el cronograma por minuto, las indicaciones visuales en pantalla, la narración en off, pausas activas para la práctica en CodePen y las transiciones progresivas entre módulos (~60 minutos en total).

---

## Estructura y flujo progresivo del curso

| Lección | Título | Duración planificada | Archivo de guion | Conexión con el módulo anterior y siguiente |
|:---:|---|:---:|---|---|
| 1 | ¿Qué es el desarrollo web? | 5 min | `leccion-1-intro-desarrollo-web.md` | **Inicio:** Explica navegador, servidor, URL y la fórmula `HTML (contenido) + CSS (estilo)`. Prepara el terreno para escribir HTML en la Lección 2. |
| 2 | Introducción a HTML | 10 min | `leccion-2-introduccion-html.md` | **Basado en L1:** Pasa de la teoría a las etiquetas esenciales (`<html>`, `<head>`, `<body>`, `<title>`, `<h1>`–`<h6>`, `<p>`, `<img>`, `<a>`). Da pie a enriquecer la página en la Lección 3. |
| 3 | Añadir más elementos HTML | 8 min | `leccion-3-elementos-html.md` | **Basado en L2:** Amplía la primera página agregando listas (`<ul>`, `<li>`), imágenes con tamaño controlado (`width`) y enlaces externos. Prepara la estructura lista para estilar en la Lección 4. |
| 4 | Introducción a CSS | 12 min | `lesson-4-scripts.md` | **Basado en L2 y L3:** Aplica selectores de etiqueta, clase (`.`) e ID (`#`), tipografía, colores, modelo de caja y estado `:hover` sobre una tarjeta HTML. Prepara el proyecto completo de la Lección 5. |
| 5 | Crear una página web sencilla | 15 min | `lesson-5-scripts.md` | **Basado en L2, L3 y L4:** Integra estructura HTML semántica y reglas CSS paso a paso en una página de perfil personal, con revisión de errores comunes de conexión y sintaxis. Conduce a las buenas prácticas de cierre en la Lección 6. |
| 6 | Consejos y Próximos Pasos | 10 min | `leccion-6-consejos-proximos-pasos.md` | **Basado en L5:** Consolida lo construido con hábitos de código limpio, depuración guiada («Encuentra y corrige el error»), DevTools del navegador, validador W3C, MDN Web Docs y ruta hacia JavaScript, Flexbox y Grid. |

---

## Detalle de cada guion

### Lección 1: ¿Qué es el desarrollo web? (`leccion-1-intro-desarrollo-web.md`)
- **Objetivo:** Comprender qué es una página web, cómo llega del servidor al navegador y qué papel cumplen HTML y CSS sin escribir todavía código.
- **Ritmo y recursos:** Analogías cotidianas (delivery, casa, ropa), demostración conceptual del botón «Suscribirse», verificación de requisitos en línea (cero instalaciones) y pausa interactiva de quiz (`¿HTML o CSS?`).

### Lección 2: Introducción a HTML (`leccion-2-introduccion-html.md`)
- **Objetivo:** Dar el primer paso práctico en CodePen creando un documento HTML válido desde cero.
- **Ritmo y recursos:** Sintaxis de apertura y cierre, diferencia entre `<title>` y `<h1>`, jerarquía `<h1>`–`<h6>`, secciones `<head>` y `<body>`, párrafos, imágenes con `src`/`alt` y enlaces con `href`.

### Lección 3: Añadir más elementos HTML (`leccion-3-elementos-html.md`)
- **Objetivo:** Enriquecer la estructura HTML de la Lección 2 mediante listas, contenido visual dimensionado y navegación externa.
- **Ritmo y recursos:** Creación paso a paso de listas con `<ul>` y `<li>`, ajuste visual con `width` en `<img>` y reto práctico guiado en CodePen sobre intereses juveniles.

### Lección 4: Introducción a CSS (`lesson-4-scripts.md`)
- **Objetivo:** Dotar de identidad visual, orden y respuesta interactiva al contenido HTML construido previamente.
- **Ritmo y recursos:** Anatomía de regla CSS (`selector { propiedad: valor; }`), selectores de tipo, clase e ID, familias tipográficas, modelo de caja (`padding`, `margin: 0 auto`, `border-radius: 50%`), pseudo-clase `:hover` y errores frecuentes de principiantes.

### Lección 5: Crear una página web sencilla (`lesson-5-scripts.md`)
- **Objetivo:** Construir de principio a fin una tarjeta de perfil personal integrando todas las etiquetas HTML y propiedades CSS del curso.
- **Ritmo y recursos:** Comparación inicial con el resultado esperado, maquetado completo en `index.html`, diseño progresivo en `style.css`, demostración de cuatro errores comunes de depuración y puente hacia la lección final.

### Lección 6: Consejos y Próximos Pasos (`leccion-6-consejos-proximos-pasos.md`)
- **Objetivo:** Afianzar la autonomía del estudiante mediante buenas prácticas, diagnóstico de errores y herramientas profesionales gratuitas en el navegador.
- **Ritmo y recursos:** Reglas de sangría, comentarios y nombres semánticos, reto de depuración «Encuentra y corrige el error», recorrido por DevTools (F12), W3C Markup Validator, MDN Web Docs y panorama de siguientes aprendizajes (JavaScript y diseño responsivo).

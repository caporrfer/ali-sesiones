# CLAUDE.md — ali-sesiones

Aplicación web usada por una psicóloga para hacer sesiones terapéuticas con niños con dislexia, TDAH y dificultades de aprendizaje.

---

## Arquitectura

Aplicación **100% estática** — HTML/CSS/JS puro, sin backend, sin base de datos, sin frameworks.

- **Servidor local (obsoleto):** nginx:alpine en Docker — ya no se usa, el proyecto vive en GitHub Pages
- **Deploy actual:** GitHub Pages en `https://caporrfer.github.io/ali-sesiones/`
- **Repositorio:** `git@github.com:caporrfer/ali-sesiones.git`

### Archivos

| Archivo | Descripción |
|---------|-------------|
| `index.html` | Landing page — selector de sesiones |
| `sesion1.html` | Sesión 1: "La Zorra y el Queso" (~37 min) |
| `sesion2.html` | Sesión 2: "El Viaje del Delfín Azul" (~45 min) |
| `sesion3.html` | Sesión 3: "La Fiesta de los Sonidos" (~40 min) — conciencia fonológica M, P, vocales, R |

---

## Deploy

Solo hace falta hacer push a `master`. GitHub Pages publica automáticamente desde la rama `master` raíz.

```bash
cd /home/raspberry/docker/web-dislexia
git add .
git commit -m "descripción del cambio"
git push
```

**No hay Docker.** El contenedor `web-dislexia` fue eliminado — ya no existe imagen ni contenedor.

---

## Estructura de cada sesión

Cada sesión es un fichero HTML autocontenido con todo el CSS y JS inline. Sigue este patrón:

- **Estado JS:** `puntaje`, `actividadActual`, `hechas` (Set)
- **Navegación:** función `irA(n)` — oculta todas las `.actividad` y muestra `#actn`
- **Puntuación:** función `sumarP(n)` — acumula estrellas y lanza confetti
- **Mini-nav:** 10 botones circulares, se colorean según `hechas` y `actividadActual`
- **Barra de progreso:** actualizada por `updateNav()`
- **Pantalla final:** `#pantFin`, activada por `terminarSesion()` → `mostrarFin()`

### Clases CSS clave (compartidas)

| Clase | Uso |
|-------|-----|
| `.actividad` | Contenedor de cada actividad (oculto por defecto) |
| `.actividad.activa` | La actividad visible |
| `.actividad.color-*` | Color del borde izquierdo (naranja, verde, rosa, morado, cian, amarillo, azul) |
| `.opcion` | Botón de opción múltiple |
| `.palabra-chip` | Chip clickable para ordenar palabras/eventos |
| `.visual-item` | Tarjeta de imagen seleccionable |
| `.tarjeta-mem` | Tarjeta del juego de memoria |
| `.feedback.bien` | Feedback verde de respuesta correcta |
| `.feedback.refuerzo` | Feedback naranja de refuerzo |

---

## Sesión 1 — "La Zorra y el Queso"

**Color tema:** Naranja / Rosa

**Áreas:** Comprensión lectora, vocabulario, memoria visual, clasificación

| # | Actividad | Mecánica | Puntos |
|---|-----------|----------|--------|
| 1 | Despierta tu cuerpo | Carrusel de 5 movimientos | 5⭐ |
| 2 | Leo una historia | Texto + 2 preguntas opción múltiple | 6⭐ |
| 3 | Arma las oraciones | Chips de palabras → zona de respuesta | 6⭐ |
| 4 | Elige la imagen | Selección visual (3 opciones) | 6⭐ |
| 5 | Completa con tus palabras | 4 inputs de texto con verificación | 5⭐ |
| 6 | Juego de memoria | Memory 4 pares (emoji + palabra) | 5⭐ |
| 7 | Clasifica las palabras | Drag-to-category (seres vivos / objetos) | 5⭐ |
| 8 | Mini crucigrama | 4 pistas + inputs de texto | 5⭐ |
| 9 | Verdadero o Falso | 5 afirmaciones sobre el cuento | 5⭐ |
| 10 | Crea y siente | Elegir final + escribir + emoción | 5⭐ |

---

## Sesión 2 — "El Viaje del Delfín Azul"

**Color tema:** Azul / Cian

**Áreas:** Conciencia fonológica, velocidad lectora, comprensión lectora, memoria de trabajo, velocidad de procesamiento

| # | Actividad | Mecánica | Puntos |
|---|-----------|----------|--------|
| 1 | Despierta tu cuerpo marino | Carrusel de 5 movimientos marinos | 5⭐ |
| 2 | Leo la historia de Luna | Texto + 2 preguntas opción múltiple | 6⭐ |
| 3 | Sílabas locas | 5 palabras → elegir nº de sílabas | 10⭐ |
| 4 | Ordena la historia | 5 chips de eventos → ordenar cronológicamente | 5⭐ |
| 5 | Encuentra el sonido | 4 rondas: elegir imagen por fonema inicial/final | 12⭐ |
| 6 | Lectura rápida | 6 rondas con barra de tiempo (3s→2s) | 12⭐ |
| 7 | Memoria marina | Memory 5 pares (emoji + palabra) | 5⭐ |
| 8 | Completa las frases | 5 inputs de texto con verificación | 5⭐ |
| 9 | Simón dice marino | 4 rondas de secuencias crecientes (2→5) | 12⭐ |
| 10 | Crea y siente | Elegir final + escribir + emoción | 5⭐ |

---

## Sesión 3 — "La Fiesta de los Sonidos"

**Color tema:** Morado / Cian

**Áreas:** Conciencia fonológica focalizada — sonidos M, P, vocales (A/E/I/O/U) y R

**Público objetivo:** Niño de 6 años con TDAH

**Audio:** Web Speech API (TTS) en español (`lang: 'es-ES'`, `rate: 0.82`). Función global `decir(texto, opts)`.
Requiere HTTPS — cubierto por GitHub Pages. Los sonidos aislados difíciles de sintetizar (P, R) se complementan con etiquetas visuales "Psicólogo dice: …"

| # | Actividad | Mecánica | Sonidos | Puntos |
|---|-----------|----------|---------|--------|
| 1 | Despierta tu boca | Carrusel 5 praxias buco-faciales con botón 🔊 | M/P/vocales/R | 5⭐ |
| 2 | ¿Empieza por M o P? | 8 palabras, TTS automático, botones gigantes M/P | M / P | 8⭐ |
| 3 | Caza la vocal | 6 palabras con vocal inicial, botones A/E/I/O/U de colores | Vocales | 6⭐ |
| 4 | El León que Ruge | Mantener pulsado para rugir RRRR + marcar palabras con R | R | 8⭐ |
| 5 | Memoria de sonidos | 8 cartas / 4 pares — emparejar palabras por sonido inicial | M/P/R/vocal | 4⭐ |
| 6 | ¿Qué dibujo es? | TTS dice la palabra, 3 emojis, niño toca el correcto. 7 rondas | mezcla | 14⭐ |
| 7 | Detecta la R | SÍ / NO si la palabra lleva R en cualquier posición. 8 palabras | R | 8⭐ |
| 8 | Construye la palabra | Elegir sílaba inicial entre 2 opciones. 5 palabras | M/P/R | 10⭐ |
| 9 | Eco de vocales | Simón fonológico con A/E/I/O/U, 4 rondas crecientes | Vocales | 12⭐ |
| 10 | Retos finales | 5 retos guiados por psicólogo + estado emocional del niño | mezcla | 13⭐ |

### Función TTS — `decir(texto, opts)`

```js
function decir(texto, opts) {
  if (!('speechSynthesis' in window)) return;
  speechSynthesis.cancel();
  const u = new SpeechSynthesisUtterance(texto);
  u.lang = 'es-ES';
  u.rate = (opts && opts.rate) ? opts.rate : 0.82;
  u.pitch = (opts && opts.pitch) ? opts.pitch : 1.1;
  speechSynthesis.speak(u);
}
```

- Rate 0.82 (más lento de lo normal) y pitch 1.1 para que sea más claro para un niño de 6 años.
- Los sonidos aislados se pasan como texto imitado: `'mmmm'`, `'pa, pa, pa'`, `'rrrr'` en lugar de la letra sola.
- Primera reproducción requiere un gesto del usuario — el propio click de navegación actúa como gesto inicial.

---

## Añadir una nueva sesión

1. Copiar `sesion3.html` como base → `sesion4.html`
2. Cambiar título, colores (`--principal`, `.btn-principal`, gradientes del header), emoji del header
3. Reemplazar datos en arrays JS y actividades
4. Añadir tarjeta en `index.html` (sección `.sesiones-grid`) con nueva clase CSS `.s4`
5. Push a `master` → GitHub Pages despliega automáticamente

---

## Convenciones importantes

- **Nunca usar frameworks JS** — todo vanilla para mantenerlo ligero y funcionar offline
- **Todo CSS inline** en `<style>` dentro del mismo HTML — no hay ficheros externos
- Los colores usan **CSS custom properties** definidas en `:root` — no hardcodear colores
- Las actividades se marcan en `hechas` (Set) al completarse correctamente, no al visitarlas
- El feedback siempre usa `.feedback.bien` (verde) o `.feedback.refuerzo` (naranja) — nunca "error"
- Los textos son en **español**
- Los mensajes de ánimo usan género **masculino** en sesión 3 (niño), **femenino** en sesiones 1 y 2 (niña)
- Cada actividad incluye una `<div class="nota-docente">` con orientaciones para el psicólogo

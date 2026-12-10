# Reproductor del Wrapped

HTML del reproductor: animaciones en canvas, navegación y export de cada slide a JPG. El script de `build.md` le inyecta los datos y las tipografías. No lo edites.

````html
<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Claude Wrapped</title>
<style>
/* Tipografías del sistema (el plugin no trae ni descarga archivos de fuentes):
   principal = Avenir Next, acento = Didot itálica. En Android y Windows caen en Roboto o Segoe UI. */
:root { --paper: #FAFAF7; --ink: #0E0E14; --char: #5A5A6E; --volt: #4F3DFF; --ease: cubic-bezier(.32,.72,0,1); }
* { box-sizing: border-box; -webkit-tap-highlight-color: transparent; }
html, body { margin: 0; height: 100%; background: var(--paper); overflow: hidden; font-family: 'Avenir Next', Avenir, system-ui, -apple-system, 'Segoe UI', Roboto, sans-serif; color: var(--ink);
  user-select: none; -webkit-user-select: none; touch-action: manipulation; overscroll-behavior: none; }
#cv { position: fixed; inset: 0; width: 100%; height: 100%; display: block; }
/* Interfaz que NO se exporta: progreso, compartir, navegación, modal */
#ui { position: fixed; inset: 0; pointer-events: none; }
#bars { position: absolute; display: flex; gap: 3px; }
#bars span { flex: 1; height: 3px; border-radius: 3px; background: rgba(14,14,20,.13); overflow: hidden; }
#bars span b { display: block; height: 100%; width: 0; border-radius: 3px; background: var(--ink); }
#share svg { width: 15.5px; height: 15.5px; }
.btn { pointer-events: auto; border: 0; cursor: pointer; font: 600 13px/1 'Avenir Next', Avenir, system-ui, -apple-system, 'Segoe UI', Roboto, sans-serif; color: #fff; background: var(--ink); border-radius: 999px;
  padding: 9px 14px; display: inline-flex; align-items: center; gap: 7px; transition: transform .25s var(--ease), opacity .35s ease, background .2s; }
.btn:active { transform: scale(.94); }
.btn svg { width: 14px; height: 14px; }
#share { position: absolute; font-size: 14.5px; padding: 10px 16px; opacity: 0; transform: translateY(-4px); pointer-events: none; }
#share.on { opacity: 1; transform: none; pointer-events: auto; }
#share.pulse { animation: pulse 1.5s var(--ease) 2; }
@keyframes pulse { 0%,100% { box-shadow: 0 0 0 0 rgba(79,61,255,.5); } 60% { box-shadow: 0 0 0 12px rgba(79,61,255,0); } }
#hint { position: absolute; font: 500 12px/1 'Avenir Next', Avenir, system-ui, -apple-system, 'Segoe UI', Roboto, sans-serif; color: var(--char); opacity: 0; transition: opacity .5s; transform: translateY(-50%); white-space: nowrap; }
#hint.on { opacity: .9; animation: breathe 2.4s ease-in-out infinite; }
@keyframes breathe { 50% { opacity: .4; } }
#replay { position: absolute; display: none; background: var(--volt); transform: translateY(-50%); white-space: nowrap; }
#replay.on { display: inline-flex; }
#replay:active { transform: translateY(-50%) scale(.94); }
.nav { position: absolute; top: 50%; width: 44px; height: 44px; margin-top: -22px; border-radius: 50%; border: 1px solid rgba(14,14,20,.12); background: rgba(255,255,255,.7);
  pointer-events: auto; cursor: pointer; display: none; align-items: center; justify-content: center; color: var(--ink); transition: transform .2s var(--ease), background .2s; }
.nav:hover { background: #fff; transform: scale(1.06); }
.nav svg { width: 18px; height: 18px; }
@media (hover: hover) and (min-width: 820px) { .nav { display: flex; } }
#modal { position: fixed; inset: 0; background: rgba(14,14,20,.84); display: none; flex-direction: column; align-items: center; justify-content: center; gap: 14px; padding: 24px; z-index: 9; }
#modal.on { display: flex; }
#modal img { max-height: 70vh; max-width: 86vw; border-radius: 14px; box-shadow: 0 20px 60px rgba(0,0,0,.4); -webkit-touch-callout: default; user-select: auto; -webkit-user-select: auto; }
#modal p { color: #fff; font: 400 14px/1.4 'Avenir Next', Avenir, system-ui, -apple-system, 'Segoe UI', Roboto, sans-serif; margin: 0; text-align: center; max-width: 340px; opacity: .85; }
#modal .row { display: flex; gap: 10px; }
#modal .btn.light { background: #fff; color: var(--ink); }
#modal a.btn { text-decoration: none; background: var(--volt); }
#err { position: fixed; inset: 0; display: none; align-items: center; justify-content: center; padding: 32px; text-align: center; font: 500 16px/1.5 system-ui, sans-serif; }
</style>
</head>
<body>
<canvas id="cv"></canvas>
<div id="ui">
  <div id="bars"></div>
  <button class="btn" id="share" type="button"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round"><path d="M12 15V3M7 8l5-5 5 5M5 13v7h14v-7"/></svg><span></span></button>
  <div id="hint"></div>
  <button class="btn" id="replay" type="button"></button>
  <button class="nav" id="prev" type="button" aria-label="prev"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M15 5l-7 7 7 7"/></svg></button>
  <button class="nav" id="next" type="button" aria-label="next"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M9 5l7 7-7 7"/></svg></button>
</div>
<div id="modal"><img alt=""><p></p><div class="row"><a class="btn" download="claude-wrapped.jpg"></a><button class="btn light" type="button"></button></div></div>
<div id="err"></div>

<!-- Datos del usuario: la skill reemplaza este bloque con el JSON generado -->
<script id="wrapped-data" type="application/json">__WRAPPED_DATA__</script>

<script>
(() => {
'use strict';

// Ícono de GitHub (octicon mark-github de @primer/octicons, licencia MIT, GitHub Inc.), en un cuadro de 16x16
const GH_PATH = 'M8 0c4.42 0 8 3.58 8 8a8.013 8.013 0 0 1-5.45 7.59c-.4.08-.55-.17-.55-.38 0-.27.01-1.13.01-2.2 0-.75-.25-1.23-.54-1.48 1.78-.2 3.65-.88 3.65-3.95 0-.88-.31-1.59-.82-2.15.08-.2.36-1.02-.08-2.12 0 0-.67-.22-2.2.82-.64-.18-1.32-.27-2-.27-.68 0-1.36.09-2 .27-1.53-1.03-2.2-.82-2.2-.82-.44 1.1-.16 1.92-.08 2.12-.51.56-.82 1.28-.82 2.15 0 3.06 1.86 3.75 3.64 3.95-.23.2-.44.55-.51 1.07-.46.21-1.61.55-2.33-.66-.15-.24-.6-.83-1.23-.82-.67.01-.27.38.01.53.34.19.73.9.82 1.13.16.45.68 1.31 2.69.94 0 .67.01 1.3.01 1.49 0 .21-.15.45-.55.38A7.995 7.995 0 0 1 0 8c0-4.42 3.58-8 8-8Z';

// Estrella de los copos de la portada, vectorizada del PNG original, en un cuadro de 100x100
const SPARK_PATH = 'M45.87 99.04C45.21 98.53 44.37 97.42 43.99 96.58C43.30 95.05 43.30 95.03 45.32 85.32C46.43 79.97 47.66 73.56 48.06 71.09C48.45 68.62 48.90 66.03 49.05 65.33C49.20 64.63 49.16 64.07 48.97 64.08C48.79 64.09 45.47 68.44 41.60 73.74C34.79 83.09 27.32 91.90 25.79 92.38C25.37 92.51 24.35 92.26 23.47 91.81C22.01 91.07 21.91 90.92 22.13 89.74C22.25 89.05 22.80 87.78 23.34 86.94C24.32 85.41 32.85 74.41 39.38 66.26C44.01 60.47 44.12 60.33 43.27 60.65C42.91 60.79 36.89 64.62 29.90 69.15C17.95 76.91 17.05 77.42 14.76 77.75C12.54 78.06 12.24 78.01 11.43 77.26C10.20 76.10 10.20 73.50 11.43 72.39C13.63 70.39 19.56 66.67 28.81 61.45C34.34 58.34 38.98 55.59 39.14 55.34C39.29 55.09 39.26 54.73 39.07 54.54C38.88 54.35 34.01 54.05 28.25 53.86C16.37 53.48 4.09 52.83 2.93 52.51C2.05 52.27 0.00 49.60 0.00 48.69C-0.00 48.37 0.48 47.76 1.07 47.35C2.13 46.62 2.33 46.62 12.30 47.30C17.89 47.69 25.71 48.28 29.69 48.62C38.38 49.36 39.57 49.38 39.36 48.75C39.28 48.49 34.21 44.93 28.10 40.84C15.04 32.09 9.95 28.46 8.95 27.19C8.55 26.68 8.11 25.32 7.98 24.17C7.75 22.19 7.81 21.99 9.06 20.55C10.38 19.03 10.39 19.03 12.59 19.31C14.67 19.57 15.19 19.88 21.23 24.54C32.24 33.03 38.44 37.50 38.77 37.17C39.08 36.86 33.51 26.66 27.45 16.48C24.15 10.94 23.05 8.34 23.05 6.16C23.05 4.80 25.39 1.55 26.81 0.94C27.99 0.44 31.32 0.87 32.57 1.69C33.08 2.03 34.59 4.91 36.49 9.22C38.19 13.07 41.64 20.25 44.16 25.20C46.69 30.14 49.04 35.20 49.39 36.44C49.74 37.68 50.17 38.61 50.35 38.50C50.53 38.39 50.79 36.58 50.94 34.48C51.08 32.38 51.37 29.35 51.57 27.73C51.78 26.12 52.29 21.03 52.71 16.41C53.61 6.46 54.10 4.74 56.54 3.06C58.12 1.97 58.23 1.95 59.37 2.54C60.02 2.87 61.00 3.82 61.54 4.65L62.54 6.15L61.93 10.01C61.60 12.13 60.43 18.66 59.32 24.52C58.22 30.38 57.44 35.30 57.61 35.46C57.96 35.79 59.08 34.50 66.32 25.39C69.31 21.63 73.26 17.02 75.09 15.14L78.44 11.72L80.81 11.72L83.17 11.72L84.73 14.02L86.29 16.31L85.61 18.74C85.15 20.36 84.34 21.89 83.16 23.37C76.06 32.25 68.36 43.14 68.36 44.31C68.36 44.73 69.74 44.53 75.98 43.18C79.41 42.45 85.14 41.33 88.71 40.71L95.20 39.58L96.96 40.47C99.11 41.56 99.36 42.33 98.29 44.55C97.50 46.18 97.34 46.29 94.73 46.96C93.22 47.34 89.09 48.26 85.55 49.00C78.86 50.39 67.57 52.97 66.21 53.42C64.79 53.88 68.55 54.25 78.71 54.65C92.19 55.18 94.03 55.39 95.79 56.55C97.74 57.84 99.22 59.86 99.22 61.23C99.22 62.23 98.93 62.49 96.57 63.63L93.92 64.91L79.87 61.56C72.14 59.71 65.69 58.20 65.53 58.20C64.65 58.21 65.83 59.47 71.58 64.71C84.64 76.60 88.58 80.44 88.78 81.52C89.03 82.81 88.08 84.38 87.05 84.38C86.15 84.38 77.50 77.82 70.57 71.88C67.80 69.52 65.39 67.68 65.20 67.79C65.01 67.91 67.50 71.95 70.72 76.78C76.20 84.99 76.59 85.70 76.81 87.83C77.10 90.57 76.67 91.51 74.93 92.04C73.82 92.37 71.28 92.19 70.95 91.74C67.16 86.65 60.51 76.60 57.37 71.23C56.07 69.01 54.86 67.19 54.68 67.19C54.23 67.19 54.10 68.35 52.72 83.59C52.08 90.79 51.38 97.07 51.18 97.54C50.83 98.37 49.50 99.25 47.85 99.75C47.35 99.90 46.65 99.65 45.87 99.04Z';

/* ═════════════════════════ NÚCLEO ═════════════════════════
   Todo se dibuja en un canvas 2D con un único reloj: cada slide es una función pura
   draw(g, t, estado, live). t = segundos desde que entró la slide; live = reloj global
   (movimiento ambiente). El estado final es draw con t >= dur, así que el JPG se genera
   redibujando esa misma función a 1080x1920: lo exportado es lo que se ve. */
const W = 1080, H = 1920, M = 84, CW = W - 2 * M, TAU = Math.PI * 2;
const QY = 112;            // borde superior de la pregunta ya achicada
const TOP = 300;           // donde arranca el contenido de la respuesta
const BOTTOM = 1740;       // límite inferior del contenido (abajo va el footer)
const C = {
  paper: '#FAFAF7', ink: '#0E0E14', ink2: '#2A2A38', grey: '#5A5A6E', qg: '#3A3A48', mute: '#9A9AAB', white: '#FFFFFF',
  volt: '#4F3DFF', coral: '#FF6F61', cyan: '#00B6D6', sun: '#FFD23F', lime: '#C9F23C', red: '#F0352B',
  orange: '#FF8A1F', pink: '#FF8FD6', gold: '#FFC22E', green: '#17B978'
};

/* ───────────── Textos de interfaz (es / en). Los asteriscos marcan la palabra con acento de color ───────────── */
const STR = {
  es: {
    share: 'Compartir', busy: 'Generando…', replay: 'Ver de nuevo', tap: 'tocá para empezar', next: 'tocá para seguir',
    saveHint: 'Mantené apretada la imagen para guardarla, o descargala.', download: 'Descargar', close: 'Cerrar',
    coverSub: n => n ? `${n}, esto es lo que tus charlas dicen de vos.` : 'Esto es lo que tus charlas dicen de vos.',
    q: {
      pregunta_estupida: '¿Cuál fue la pregunta *más estúpida* que le hiciste a Claude?',
      titulo_random: '¿Cuál es el título de chat *más raro* de tu historial?',
      pedido_ambicioso: '¿Qué fue *lo más grande* que le pediste en un solo mensaje?',
      frase_del_ano: '¿Cuál fue tu *frase del año?*',
      obsesion_72h: '¿Cuál fue tu obsesión *más intensa* y *más corta?*',
      no_perdonas: '¿Qué es lo que *no le perdonás* a Claude?',
      amabilidad: '¿Cuán *amable* fuiste con Claude?',
      trabajo: '¿Cuánto fue trabajo y cuánto fue *“trabajo”?*',
      premio: '¿Qué *premio* te ganaste este año?',
      red_flag: '¿Cuál fue tu *red flag* del año?',
      eras: '¿Cuáles fueron tus *grandes momentos* de este año?',
      edad_mental: '¿Qué *edad mental* tenés según tus chats?',
      cuadro: '¿Dónde caés en *el cuadro?*',
      algo_de_vos: '¿Qué es algo de vos que *quizás no sabías?*',
      descripcion: 'Si Claude tuviera que *describirte,* ¿qué diría?'
    },
    amab: ['Hostil', 'Cortante', 'Cordial', 'Amable', 'Un sol'],
    work: ['trabajo', '“trabajo”'],
    order: ['Con orden', 'Neutral', 'Con caos'], trust: ['Acepta', 'Verifica', 'Discute'],
    axOrder: 'cómo pedís', axTrust: 'cuánto confiás', you: 'vos',
    months: ['ene', 'feb', 'mar', 'abr', 'may', 'jun', 'jul', 'ago', 'sep', 'oct', 'nov', 'dic'],
    power: 'Superpoder', krypto: 'Kriptonita',
    closeTitle: (n, y) => n ? `${n}, este fue tu ${y} con Claude.` : `Este fue tu ${y} con Claude.`,
    tl: { arq: 'Claude te describe como', edad: 'de edad mental', starter: 'Tu starter pack', work: 'fue trabajo de verdad', amab: 'Amabilidad', frase: 'Tu frase del año', cuadro: 'Tu casillero', obs: 'Tu obsesión más corta', flag: 'Tu red flag' }
  },
  en: {
    share: 'Share', busy: 'Rendering…', replay: 'Watch again', tap: 'tap to start', next: 'tap to continue',
    saveHint: 'Press and hold the image to save it, or download it.', download: 'Download', close: 'Close',
    coverSub: n => n ? `${n}, here's what your chats say about you.` : "Here's what your chats say about you.",
    q: {
      pregunta_estupida: 'What was the *dumbest question* you asked Claude?',
      titulo_random: "What's the *weirdest* chat title in your history?",
      pedido_ambicioso: 'What was *the biggest thing* you asked for in a single message?',
      frase_del_ano: 'What was your *line of the year?*',
      obsesion_72h: 'What was your *most intense,* *shortest* obsession?',
      no_perdonas: 'What do you *never forgive* Claude for?',
      amabilidad: 'How *nice* were you to Claude?',
      trabajo: 'How much was work and how much was *“work”?*',
      premio: 'What *award* did you win this year?',
      red_flag: 'What was your *red flag* of the year?',
      eras: 'What were the *big moments* of your year?',
      edad_mental: "What's your *mental age* according to your chats?",
      cuadro: 'Where do you land on *the chart?*',
      algo_de_vos: "What's something about you that *you might not know?*",
      descripcion: 'If Claude had to *describe you,* what would it say?'
    },
    amab: ['Hostile', 'Curt', 'Polite', 'Kind', 'Sunshine'],
    work: ['work', '“work”'],
    order: ['Tidy', 'Neutral', 'Chaotic'], trust: ['Accepts', 'Checks', 'Argues'],
    axOrder: 'how you ask', axTrust: 'how much you trust', you: 'you',
    months: ['jan', 'feb', 'mar', 'apr', 'may', 'jun', 'jul', 'aug', 'sep', 'oct', 'nov', 'dec'],
    power: 'Superpower', krypto: 'Kryptonite',
    closeTitle: (n, y) => n ? `${n}, this was your ${y} with Claude.` : `This was your ${y} with Claude.`,
    tl: { arq: 'Claude describes you as', edad: 'mental age', starter: 'Your starter pack', work: 'was actual work', amab: 'Niceness', frase: 'Your line of the year', cuadro: 'Your square', obs: 'Your shortest obsession', flag: 'Your red flag' }
  }
};

// Español con tuteo (para quien no usa voseo): hereda todo y cambia solo lo que tiene "vos"
STR['es-tu'] = Object.assign({}, STR.es, {
  tap: 'toca para empezar', next: 'toca para seguir',
  saveHint: 'Mantén presionada la imagen para guardarla, o descárgala.',
  coverSub: n => n ? `${n}, esto es lo que tus charlas dicen de ti.` : 'Esto es lo que tus charlas dicen de ti.',
  q: Object.assign({}, STR.es.q, {
    no_perdonas: '¿Qué es lo que *no le perdonas* a Claude?',
    amabilidad: '¿Qué tan *amable* fuiste con Claude?',
    edad_mental: '¿Qué *edad mental* tienes según tus chats?',
    cuadro: '¿Dónde caes en *el cuadro?*',
    algo_de_vos: '¿Qué es algo de ti que *quizás no sabías?*'
  }),
  axOrder: 'cómo pides', axTrust: 'cuánto confías', you: 'tú'
});

/* ───────────── Datos ───────────── */
let DATA;
try { DATA = JSON.parse(document.getElementById('wrapped-data').textContent); }
catch (e) { const el = document.getElementById('err'); el.style.display = 'flex'; el.textContent = 'No se pudieron leer los datos del Wrapped.'; return; }
const LANG = STR[DATA.lang] ? DATA.lang : 'es';
const T = STR[LANG];
document.documentElement.lang = LANG === 'en' ? 'en' : 'es';
const YEAR = DATA.year || new Date().getFullYear();
const D = DATA.slides || {};
const REDUCE = !!(window.matchMedia && window.matchMedia('(prefers-reduced-motion: reduce)').matches);

/* ───────────── Matemática y curvas ───────────── */
const clamp = (v, a, b) => v < a ? a : v > b ? b : v;
const lerp = (a, b, p) => a + (b - a) * p;
const seg = (t, a, b) => clamp((t - a) / (b - a), 0, 1);            // progreso 0..1 de t dentro de [a, b]
const eo = x => 1 - Math.pow(1 - x, 3);                             // salida suave
const eo5 = x => 1 - Math.pow(1 - x, 5);                            // salida larga
const ei = x => x * x * x;
const eio = x => x < .5 ? 4 * x * x * x : 1 - Math.pow(-2 * x + 2, 3) / 2;
const back = x => 1 + 2.7 * Math.pow(x - 1, 3) + 1.7 * Math.pow(x - 1, 2);   // se pasa un poco y vuelve
const spring = x => x <= 0 ? 0 : x >= 1 ? 1 : 1 - Math.exp(-6.5 * x) * Math.cos(10.5 * x);   // resorte amortiguado
const num = (v, d) => (typeof v === 'number' && isFinite(v)) ? v : d;
const str = v => (v == null) ? '' : String(v);
// Pseudoaleatorio con semilla: cada slide se ve igual todas las veces (y en el export)
function rng(seed) { let s = seed >>> 0 || 1; return () => (s = (s * 1664525 + 1013904223) >>> 0) / 4294967296; }

/* ───────────── Color ───────────── */
const _rgb = {};
function rgb(h) { if (_rgb[h]) return _rgb[h]; const n = parseInt(h.slice(1), 16); return _rgb[h] = [n >> 16 & 255, n >> 8 & 255, n & 255]; }
function mix(a, b, p) { if (p <= 0) return a; if (p >= 1) return b; const x = rgb(a), y = rgb(b); return `rgb(${x[0] + (y[0] - x[0]) * p | 0},${x[1] + (y[1] - x[1]) * p | 0},${x[2] + (y[2] - x[2]) * p | 0})`; }
function mixHex(a, b, p) { const x = rgb(a), y = rgb(b); return '#' + [0, 1, 2].map(k => Math.round(x[k] + (y[k] - x[k]) * p).toString(16).padStart(2, '0')).join(''); }
function rgba(h, a) { const x = rgb(h); return `rgba(${x[0]},${x[1]},${x[2]},${a})`; }
function on(h) { const x = rgb(h); return (x[0] * .299 + x[1] * .587 + x[2] * .114) > 150 ? C.ink : C.white; }   // texto legible sobre un color

/* ───────────── Texto: medir, cortar líneas y dibujar ───────────── */
const mc = document.createElement('canvas').getContext('2d');
// Familias del sistema: principal (FR) y acento en itálica (FS)
const FR = "'Avenir Next', Avenir, system-ui, -apple-system, 'Segoe UI', Roboto, sans-serif", FS = "Didot, 'Bodoni 72', ui-serif, Georgia, serif";
const F = (size, wt, fam) => fam === 'S' ? `italic 400 ${size}px ${FS}` : `${Math.round(wt)} ${size}px ${FR}`;
// Arma un bloque de texto: líneas, y posición (px, py) de cada palabra relativa al origen del bloque
function mk(text, size, o) {
  o = o || {};
  const wt = o.wt || 700, fam = o.fam || 'R', lh = o.lh || 1.1, maxW = o.maxW || CW, al = o.al || 'l';
  mc.font = F(size, wt, fam);
  const sp = mc.measureText(' ').width;
  const lines = []; let cur = { words: [], w: 0 }, idx = 0, hl = false;
  for (let raw of str(text).split(/\s+/).filter(Boolean)) {
    let h = hl;
    if (raw[0] === '*' && raw.length > 1) { h = hl = true; raw = raw.slice(1); }
    if (raw[raw.length - 1] === '*') { hl = false; raw = raw.slice(0, -1); }
    const ww = mc.measureText(raw).width;
    let nx = cur.words.length ? cur.w + sp : 0;
    if (cur.words.length && nx + ww > maxW) { lines.push(cur); cur = { words: [], w: 0 }; nx = 0; }
    cur.words.push({ s: raw, x: nx, w: ww, i: idx++, hl: h });
    cur.w = nx + ww;
  }
  if (cur.words.length) lines.push(cur);
  const bw = o.bw || maxW, flat = [];
  let w = 0;
  lines.forEach((ln, li) => {
    const ox = al === 'c' ? (bw - ln.w) / 2 : al === 'r' ? bw - ln.w : 0;
    ln.ox = ox; ln.by = size * .82 + li * size * lh;
    ln.words.forEach(wd => { wd.px = ox + wd.x; wd.py = ln.by; wd.li = li; flat.push(wd); });
    w = Math.max(w, ln.w);
  });
  return { lines, flat, size, wt, fam, lh, w, n: idx, sp, h: lines.length ? (lines.length - 1) * size * lh + size * 1.06 : 0 };
}
// Prueba tamaños de mayor a menor hasta que el texto entre en maxLines (y, si se pide, en maxH)
function fit(text, sizes, o) {
  let L;
  for (const s of sizes) { L = mk(text, s, o); if (L.lines.length <= (o.maxLines || 99) && L.w <= (o.maxW || CW) + .5 && (!o.maxH || L.h <= o.maxH)) return L; }
  return L;
}
// Texto fijo
function tx(g, L, x, y, fill, a) {
  if (a != null && a <= 0) return;
  const ga = g.globalAlpha; if (a != null) g.globalAlpha = ga * a;
  g.font = F(L.size, L.wt, L.fam); g.fillStyle = fill; g.textAlign = 'left'; g.textBaseline = 'alphabetic';
  for (const ln of L.lines) g.fillText(ln.words.map(w => w.s).join(' '), x + ln.ox, y + ln.by);
  g.globalAlpha = ga;
}
// Texto que sube desde atrás de una máscara, palabra por palabra (tipografía enmascarada)
function txRise(g, L, x, y, t, t0, fill, o) {
  o = o || {};
  const st = o.st == null ? .045 : o.st, du = o.du || .6;
  g.font = F(L.size, L.wt, L.fam); g.textAlign = 'left'; g.textBaseline = 'alphabetic';
  for (const w of L.flat) {
    const e = eo5(seg(t, t0 + w.i * st, t0 + w.i * st + du));
    if (e <= 0) continue;
    g.fillStyle = (w.hl && o.hl) ? o.hl : fill;
    if (e >= 1) { g.fillText(w.s, x + w.px, y + w.py); continue; }
    g.save(); g.beginPath(); g.rect(x + w.px - 12, y + w.py - L.size * .98, w.w + 24, L.size * 1.28); g.clip();
    g.fillText(w.s, x + w.px, y + w.py + (1 - e) * L.size * 1.15);
    g.restore();
  }
}
// Texto que aparece por líneas, subiendo unos píxeles (para descripciones)
function txFade(g, L, x, y, t, t0, fill, o) {
  o = o || {};
  const st = o.st == null ? .07 : o.st, du = o.du || .6, ga = g.globalAlpha;
  g.font = F(L.size, L.wt, L.fam); g.fillStyle = fill; g.textAlign = 'left'; g.textBaseline = 'alphabetic';
  L.lines.forEach((ln, i) => {
    const e = eo(seg(t, t0 + i * st, t0 + i * st + du));
    if (e <= 0) return;
    g.globalAlpha = ga * e;
    g.fillText(ln.words.map(w => w.s).join(' '), x + ln.ox, y + ln.by + (1 - e) * 26);
  });
  g.globalAlpha = ga;
}
// Una sola línea suelta
function line(g, s, x, y, size, wt, fill, al, fam) {
  g.font = F(size, wt, fam); g.fillStyle = fill; g.textAlign = al === 'c' ? 'center' : al === 'r' ? 'right' : 'left'; g.textBaseline = 'alphabetic';
  g.fillText(s, x, y); g.textAlign = 'left';
}
const measure = (s, size, wt, fam) => { mc.font = F(size, wt, fam); return mc.measureText(s).width; };

/* ───────────── Formas ───────────── */
function rr(g, x, y, w, h, r) {
  r = Math.max(0, Math.min(r, w / 2, h / 2));
  g.beginPath(); g.moveTo(x + r, y); g.arcTo(x + w, y, x + w, y + h, r); g.arcTo(x + w, y + h, x, y + h, r); g.arcTo(x, y + h, x, y, r); g.arcTo(x, y, x + w, y, r); g.closePath();
}
function box(g, x, y, w, h, r, fill) { if (w <= 0 || h <= 0) return; rr(g, x, y, w, h, r); g.fillStyle = fill; g.fill(); }
function circ(g, x, y, r, fill) { if (r <= 0) return; g.beginPath(); g.arc(x, y, r, 0, TAU); g.fillStyle = fill; g.fill(); }
// Baldosa clara translúcida con borde finito (para piezas neutras)
function glass(g, x, y, w, h, r, a) {
  rr(g, x, y, w, h, r); g.fillStyle = `rgba(255,255,255,${a == null ? .74 : a})`; g.fill();
  g.lineWidth = 2; g.strokeStyle = 'rgba(14,14,20,.07)'; g.stroke();
}
// Interpola dos rectángulos {x,y,w,h,r}: una misma pieza que cambia de forma
function morph(a, b, p) { return { x: lerp(a.x, b.x, p), y: lerp(a.y, b.y, p), w: lerp(a.w, b.w, p), h: lerp(a.h, b.h, p), r: lerp(a.r, b.r, p) }; }
function alpha(g, a, fn) { if (a <= 0) return; const o = g.globalAlpha; g.globalAlpha = o * Math.min(1, a); fn(); g.globalAlpha = o; }
// Dibuja algo escalado y rotado alrededor de (x, y)
function at(g, x, y, sc, rot, fn) { g.save(); g.translate(x, y); if (rot) g.rotate(rot); if (sc !== 1) g.scale(sc, sc); fn(); g.restore(); }
// Anillo que se expande y se apaga (golpe de efecto al revelar)
function burst(g, x, y, r0, r1, p, col, lw) {
  if (p <= 0 || p >= 1) return;
  g.beginPath(); g.arc(x, y, lerp(r0, r1, eo(p)), 0, TAU); g.lineWidth = (lw || 10) * (1 - p); g.strokeStyle = rgba(col, 1 - p); g.stroke();
}

/* ───────────── Pregunta: entra como protagonista y después sube sin achicarse ───────────── */
let QMAX = 112;           // tamaño máximo de la pregunta; el reproductor lo baja solo si el contenido no entra
const QGAP = 54;          // aire entre la pregunta ya subida y el contenido
function mkQ(key, o) {
  o = o || {};
  const text = T.q[key] || '';
  const sizes = [112, 104, 96, 88, 80, 72, 64, 58].filter(z => z <= QMAX);
  const L = fit(text, sizes, { wt: 800, maxW: CW, maxLines: o.maxLines || 3, lh: 1.0, al: o.al, bw: CW });
  return { L, hy: (o.cy || 860) - L.h / 2, up: o.up || 2.3, ink: o.ink || C.ink, hl: o.hl || C.volt, style: o.style || 'rise', bottom: QY + L.h };
}
// La pregunta conserva su tamaño: solo sube (palabra por palabra, apenas escalonada) y pasa a gris oscuro
function drawQ(g, t, q) {
  const L = q.L, size = L.size;
  g.textAlign = 'left'; g.textBaseline = 'alphabetic'; g.font = F(size, 800);
  for (let i = 0; i < L.flat.length; i++) {
    const a = L.flat[i];
    const e = seg(t, .12 + i * .05, .12 + i * .05 + .62);
    if (e <= 0) continue;
    const p = eio(seg(t, q.up + i * .014, q.up + .82 + i * .014));
    const x = M + a.px, y = lerp(q.hy, QY, p) + a.py;
    g.fillStyle = p <= 0 ? (a.hl ? q.hl : q.ink) : mix(a.hl ? q.hl : q.ink, C.qg, Math.min(1, p * 1.5));
    if (e >= 1) { g.fillText(a.s, x, y); continue; }
    const k = eo5(e);
    g.save();
    if (q.style === 'drop') { g.globalAlpha *= Math.min(1, e * 3); g.translate(x + a.w / 2, y - (1 - back(e)) * 150); g.rotate((1 - k) * (i % 2 ? .22 : -.22)); g.fillText(a.s, -a.w / 2, 0); }
    else if (q.style === 'pop') { g.globalAlpha *= Math.min(1, e * 3); g.translate(x + a.w / 2, y - size * .3); const sc = .4 + .6 * back(e); g.scale(sc, sc); g.fillText(a.s, -a.w / 2, size * .3); }
    else if (q.style === 'slide') { g.globalAlpha *= Math.min(1, e * 2.5); g.fillText(a.s, x + (1 - k) * 220, y); }
    else { g.beginPath(); g.rect(x - 14, y - size * .98, a.w + 28, size * 1.28); g.clip(); g.fillText(a.s, x, y + (1 - k) * size * 1.15); }
    g.restore();
  }
}

/* ───────────── Respuesta: título con el valor + descripción de 1 o 2 oraciones ───────────── */
function mkA(value, detail, o) {
  o = o || {};
  const w = o.w || CW, al = o.al, maxH = o.maxH || 9999;
  const vs = o.vs || [92, 84, 76, 68, 62, 56, 50, 46], ds = o.ds || [46, 44, 42, 40, 38, 36, 34];
  let v, d, i = 0, j = 0;
  for (let guard = 0; guard < 20; guard++) {
    v = fit(value, vs.slice(i), { wt: 800, maxW: w, maxLines: o.vl || 4, lh: 1.04, al, bw: w });
    d = mk(detail, ds[j], { wt: 400, maxW: w, lh: 1.36, al, bw: w });
    if (v.h + 34 + d.h <= maxH) break;
    if (j < ds.length - 1 && (j <= i || i >= vs.length - 1)) j++; else if (i < vs.length - 1) i++; else break;
  }
  return { v, d, gap: 34, h: v.h + 34 + d.h };
}
function drawA(g, t, a, x, y, t0, o) {
  o = o || {};
  txRise(g, a.v, x, y, t, t0, o.col || C.ink, { st: .04 });
  txFade(g, a.d, x, y + a.v.h + a.gap, t, t0 + .3 + a.v.n * .02, o.dcol || C.ink2);
}

/* ───────────── Fondo: formas irregulares desenfocadas que se mueven ─────────────
   Se pintan en un canvas chico y se estiran: eso las desenfoca gratis y rinde bien en celulares. */
const bgc = document.createElement('canvas'), bgx = bgc.getContext('2d');
let blobFrom = null, blobTo = null, blobT0 = 0;
function blobState(now) {
  if (!blobFrom) return blobTo;
  const p = eio(seg(now, blobT0, blobT0 + 1.3));
  if (p >= 1) { blobFrom = null; return blobTo; }
  return blobTo.map((b, i) => { const a = blobFrom[i] || b; return [mixHex(a[0], b[0], p), lerp(a[1], b[1], p), lerp(a[2], b[2], p), lerp(a[3], b[3], p), lerp(a[4], b[4], p)]; });
}
function setBlobs(cfg, now) { blobFrom = blobTo ? blobState(now).map(b => b.slice()) : null; blobTo = cfg; blobT0 = now; }
// Pinta los blobs en coordenadas de lienzo (1080x1920). El contexto ya viene transformado.
function paintBlobs(c, st, live) {
  st.forEach((b, i) => {
    const [col, x, y, r, a] = b, sp = .16 + i * .045;
    for (let k = 0; k < 3; k++) {
      const an = live * sp * (k % 2 ? 1 : -1.3) + k * 2.1 + i * 1.7;
      const cx = x + Math.cos(an) * r * .42, cy = y + Math.sin(an * .8 + k) * r * .42, rad = r * (.62 + .13 * k);
      c.save(); c.translate(cx, cy); c.rotate(an * .6 + i); c.scale(1, .58 + .14 * k);
      const gr = c.createRadialGradient(0, 0, 0, 0, 0, rad);
      gr.addColorStop(0, rgba(col, a)); gr.addColorStop(.45, rgba(col, a * .6)); gr.addColorStop(1, rgba(col, 0));
      c.fillStyle = gr; c.beginPath(); c.arc(0, 0, rad, 0, TAU); c.fill(); c.restore();
    }
  });
}
// Fondo completo sobre el contexto destino. rect = zona de destino en px del destino; s, ox, oy = cómo cae el lienzo ahí.
function drawBG(g, dw, dh, s, ox, oy, live, now) {
  const k = 1 / 7, bw = Math.max(2, Math.ceil(dw * k)), bh = Math.max(2, Math.ceil(dh * k));
  if (bgc.width !== bw || bgc.height !== bh) { bgc.width = bw; bgc.height = bh; }
  bgx.setTransform(1, 0, 0, 1, 0, 0); bgx.fillStyle = C.paper; bgx.fillRect(0, 0, bw, bh);
  bgx.setTransform(s * bw / dw, 0, 0, s * bh / dh, ox * bw / dw, oy * bh / dh);
  paintBlobs(bgx, blobState(now), live);
  g.imageSmoothingEnabled = true; g.imageSmoothingQuality = 'high';
  g.drawImage(bgc, 0, 0, bw, bh, 0, 0, dw, dh);
}

/* ───────────── Footer: ícono de GitHub + repo en gris, separador fino y "ambolt" en negro bold ───────────── */
const ghPath = new Path2D(GH_PATH);
function drawFooter(g) {
  const by = 1850, rx = W - M;
  line(g, 'ambolt', rx, by, 40, 800, C.ink, 'r');
  const lw = measure('ambolt', 40, 800);
  const sx = rx - lw - 22;
  g.fillStyle = 'rgba(14,14,20,.22)'; g.fillRect(sx - 1, by - 30, 2, 34);
  line(g, 'ambolt-ai/plugins', sx - 22, by - 1, 27, 500, C.grey, 'r');
  const tw = measure('ambolt-ai/plugins', 27, 500);
  // El octicon mide 16x16: se escala a 30px y se pinta del mismo gris que el texto
  g.save(); g.translate(sx - 22 - tw - 12 - 30, by - 1 - 9.5 - 15); g.scale(30 / 16, 30 / 16);
  g.fillStyle = C.grey; g.fill(ghPath); g.restore();
}

/* ───────────── Copos de la portada: la estrella en tres enfoques (nítida, suave, muy desenfocada) ─────────────
   El desenfoque se precalcula una sola vez (el filtro blur de canvas no existe en Safari), así que dibujarlos es barato. */
// La estrella se pinta una vez en un canvas de 256px (mismo encuadre que el PNG original) y se usa como imagen
const sparkImg = (() => {
  const c = document.createElement('canvas'); c.width = c.height = 256;
  const x = c.getContext('2d'); x.scale(2.56, 2.56); x.fillStyle = '#000'; x.fill(new Path2D(SPARK_PATH));
  return c;
})();
let sparkSprites = null;
function blurCanvas(src, radius) {
  const n = src.width, c = document.createElement('canvas'); c.width = c.height = n;
  const x = c.getContext('2d'); x.drawImage(src, 0, 0);
  if (radius < 1) return c;
  const im = x.getImageData(0, 0, n, n), d = im.data, len = n * n;
  let a = new Float32Array(len * 4), b = new Float32Array(len * 4);
  for (let i = 0; i < len; i++) { const al = d[i * 4 + 3] / 255; a[i * 4] = d[i * 4] * al; a[i * 4 + 1] = d[i * 4 + 1] * al; a[i * 4 + 2] = d[i * 4 + 2] * al; a[i * 4 + 3] = d[i * 4 + 3]; }
  const pass = (s, t, dx, dy) => { for (let yy = 0; yy < n; yy++) for (let xx = 0; xx < n; xx++) for (let ch = 0; ch < 4; ch++) {
    let sum = 0; for (let k = -radius; k <= radius; k++) { const px = clamp(xx + k * dx, 0, n - 1), py = clamp(yy + k * dy, 0, n - 1); sum += s[(py * n + px) * 4 + ch]; }
    t[(yy * n + xx) * 4 + ch] = sum / (2 * radius + 1); } };
  for (let r = 0; r < 2; r++) { pass(a, b, 1, 0); pass(b, a, 0, 1); }
  for (let i = 0; i < len; i++) { const al = a[i * 4 + 3] / 255 || 1; d[i * 4] = a[i * 4] / al; d[i * 4 + 1] = a[i * 4 + 1] / al; d[i * 4 + 2] = a[i * 4 + 2] / al; d[i * 4 + 3] = a[i * 4 + 3]; }
  x.putImageData(im, 0, 0); return c;
}
// Tiñe un sprite de un color sólido conservando su transparencia
function tint(src, color) {
  const c = document.createElement('canvas'); c.width = src.width || src.naturalWidth; c.height = src.height || src.naturalHeight;
  const x = c.getContext('2d'); x.drawImage(src, 0, 0, c.width, c.height);
  x.globalCompositeOperation = 'source-in'; x.fillStyle = color; x.fillRect(0, 0, c.width, c.height);
  return c;
}
// Los copos van en escala de grises: cada tono tiene sus tres enfoques (nítido, suave, muy desenfocado)
const SPARK_GREYS = ['#5E5E6A', '#7C7C88', '#9A9AA6', '#B6B6C0', '#CFCFD6'];
function getSparks() {
  if (sparkSprites) return sparkSprites;
  const n = 96, base = document.createElement('canvas'); base.width = base.height = n;
  base.getContext('2d').drawImage(sparkImg, n * .16, n * .16, n * .68, n * .68);      // con margen para que el desenfoque no se corte
  const sharp = sparkImg, soft = blurCanvas(base, 2), blurry = blurCanvas(base, 4);
  sparkSprites = SPARK_GREYS.map(col => [tint(sharp, col), tint(soft, col), tint(blurry, col)]);
  return sparkSprites;
}

const SC = [];   // lista de slides: { key, blobs, init(d) -> estado con .dur, draw(g, t, s, live) }

/* ═════════════════════════ SLIDES 0 a 5 ═════════════════════════ */

/* 0 · Portada: el año entra en cuatro baldosas gigantes, se acomodan en fila y sube el título */
SC.push({ key: 'cover',
  blobs: [[C.volt, 200, 380, 760, .5], [C.coral, 940, 820, 700, .46], [C.cyan, 240, 1500, 760, .42], [C.sun, 900, 1640, 560, .4]],
  init() {
    let size = 250; while (size > 120 && measure('Wrapped', size, 800) > CW) size -= 4;
    const sub = fit(T.coverSub(DATA.name), [58, 52, 46, 40], { wt: 500, maxW: CW, maxLines: 3, lh: 1.2 });
    // copos: pocos, con semilla. z = distancia (0 lejos, 1 muy cerca); el foco está en el medio
    const r = rng(404), flakes = Array.from({ length: 13 }, (_, i) => {
      const z = i < 6 ? r() * .34 : i < 10 ? .4 + r() * .25 : .78 + r() * .22;
      return { z, size: 26 + z * z * 210, x: r(), y: r(), vy: 26 + z * 62, ph: r() * TAU, rs: (r() - .5) * .5, sw: 14 + r() * 26, sf: .35 + r() * .35,
        sprite: z < .2 ? 2 : z < .4 ? 1 : z < .7 ? 0 : z < .86 ? 1 : 2, a: z < .4 ? .4 + z * .5 : z < .7 ? .66 : .5,
        grey: Math.floor(r() * 5) };   // tono de gris de cada copo
    });
    return { flakes, size, sub, digits: String(YEAR).split(''), cols: [C.volt, C.coral, C.cyan, C.sun], up: 1.4, dur: 4.4 };
  },
  draw(g, t, s, live) {
    const Y = s.Y;
    const n = s.digits.length, ty = 330, rowY = ty + s.size * 1.98 + 70;
    const tw = (CW - (n - 1) * 22) / n, th = tw * 1.28;
    const dirs = [[-1, 0], [0, -1], [0, 1], [1, 0]], rots = [-.05, .04, .03, -.045];
    // copos: caen en diagonal, lentos, con vaivén y rotación suave; van detrás de todo
    const sp = getSparks();
    if (sp) { const appear = eo(seg(t, .6, 2.6)); for (const f of s.flakes) {
      const span = H + 2 * f.size, spanX = W + 2 * f.size, sz = f.sprite ? f.size / .68 : f.size;
      const y = ((f.y * span + live * f.vy) % span) - f.size, x = ((f.x * spanX + live * f.vy * .42 + Math.sin(live * f.sf + f.ph) * f.sw) % spanX + spanX) % spanX - f.size;
      const edge = Math.min(1, (x + f.size) / 160, (W + f.size - x) / 160, (y + f.size) / 160, (H + f.size - y) / 160);
      if (edge <= 0) continue;
      g.save(); g.globalAlpha = f.a * appear * edge; g.translate(x, y); g.rotate(f.ph + live * f.rs); g.drawImage(sp[f.grey][f.sprite], -sz / 2, -sz / 2, sz, sz); g.restore();
    } }
    // título: dos líneas enormes que suben desde una máscara
    ['Claude', 'Wrapped'].forEach((wd, i) => {
      const L = mk(wd, s.size, { wt: 800 });
      txRise(g, L, M - s.size * .02, ty + i * s.size * .94, t, 1.75 + i * .16, C.ink, { du: .8 });
    });
    s.digits.forEach((dg, i) => {
      const cgrid = i % 2, rgrid = i / 2 | 0;
      const A = { x: M + cgrid * 468, y: 400 + rgrid * 620, w: 444, h: 590, r: 90 };
      const B = { x: M + i * (tw + 22), y: rowY, w: tw, h: th, r: 44 };
      const e = spring(seg(t, .08 + i * .13, 1.1 + i * .13));
      const p = eio(seg(t, 1.45 + i * .07, 2.35 + i * .07));
      const b = morph(A, B, p), d = dirs[i % 4];
      const bob = Math.sin(live * 1.25 + i * 1.3) * 9 * p;
      const cx = b.x + b.w / 2 + d[0] * 1300 * (1 - e), cy = b.y + b.h / 2 + d[1] * 2000 * (1 - e) + bob;
      at(g, cx, cy, 1, lerp(rots[i % 4], rots[i % 4] * -.7, p) + Math.sin(live * .9 + i) * .012 * p, () => {
        box(g, -b.w / 2, -b.h / 2, b.w, b.h, b.r, s.cols[i % 4]);
        const fs = b.h * .66;
        g.font = F(fs, 800); g.fillStyle = on(s.cols[i % 4]); g.textAlign = 'center'; g.textBaseline = 'alphabetic';
        g.fillText(dg, 0, fs * .355); g.textAlign = 'left';
      });
    });
    txFade(g, s.sub, M, rowY + th + 70, t, 2.75, C.ink2, { st: .1, du: .7 });
  }
});

/* 1 · Pregunta más estúpida: un signo de pregunta gigante que termina de fondo de un chat */
SC.push({ key: 'pregunta_estupida',
  blobs: [[C.coral, 860, 520, 760, .48], [C.sun, 160, 1100, 620, .4], [C.volt, 900, 1600, 640, .3], [C.pink, 200, 300, 500, .4]],
  init(d, Y) {
    const q = mkQ('pregunta_estupida', { hl: C.volt, style: 'drop' });
    Y = q.bottom + QGAP + Y;
    const v = fit(d.value, [76, 70, 64, 58, 52, 46], { wt: 700, maxW: CW - 150, maxLines: 4, lh: 1.1 });
    const bw = Math.max(v.w + 108, 320), bh = v.h + 92, bx = W - M - bw, by = Y + 40;
    const ry = by + bh + 30;
    const dt = fit(d.detail, [46, 44, 42, 40, 38, 36, 34], { wt: 400, maxW: CW, maxLines: 7, lh: 1.36 });
    const dy = ry + 116 + 64, db = dy + dt.h;
    const avail = BOTTOM - db - 30, size = clamp(avail / .72, 0, 760);
    return { Y, q, v, bw, bh, bx, by, ry, dt, dy, qs: size, qx: W - M - size * .26, qy: BOTTOM - size * .36 + 20, bottom: db + 330, dur: q.up + 3.1 };
  },
  draw(g, t, s, live) {
    const Y = s.Y;
    const up = s.q.up, p = eio(seg(t, up, up + .95)), e = spring(seg(t, .15, 1.3));
    // el "?" gigante
    const size = lerp(1500, s.qs, p), cx = lerp(770, s.qx, p), cy = lerp(930, s.qy, p);
    if (size > 150) at(g, cx, cy, .2 + .8 * e, lerp(-.16, .2, p) + Math.sin(live * 1.1) * .04 - (1 - e) * .8, () => {
      g.font = F(size, 800); g.fillStyle = C.coral; g.textAlign = 'center'; g.textBaseline = 'middle'; g.globalAlpha *= Math.min(1, e * 3);
      g.fillText('?', 0, 0); g.textAlign = 'left'; g.textBaseline = 'alphabetic';
    });
    drawQ(g, t, s.q);
    // el mensaje del usuario como burbuja
    const b = spring(seg(t, up + .45, up + 1.3));
    if (b > 0) at(g, s.bx + s.bw, s.by + s.bh, .3 + .7 * b, (1 - b) * .08, () => {
      g.globalAlpha *= Math.min(1, b * 4);
      rr(g, -s.bw, -s.bh, s.bw, s.bh, 46); g.fillStyle = C.ink; g.fill();
      g.beginPath(); g.moveTo(-70, -8); g.quadraticCurveTo(-18, 6, 14, 30); g.quadraticCurveTo(-34, 34, -96, -2); g.closePath(); g.fill();
    });
    txRise(g, s.v, s.bx + 54, s.by + 44, t, up + .8, C.white, { st: .035, du: .5 });
    // la respuesta de Claude: tres puntitos que no terminan nunca
    const r = spring(seg(t, up + 1.5, up + 2.2));
    if (r > 0) at(g, M, s.ry + 116, .4 + .6 * r, 0, () => {
      g.globalAlpha *= Math.min(1, r * 4);
      glass(g, 0, -116, 214, 116, 46, .92);
      for (let k = 0; k < 3; k++) circ(g, 62 + k * 45, -58 - Math.max(0, Math.sin(live * 5.2 - k * .7)) * 13, 13, k === 1 ? C.coral : C.mute);
    });
    txFade(g, s.dt, M, s.dy, t, up + 2.0, C.ink2);
  }
});

/* 2 · Título más raro: el historial gira como un tambor y frena en el elegido */
SC.push({ key: 'titulo_random',
  blobs: [[C.sun, 300, 640, 780, .5], [C.cyan, 900, 980, 640, .4], [C.volt, 480, 1560, 620, .26], [C.lime, 900, 300, 460, .4]],
  init(d, Y) {
    const q = mkQ('titulo_random', { hl: C.volt, style: 'pop', cy: 900, al: 'c' });
    Y = q.bottom + QGAP + Y;
    const v = fit(d.value, [92, 82, 72, 64, 56, 48], { wt: 800, maxW: CW - 100, maxLines: 3, lh: 1.04 });
    const rowH = 112, gap = 14, hlH = Math.max(rowH + 44, v.h + 84), y0 = Y + 10;
    const yHl = y0 + 2 * (rowH + gap), listH = 4 * (rowH + gap) + hlH;
    const a = mk(d.detail, 46, { wt: 400, maxW: CW, lh: 1.36 });
    const r = rng(77), bars = Array.from({ length: 40 }, () => 220 + r() * 420);
    return { Y, q, v, rowH, gap, hlH, y0, yHl, listH, a, bars, dy: y0 + listH + 46, bottom: y0 + listH + 46 + a.h, dur: q.up + 4.0 };
  },
  draw(g, t, s, live) {
    const Y = s.Y;
    const up = s.q.up, P = s.rowH + s.gap;
    const e = spring(seg(t, .05, 1.0)), p = eio(seg(t, up, up + .9));
    const land = up + 2.5, grow = spring(seg(t, land, land + .8));
    const hh = lerp(s.rowH, s.hlH, grow);
    const A = { x: 10, y: 370, w: 1060, h: 1060, r: 530 }, B = { x: M, y: s.yHl + (s.hlH - hh) / 2, w: CW, h: hh, r: 34 };
    const b = morph(A, B, p), bump = 1 + .035 * Math.sin(Math.PI * seg(t, land, land + .45));
    // el disco amarillo de la intro se convierte en la fila elegida
    at(g, b.x + b.w / 2, b.y + b.h / 2, (.001 + e) * bump, (1 - p) * Math.sin(live * .7) * .03, () => box(g, -b.w / 2, -b.h / 2, b.w, b.h, b.r, C.sun));
    drawQ(g, t, s.q);
    // filas del historial (sin texto inventado: son siluetas) que pasan a toda velocidad
    const sc = (1 - eo5(seg(t, up + .55, land))) * 26 * P, mid = s.yHl + s.hlH / 2, show = seg(t, up + .5, up + .9);
    if (show > 0) for (let k = -30; k <= 3; k++) {
      if (k === 0) continue;
      const push = (k < 0 ? -1 : 1) * (hh - s.rowH) / 2;
      const y = s.yHl + (s.hlH - s.rowH) / 2 + k * P + sc + push, c = y + s.rowH / 2;
      const fade = Math.max(0, 1 - Math.pow(Math.abs(c - mid) / (2.75 * P), 2.4));
      if (fade <= .01) continue;
      alpha(g, fade * show, () => {
        glass(g, M, y, CW, s.rowH, 30, .8);
        circ(g, M + 58, c, 22, 'rgba(14,14,20,.12)');
        box(g, M + 104, c - 11, s.bars[(k + 40) % 40], 22, 11, 'rgba(14,14,20,.12)');
      });
    }
    // el título elegido llega con el tambor
    const vy = s.yHl + (s.hlH - s.v.h) / 2 + 4 + sc;
    if (sc < 3 * P) alpha(g, 1 - sc / (3 * P), () => tx(g, s.v, M + 50, vy, C.ink));
    burst(g, W / 2, mid, 200, 760, seg(t, land, land + .7), C.sun, 16);
    txFade(g, s.a, M, s.dy, t, land + .45, C.ink2);
  }
});

/* 3 · Pedido más ambicioso: un bloque violeta se vuelve la caja de mensaje y el pedido se escribe solo */
SC.push({ key: 'pedido_ambicioso',
  blobs: [[C.volt, 780, 700, 820, .46], [C.cyan, 180, 520, 560, .36], [C.coral, 300, 1620, 620, .32], [C.pink, 920, 1340, 500, .34]],
  init(d, Y) {
    const q = mkQ('pedido_ambicioso', { ink: C.white, hl: C.lime, cy: 880 });
    Y = q.bottom + QGAP + Y;
    const v = fit(d.value, [72, 66, 60, 54, 48, 44], { wt: 600, maxW: CW - 112, maxLines: 7, lh: 1.14 });
    const total = v.flat.reduce((n, w) => n + w.s.length + 1, 0);
    const lineH = v.size * v.lh, base = 64 + v.size * 1.06 + 44 + 92 + 44;
    const hFin = base + (v.lines.length - 1) * lineH, y = Y + 20;
    // en qué carácter empieza cada línea, para que la caja crezca a medida que se escribe
    const starts = []; let c = 0; v.lines.forEach(ln => { starts.push(c); ln.words.forEach(w => c += w.s.length + 1); });
    const ty0 = q.up + 1.0, tyD = clamp(total * .03, 1.3, 2.6), send = ty0 + tyD + .3;
    const a = mk(d.detail, 46, { wt: 400, maxW: CW, lh: 1.36 });
    return { Y, q, v, total, lineH, base, hFin, y, starts, ty0, tyD, send, a, bottom: y + hFin + 54 + a.h, dur: send + 1.5 };
  },
  draw(g, t, s, live) {
    const Y = s.Y;
    const up = s.q.up, e = spring(seg(t, .05, 1.0)), p = eio(seg(t, up, up + .9));
    const cp = seg(t, s.ty0, s.ty0 + s.tyD) * s.total;
    let li = 0; while (li < s.starts.length - 1 && s.starts[li + 1] <= cp) li++;
    const nextStart = li < s.starts.length - 1 ? s.starts[li + 1] : s.total;
    const f = (cp - s.starts[li]) / Math.max(1, nextStart - s.starts[li]);
    const eff = li === 0 ? 0 : li - 1 + eo(Math.min(1, f * 4));
    const h = s.base + eff * s.lineH;
    const A = { x: 28, y: 400, w: 1024, h: 980, r: 96 }, B = { x: M, y: s.y, w: CW, h, r: 52 };
    const b = morph(A, B, p);
    at(g, b.x + b.w / 2, b.y + b.h / 2, .001 + e, lerp(-.018, 0, p) - (1 - e) * .3, () => box(g, -b.w / 2, -b.h / 2, b.w, b.h, b.r, C.volt));
    drawQ(g, t, s.q);
    if (p >= 1 || t > s.ty0 - .3) {
      // texto escrito hasta el carácter cp
      g.font = F(s.v.size, 600); g.fillStyle = C.white; g.textAlign = 'left'; g.textBaseline = 'alphabetic';
      let n = 0, cxr = M + 56, cyr = s.y + 64 + s.v.size * .82;
      const shown = Math.floor(cp);
      for (const w of s.v.flat) {
        if (n >= shown) break;
        const part = w.s.slice(0, shown - n);
        g.fillText(part, M + 56 + w.px, s.y + 64 + w.py);
        cxr = M + 56 + w.px + g.measureText(part).width; cyr = s.y + 64 + w.py;
        n += w.s.length + 1;
      }
      const typing = t < s.send;
      if (typing && (t < s.ty0 || cp < s.total ? true : (live * 2.4 | 0) % 2 === 0)) box(g, cxr + 6, cyr - s.v.size * .8, 5, s.v.size * .98, 2, C.lime);
      // barra de abajo: el "+" y el botón de enviar
      const by = b.y + b.h - 44 - 46, k = seg(t, up + .7, up + 1.0);
      alpha(g, k, () => {
        g.lineWidth = 4; g.strokeStyle = 'rgba(255,255,255,.5)'; g.lineCap = 'round';
        g.beginPath(); g.arc(M + 56 + 40, by, 40, 0, TAU); g.stroke();
        g.beginPath(); g.moveTo(M + 96 - 16, by); g.lineTo(M + 96 + 16, by); g.moveTo(M + 96, by - 16); g.lineTo(M + 96, by + 16); g.stroke();
        const sp = spring(seg(t, s.send, s.send + .7)), sx = W - M - 56 - 46;
        burst(g, sx, by, 46, 150, seg(t, s.send, s.send + .7), C.white, 10);
        at(g, sx, by, 1 + .28 * Math.sin(Math.PI * Math.min(1, sp)) * (1 - sp * .0), 0, () => {
          circ(g, 0, 0, 46, t >= s.send ? C.lime : 'rgba(255,255,255,.3)');
          g.lineWidth = 7; g.strokeStyle = t >= s.send ? C.ink : C.volt; g.lineCap = 'round'; g.lineJoin = 'round';
          g.beginPath(); g.moveTo(0, 18); g.lineTo(0, -17); g.moveTo(-15, -3); g.lineTo(0, -18); g.lineTo(15, -3); g.stroke();
        });
      });
    }
    txFade(g, s.a, M, s.y + s.hFin + 54, t, s.send + .35, C.ink2);
  }
});

/* 4 · Frase del año: comillas gigantes que se abren como telón, y la frase cae palabra por palabra */
SC.push({ key: 'frase_del_ano',
  blobs: [[C.lime, 240, 620, 720, .5], [C.coral, 900, 500, 600, .4], [C.cyan, 820, 1500, 660, .34], [C.sun, 220, 1500, 520, .36]],
  init(d, Y) {
    const q = mkQ('frase_del_ano', { hl: C.coral, cy: 900, style: 'slide' });
    Y = q.bottom + QGAP + Y;
    const v = fit(d.value, [190, 170, 150, 132, 116, 100, 88], { fam: 'S', wt: 400, maxW: CW, maxLines: 4, lh: .98 });
    const vy = Y + 250;
    const a = mk(d.detail, 46, { wt: 400, maxW: CW, lh: 1.36 });
    const last = v.lines[v.lines.length - 1];
    return { Y, q, v, vy, a, last, t0: q.up + .75, dy: vy + v.h + 96, bottom: vy + v.h + 96 + a.h, dur: q.up + .75 + v.n * .24 + 1.9 };
  },
  draw(g, t, s, live) {
    const Y = s.Y;
    const up = s.q.up, p = eio(seg(t, up, up + .9)), e1 = spring(seg(t, .1, 1.1)), e2 = spring(seg(t, .25, 1.25));
    g.textBaseline = 'alphabetic';
    // comilla de apertura: de gigante a marca de la cita
    const s1 = lerp(1250, 560, p);
    g.font = F(s1, 400, 'S'); g.fillStyle = C.coral; g.textAlign = 'left';
    g.fillText('“', lerp(M - 60, M - 28, p) - (1 - e1) * 900, lerp(1190, Y + 425, p) + Math.sin(live * .9) * 8 * (1 - p));
    // comilla de cierre: se va por la derecha
    if (p < 1) { g.font = F(1250, 400, 'S'); g.globalAlpha = 1 - p; g.textAlign = 'right'; g.fillText('”', W - M + 60 + (1 - e2) * 900 + p * 500, 2060 + Math.cos(live * .9) * 8); g.globalAlpha = 1; g.textAlign = 'left'; }
    drawQ(g, t, s.q);
    // la frase, palabra por palabra, a ritmo
    g.font = F(s.v.size, 400, 'S'); g.fillStyle = C.ink;
    for (const w of s.v.flat) {
      const ti = s.t0 + w.i * .24, e = seg(t, ti, ti + .38);
      if (e <= 0) continue;
      if (e >= 1) { g.fillText(w.s, M + w.px, s.vy + w.py); continue; }
      at(g, M + w.px + w.w / 2, s.vy + w.py - s.v.size * .25, lerp(1.45, 1, back(e)), (1 - eo(e)) * (w.i % 2 ? .06 : -.06), () => { g.globalAlpha *= Math.min(1, e * 3); g.fillText(w.s, -w.w / 2, s.v.size * .25); });
    }
    // subrayado que se dibuja de izquierda a derecha
    const tu = s.t0 + s.v.n * .24 + .1, u = eo5(seg(t, tu, tu + .7));
    if (u > 0) {
      const uy = s.vy + s.last.by + s.v.size * .2, x0 = M + s.last.ox, x1 = x0 + s.last.w * u;
      g.beginPath(); g.moveTo(x0, uy + 6);
      for (let x = x0; x <= x1; x += 12) g.lineTo(x, uy + 6 + Math.sin((x - x0) / 46) * 7);
      g.lineWidth = 12; g.lineCap = 'round'; g.lineJoin = 'round'; g.strokeStyle = C.coral; g.stroke();
    }
    txFade(g, s.a, M, s.dy, t, tu + .45, C.ink2);
  }
});

/* 5 · Obsesión de 72 horas: el año como un sismógrafo calmo, con un único pico */
function monthFrac(range) {
  const r = str(range).toLowerCase(), all = [STR.es.months, STR.en.months, ['', '', '', '', '', '', '', '', 'set', '', '', '']];
  let best = -1, pos = 1e9;
  all.forEach(list => list.forEach((m, i) => { if (!m) return; const k = r.indexOf(m); if (k >= 0 && k < pos) { pos = k; best = i; } }));
  if (best < 0) return { f: .5, m: -1 };
  const dm = /\d+/.exec(r), day = dm ? clamp(+dm[0], 1, 31) : 15;
  return { f: (best + (day - 1) / 31) / 12, m: best };
}
SC.push({ key: 'obsesion_72h',
  blobs: [[C.orange, 760, 620, 760, .5], [C.coral, 220, 900, 620, .4], [C.sun, 860, 1560, 600, .4], [C.pink, 240, 340, 460, .3]],
  init(d, Y) {
    const q = mkQ('obsesion_72h', { hl: C.red, cy: 900, al: 'c', style: 'pop' });
    Y = q.bottom + QGAP + Y;
    const mf = monthFrac(d.range), N = 96, r = rng(11);
    const idx = Math.round(mf.f * (N - 1)), yb = Y + 520, top = 340;
    const hs = Array.from({ length: N }, (_, i) => { const dd = Math.abs(i - idx); return dd <= 2 ? top * [1, .62, .2][dd] + r() * 10 : 10 + r() * 34 * (0.4 + r()); });
    const pillT = str(d.range), pw = measure(pillT, 40, 700) + 68, xs = M + CW * idx / (N - 1);
    const px = clamp(xs - pw / 2, M, W - M - pw);
    const a = mkA(d.value, d.detail, { maxH: BOTTOM - (yb + 120) });
    return { Y, q, mf, N, idx, yb, top, hs, pillT, pw, px, xs, a, bottom: yb + 120 + a.h, dur: q.up + 3.9 };
  },
  draw(g, t, s, live) {
    const Y = s.Y;
    const up = s.q.up, e = spring(seg(t, .05, 1.0)), p = eio(seg(t, up, up + .9));
    const sw0 = up + .6, swD = 1.5, tsp = sw0 + swD * (s.idx / s.N) + .05, shot = spring(seg(t, tsp, tsp + .9));
    // el sol de la intro se apaga hasta ser una brasa en la línea de base
    const R = lerp(530 * (1 + Math.sin(live * 2.2) * .02), 9, p);
    circ(g, lerp(540, s.xs, p), lerp(900, s.yb, p), R * (.001 + e), mix(C.orange, C.red, p));
    drawQ(g, t, s.q);
    const sh = Math.sin(t * 80) * 7 * (1 - seg(t, tsp, tsp + .45)) * (t > tsp ? 1 : 0);
    g.save(); g.translate(sh, 0);
    const pitch = CW / (s.N - 1);
    for (let i = 0; i < s.N; i++) {
      const hot = Math.abs(i - s.idx) <= 2, ti = sw0 + swD * (i / s.N);
      const k = hot ? shot * (1 + Math.sin(live * 9 + i * 2) * .025) : eo(seg(t, ti, ti + .35));
      if (k <= 0) continue;
      const h = s.hs[i] * k, x = M + i * pitch;
      if (hot) { const gr = g.createLinearGradient(0, s.yb - h, 0, s.yb); gr.addColorStop(0, C.red); gr.addColorStop(1, C.orange); g.fillStyle = gr; }
      else g.fillStyle = 'rgba(14,14,20,.26)';
      rr(g, x - (hot ? 4.5 : 3), s.yb - h, hot ? 9 : 6, h, 4); g.fill();
    }
    g.restore();
    // meses bajo la línea de base
    const ma = seg(t, sw0, sw0 + .5);
    alpha(g, ma, () => T.months.forEach((m, i) => line(g, m[0], M + CW * (i + .5) / 12, s.yb + 50, 30, i === s.mf.m && t > tsp ? 800 : 500, i === s.mf.m && t > tsp ? C.red : C.mute, 'c')));
    // etiqueta con las fechas arriba del pico
    const pp = spring(seg(t, tsp + .35, tsp + 1.1));
    if (pp > 0) at(g, s.px + s.pw / 2, s.yb - s.top - 36, .3 + .7 * pp, (1 - pp) * -.1, () => {
      g.globalAlpha *= Math.min(1, pp * 4);
      box(g, -s.pw / 2, -84, s.pw, 80, 40, C.ink);
      const tipx = clamp(s.xs - (s.px + s.pw / 2), -s.pw / 2 + 40, s.pw / 2 - 40);
      g.beginPath(); g.moveTo(tipx - 14, -6); g.lineTo(tipx + 14, -6); g.lineTo(tipx, 14); g.closePath(); g.fill();
      line(g, s.pillT, 0, -30, 40, 700, C.white, 'c');
    });
    burst(g, s.xs, s.yb - s.top * .5, 40, 420, seg(t, tsp, tsp + .8), C.red, 14);
    drawA(g, t, s.a, M, s.yb + 120, tsp + 1.0);
  }
});

/* ═════════════════════════ SLIDES 6 a 11 ═════════════════════════ */

/* 6 · Lo que no perdonás: una X gigante golpea la pantalla y termina de sello sobre una pila de hojas */
SC.push({ key: 'no_perdonas',
  blobs: [[C.red, 240, 560, 700, .4], [C.coral, 900, 900, 680, .42], [C.volt, 300, 1600, 600, .26], [C.sun, 900, 320, 460, .34]],
  init(d, Y) {
    const q = mkQ('no_perdonas', { hl: C.ink, cy: 880 });
    Y = q.bottom + QGAP + Y;
    const a = mkA(d.value, d.detail, { maxH: BOTTOM - (Y + 620) });
    return { Y, q, a, Y, cx: 500, cy: Y + 290, bottom: Y + 620 + a.h, dur: q.up + 3.3 };
  },
  draw(g, t, s, live) {
    const Y = s.Y;
    const up = s.q.up, p = eio(seg(t, up, up + .9)), hit1 = 1.25, hit2 = 1.55;
    const shake = (h) => t > h && t < h + .3 ? Math.sin((t - h) * 95) * 14 * (1 - (t - h) / .3) : 0;
    g.save(); g.translate(shake(hit1), shake(hit2));
    // pila de hojas: pediste una, llegaron seis
    const n = 6, pop = spring(seg(t, up + .5, up + 1.2));
    if (pop > 0) for (let i = 0; i < n; i++) {
      const f = spring(seg(t, up + .95 + i * .06, up + 1.9 + i * .06 + (n - i) * .08)), u = i - (n - 1) / 2;
      at(g, s.cx + u * 66 * f, s.cy + u * u * 10 * f + 40, pop, u * .15 * f + Math.sin(live * .8 + i) * .008, () => {
        const w = 300, h = 390, top = i === n - 1;
        g.shadowColor = 'rgba(14,14,20,.12)'; g.shadowBlur = 30; g.shadowOffsetY = 12;
        box(g, -w / 2, -h / 2, w, h, 26, top ? C.ink : C.white);
        g.shadowColor = 'transparent'; g.shadowBlur = 0; g.shadowOffsetY = 0;
        const bc = top ? 'rgba(255,255,255,.28)' : 'rgba(14,14,20,.1)';
        [.86, .7, .78, .5].forEach((bw, k) => box(g, -w / 2 + 34, -h / 2 + 44 + k * 44, (w - 68) * bw, 20, 10, bc));
      });
    }
    // la X: dos barras que caen de golpe; después se achica y queda como sello
    const xs = lerp(1, .17, p), xc = lerp(540, s.cx + 300, p), yc = lerp(900, s.cy - 190, p);
    const seal = spring(seg(t, up + .3, up + 1.1));
    if (p > 0) circ(g, xc, yc, 118 * seal, C.red);
    [hit1, hit2].forEach((h, k) => {
      const e = seg(t, h - .22, h); if (e <= 0) return;
      at(g, xc, yc, xs * lerp(2.6, 1, ei(e)), (k ? -1 : 1) * Math.PI / 4 + lerp(0, .5, p) + Math.sin(live * .7) * .02 * p, () => {
        g.globalAlpha *= Math.min(1, e * 2.5);
        box(g, -560, -80, 1120, 160, 80, mix(C.red, C.white, p));
      });
    });
    drawQ(g, t, s.q);
    g.restore();
    drawA(g, t, s.a, M, Y + 620, up + 1.7);
  }
});

/* 7 · Amabilidad: la peor frase enorme de fondo, citas de cada lado y una carita que duda antes de caer */
SC.push({ key: 'amabilidad',
  blobs: [[C.coral, 160, 640, 700, .44], [C.sun, 940, 700, 700, .5], [C.orange, 540, 1500, 640, .3], [C.pink, 900, 1700, 480, .3]],
  init(d, Y) {
    const q = mkQ('amabilidad', { hl: C.coral, cy: 720, style: 'pop' });
    Y = q.bottom + QGAP + Y;
    const level = clamp(Math.round(num(d.level, 3)), 1, 5);
    const rud = str(d.rudest).trim() ? fit(d.rudest, [240, 210, 180, 156, 136], { wt: 800, maxW: 1210, maxLines: 8, lh: .9 }) : null;
    const mkChips = (list, side) => {
      let y = Y + 16; const out = [];
      (Array.isArray(list) ? list : []).slice(0, 2).forEach((txt, i) => {
        if (!str(txt).trim()) return;
        const L = fit('“' + txt + '”', [38, 34, 31], { wt: 600, maxW: 340, maxLines: 4, lh: 1.18 });
        const w = L.w + 60, h = L.h + 48;
        out.push({ L, w, h, x: side ? W - M - w - (i ? 36 : 0) : M + (i ? 36 : 0), y, rot: (side ? 1 : -1) * (i ? -.035 : .05), side });
        y += h + 30;
      });
      return { out, bottom: y };
    };
    const rc = mkChips(d.rude_quotes, 0), nc = mkChips(d.nice_quotes, 1);
    const chips = rc.out.concat(nc.out), yT = Math.max(rc.bottom, nc.bottom, Y + 120) + 120;
    const segW = (CW - 4 * 14) / 5, xT = M + (level - 1) * (segW + 14) + segW / 2;
    const ts = q.up + 1.5 + chips.length * .12, tl = ts + 2.7;
    const a = mkA(d.value, d.detail, { maxH: BOTTOM - (yT + 170) });
    return { Y, q, level, rud, chips, yT, segW, xT, ts, tl, a, cols: ['#F0352B', '#FF6F4D', '#FF9F3D', '#FFC22E', '#FFDD3C'], bottom: yT + 150 + a.h, dur: tl + 1.5 };
  },
  draw(g, t, s, live) {
    const Y = s.Y;
    const up = s.q.up, p = eio(seg(t, up, up + .9));
    // la frase más grosera, enorme y tenue, moviéndose apenas
    if (s.rud) { const e = eo(seg(t, .3, 1.6)); g.save(); g.beginPath(); g.rect(-2000, -2000, 6000, 2000 + 1772); g.clip(); alpha(g, lerp(.13, .06, p) * e, () => at(g, W / 2, 1000, lerp(1.12, 1, p) + (1 - e) * .1, -.05, () => tx(g, s.rud, -620 + Math.sin(live * .25) * 22, -s.rud.h / 2, p < 1 ? mix(C.red, C.ink, p) : C.ink))); g.restore(); }
    drawQ(g, t, s.q);
    // citas: las groseras del lado hostil, las amables del lado del sol
    s.chips.forEach((c, i) => {
      const e = spring(seg(t, up + .6 + i * .16, up + 1.4 + i * .16)); if (e <= 0) return;
      at(g, c.x + c.w / 2, c.y + c.h / 2, .5 + .5 * e, c.rot + (1 - e) * (c.side ? .3 : -.3) + Math.sin(live * .9 + i * 2) * .008, () => {
        g.globalAlpha *= Math.min(1, e * 4);
        box(g, -c.w / 2, -c.h / 2, c.w, c.h, 30, c.side ? '#FFE9A6' : '#FFCFC8');
        tx(g, c.L, -c.w / 2 + 30, -c.h / 2 + 24, C.ink);
      });
    });
    // la escala de 5 niveles
    const x01 = clamp(seg(t, s.ts, s.tl), 0, 1), far = s.level >= 3 ? M + 50 : W - M - 50;
    const mx = t < s.ts ? far : clamp(s.xT + (far - s.xT) * Math.exp(-4 * x01) * Math.cos(x01 * 14) * (1 - x01), M + 40, W - M - 40);
    const over = Math.floor(clamp((mx - M) / (s.segW + 14), 0, 4.999)), landed = t >= s.tl;
    const tr = seg(t, up + .5, up + 1.1);
    for (let i = 0; i < 5; i++) {
      const e = eo(seg(t, up + .5 + i * .07, up + 1.0 + i * .07)); if (e <= 0) continue;
      const act = landed ? i === s.level - 1 : (t >= s.ts && i === over);
      const gh = landed && act ? lerp(26, 46, spring(seg(t, s.tl, s.tl + .6))) : 26, x = M + i * (s.segW + 14);
      g.globalAlpha = e * (act ? 1 : .38);
      box(g, x, s.yT - gh / 2, s.segW * e, gh, gh / 2, s.cols[i]);
      g.globalAlpha = e;
      line(g, T.amab[i], x + s.segW / 2, s.yT + 76, 31, act ? 800 : 500, act ? C.ink : C.grey, 'c');
      g.globalAlpha = 1;
    }
    burst(g, s.xT, s.yT, 60, 300, seg(t, s.tl, s.tl + .7), s.cols[s.level - 1], 14);
    // la carita: gigante en la intro, después marcador de la escala; la boca sigue la posición
    const mood = t < s.ts ? Math.sin(t * 2.4) * .35 : lerp(-1, 1, clamp((mx - M - 40) / (CW - 80), 0, 1));
    const fe = spring(seg(t, .5, 1.5)), R = lerp(250, 56, p) * (landed ? 1 + .22 * Math.sin(Math.PI * seg(t, s.tl, s.tl + .4)) : 1);
    const fx = lerp(540 + Math.sin(live * 1.1) * 14, mx, p), fy = lerp(1400, s.yT, p) + (1 - fe) * 900;
    at(g, fx, fy, R / 100, lerp(Math.sin(live * 1.4) * .06, (mx - s.xT) * .0006, p), () => {
      circ(g, 0, 0, 100, C.ink);
      const blink = (live % 3.4) > 3.25 ? .15 : 1;
      g.fillStyle = C.white; [-34, 34].forEach(ex => { g.beginPath(); g.ellipse(ex, -18, 11, 15 * blink, 0, 0, TAU); g.fill(); });
      g.beginPath(); g.moveTo(-40, 34 - mood * 6); g.quadraticCurveTo(0, 34 + mood * 44, 40, 34 - mood * 6);
      g.lineWidth = 11; g.lineCap = 'round'; g.strokeStyle = C.white; g.stroke();
    });
    drawA(g, t, s.a, M, s.yT + 150, s.tl + .3);
  }
});

/* 8 · Trabajo vs "trabajo": dos bloques tiran de la cuerda hasta que el reparto se asienta */
SC.push({ key: 'trabajo',
  blobs: [[C.volt, 200, 700, 780, .46], [C.sun, 920, 620, 700, .5], [C.cyan, 240, 1600, 600, .3], [C.pink, 880, 1500, 520, .3]],
  init(d, Y) {
    const q = mkQ('trabajo', { hl: C.volt, cy: 640 });
    Y = q.bottom + QGAP + Y;
    const work = clamp(num(d.work, 50), 0, 100) / 100;
    const ts = q.up + .8, tl = ts + 2.6;
    const a = mkA(d.value, d.detail, { maxH: BOTTOM - (Y + 600) });
    return { Y, q, work, ts, tl, a, Y, bottom: Y + 600 + a.h, dur: tl + 1.5 };
  },
  draw(g, t, s, live) {
    const Y = s.Y;
    const up = s.q.up, p = eio(seg(t, up, up + .9)), e = eo5(seg(t, .35, 1.3));
    const A = { x: M - 24, y: 1040, w: CW + 48, h: 700, r: 70 }, B = { x: M, y: Y + 10, w: CW, h: 500, r: 56 };
    const b = morph(A, B, p); b.y += (1 - e) * 1000;
    const x = seg(t, s.ts, s.tl);
    let f = t < s.ts ? .5 + Math.sin(t * 3.1) * .07 * (1 - seg(t, up, s.ts))
      : s.work + ((.5 - s.work) * Math.cos(x * 11) + .3 * Math.sin(x * 11)) * Math.exp(-3.4 * x) * (1 - x);
    f = clamp(f, .04, .96);
    const done = t >= s.tl, bump = done ? 1 + .1 * Math.sin(Math.PI * seg(t, s.tl, s.tl + .4)) : 1;
    g.save(); rr(g, b.x, b.y, b.w, b.h, b.r); g.clip();
    const wl = b.w * f;
    g.fillStyle = C.volt; g.fillRect(b.x, b.y, wl + 1, b.h);
    g.fillStyle = C.sun; g.fillRect(b.x + wl, b.y, b.w - wl, b.h);
    // números y etiquetas de cada lado (aparecen cuando el bloque ya es la tarjeta)
    const na = seg(t, up + .5, up + 1.0);
    alpha(g, na, () => {
      const pl = Math.round(f * 100), parts = [[pl, wl, C.white, 0], [100 - pl, b.w - wl, C.ink, 1]];
      parts.forEach(([val, pw, col, right]) => {
        const size = clamp((pw - 60) * .5, 0, 230); if (size < 44) return;
        const ax = right ? b.x + b.w - 44 : b.x + 44, by = b.y + b.h - 124;
        at(g, ax, by, bump, 0, () => line(g, val + '%', 0, 0, size, 800, col, right ? 'r' : 'l'));
        if (pw > 250) line(g, T.work[right], ax, b.y + b.h - 52, 40, 600, col, right ? 'r' : 'l');
      });
    });
    g.restore();
    // manija en la división
    const hx = b.x + wl;
    alpha(g, p, () => { box(g, hx - 7, b.y - 18, 14, b.h + 36, 7, C.ink); circ(g, hx, b.y + b.h / 2, 30, C.ink); g.fillStyle = C.white; [-9, 9].forEach(dx => { g.beginPath(); g.moveTo(hx + dx, b.y + b.h / 2 - 9); g.lineTo(hx + dx + Math.sign(dx) * 8, b.y + b.h / 2); g.lineTo(hx + dx, b.y + b.h / 2 + 9); g.closePath(); g.fill(); }); });
    burst(g, hx, b.y + b.h / 2, 30, 260, seg(t, s.tl, s.tl + .7), C.ink, 10);
    drawQ(g, t, s.q);
    drawA(g, t, s.a, M, Y + 600, s.tl + .3);
  }
});

/* 9 · Premio: una escarapela dorada gigante gira, se achica y estalla el papel picado */
SC.push({ key: 'premio',
  blobs: [[C.gold, 540, 620, 820, .52], [C.volt, 160, 1200, 560, .3], [C.coral, 940, 1300, 560, .34], [C.cyan, 540, 1750, 520, .26]],
  init(d, Y) {
    const q = mkQ('premio', { hl: C.volt, cy: 930, al: 'c', style: 'pop' });
    Y = q.bottom + QGAP + Y;
    const cy = Y + 250, R = 205;
    const a = mkA(d.value, d.detail, { al: 'c', vs: [70, 64, 58, 52, 48, 44], maxH: BOTTOM - (cy + R * 1.75 + 40) });
    const r = rng(2026), cols = [C.volt, C.coral, C.cyan, C.gold, C.pink, C.green];
    const conf = Array.from({ length: 64 }, (_, i) => {
      const an = r() * TAU, dist = 250 + r() * 330;
      return { x: clamp(W / 2 + Math.cos(an) * dist * 1.05, M, W - M), y: clamp(cy + Math.sin(an) * dist * .72 + 30, Y - 30, cy + R * 1.7), c: cols[i % 6], rot: r() * TAU, sp: (r() - .5) * 1.4, k: r() < .4 ? 0 : 1, d: r() * .25, w: 16 + r() * 16 };
    });
    return { Y, q, cy, R, a, conf, ay: cy + R * 1.75 + 40, bottom: cy + R * 1.75 + 40 + a.h, dur: q.up + 3.4 };
  },
  draw(g, t, s, live) {
    const Y = s.Y;
    const up = s.q.up, p = eio(seg(t, up, up + .95)), e = spring(seg(t, .05, 1.2));
    const R = lerp(540, s.R, p) * (.001 + e), cx = W / 2, cy = lerp(930, s.cy, p), tc = up + .8;
    // papel picado
    s.conf.forEach(c => {
      const k = eo5(seg(t, tc + c.d, tc + c.d + 1.3)); if (k <= 0) return;
      at(g, lerp(cx, c.x, k), lerp(cy, c.y, k) + Math.sin(k * Math.PI) * -90 + Math.sin(live * 1.2 + c.rot) * 5, Math.min(1, k * 3), c.rot + live * c.sp + k * 6, () => {
        g.fillStyle = c.c; if (c.k) g.fillRect(-c.w / 2, -5, c.w, 10); else { g.beginPath(); g.arc(0, 0, c.w * .3, 0, TAU); g.fill(); }
      });
    });
    // cintas
    const rb = eo5(seg(t, up + .6, up + 1.3));
    if (rb > 0) [[-.24, C.volt], [.24, C.coral]].forEach(([an, col]) => at(g, cx, cy, 1, an, () => {
      const w = s.R * .62, h = s.R * 1.78 * rb;
      g.beginPath(); g.moveTo(-w / 2, 0); g.lineTo(w / 2, 0); g.lineTo(w / 2, h); g.lineTo(0, h - w * .42); g.lineTo(-w / 2, h); g.closePath(); g.fillStyle = col; g.fill();
    }));
    // escarapela
    at(g, cx, cy, 1, live * .22 + (1 - e) * -2.5, () => {
      g.beginPath();
      for (let i = 0; i <= 120; i++) { const an = i / 120 * TAU, rad = R * (1 + .07 * Math.cos(an * 14)); i ? g.lineTo(Math.cos(an) * rad, Math.sin(an) * rad) : g.moveTo(rad, 0); }
      g.closePath(); g.fillStyle = C.gold; g.fill();
    });
    alpha(g, p, () => {
      circ(g, cx, cy, R * .76, '#FFDB70'); circ(g, cx, cy, R * .62, C.gold);
      at(g, cx, cy, 1 + .12 * Math.sin(Math.PI * seg(t, tc, tc + .5)), Math.sin(live * .8) * .08, () => {
        g.beginPath(); for (let i = 0; i < 10; i++) { const an = -Math.PI / 2 + i * Math.PI / 5, rad = R * (i % 2 ? .19 : .42); i ? g.lineTo(Math.cos(an) * rad, Math.sin(an) * rad) : g.moveTo(Math.cos(an) * rad, Math.sin(an) * rad); }
        g.closePath(); g.fillStyle = C.ink; g.fill();
      });
    });
    burst(g, cx, cy, s.R, s.R * 3, seg(t, tc, tc + .8), C.gold, 18);
    drawQ(g, t, s.q);
    drawA(g, t, s.a, M, s.ay, up + 1.4);
  }
});

/* 10 · Red flag: una bandera roja que ocupa todo y después flamea en su mástil */
SC.push({ key: 'red_flag',
  blobs: [[C.red, 700, 560, 760, .4], [C.coral, 200, 1000, 620, .4], [C.sun, 880, 1500, 560, .34], [C.pink, 260, 320, 440, .3]],
  init(d, Y) {
    const q = mkQ('red_flag', { ink: C.white, hl: C.sun, cy: 880 });
    Y = q.bottom + QGAP + Y;
    const a = mkA(d.value, d.detail, { maxH: BOTTOM - (Y + 640) });
    return { Y, q, a, Y, bottom: Y + 640 + a.h, dur: q.up + 2.9 };
  },
  draw(g, t, s, live) {
    const Y = s.Y;
    const up = s.q.up, p = eio(seg(t, up, up + .95)), e = eo5(seg(t, .05, 1.0));
    const x = lerp(-80, M + 44, p), y = lerp(330, Y + 40, p), w = lerp(1260, 560, p) * e, h = lerp(1120, 330, p), amp = lerp(44, 34, p);
    // mástil
    const pole = eo5(seg(t, up + .2, up + 1.0));
    if (pole > 0) {
      const py1 = Y + 570, py0 = lerp(py1, Y - 4, pole);
      g.lineCap = 'round'; g.lineWidth = 18; g.strokeStyle = C.ink; g.beginPath(); g.moveTo(M + 36, py1); g.lineTo(M + 36, py0); g.stroke();
      circ(g, M + 36, py0, 20 * pole, C.ink);
      g.beginPath(); g.ellipse(M + 36, py1 + 6, 110 * pole, 16 * pole, 0, 0, TAU); g.fillStyle = 'rgba(14,14,20,.14)'; g.fill();
    }
    // paño: franjas verticales que ondulan, más oscuras donde la tela se aleja
    const n = 44, ph = live * 3.1;
    for (let i = 0; i < n; i++) {
      const u0 = i / n, u1 = (i + 1) / n;
      const d0 = Math.sin(u0 * 7.5 - ph) * amp * u0, d1 = Math.sin(u1 * 7.5 - ph) * amp * u1;
      const shade = (.5 + .5 * Math.cos(u0 * 7.5 - ph)) * (.2 + .8 * u0);
      g.fillStyle = mix(C.red, '#9C150F', shade * .5);
      g.beginPath(); g.moveTo(x + w * u0, y + d0); g.lineTo(x + w * u1 + 1, y + d1); g.lineTo(x + w * u1 + 1, y + h + d1 * .9); g.lineTo(x + w * u0, y + h + d0 * .9); g.closePath(); g.fill();
    }
    drawQ(g, t, s.q);
    drawA(g, t, s.a, M, Y + 640, up + 1.1);
  }
});

/* 11 · Eras: cada era pasa como una placa a pantalla completa y cae en su lugar de la línea de tiempo */
SC.push({ key: 'eras',
  blobs: [[C.volt, 200, 500, 700, .42], [C.coral, 920, 760, 640, .4], [C.cyan, 220, 1300, 640, .4], [C.sun, 900, 1640, 600, .44]],
  init(d, Y) {
    const q = mkQ('eras', { hl: C.volt, cy: 600 });
    Y = q.bottom + QGAP + Y;
    const list = (Array.isArray(d.eras) ? d.eras : []).slice(0, 4), n = list.length || 1;
    const cols = [C.volt, C.coral, C.cyan, C.sun];
    const a = mkA(d.value, d.detail, { vs: [64, 58, 52, 48, 44], maxH: 520 });
    const avail = BOTTOM - Y - a.h - 70, gap = 16, sh = clamp((avail - (n - 1) * gap) / n, 112, 190);
    const x0 = M + 70, sw = CW - 70;
    const eras = list.map((er, i) => {
      const mo = str(er.months), mw = measure(mo, 34, 600);
      return { lab: fit(str(er.label), [62, 56, 50, 44, 38, 34], { wt: 800, maxW: sw - 80 - mw - 30, maxLines: 1 }), big: fit(str(er.label), [190, 170, 150, 130, 110], { wt: 800, maxW: 860, maxLines: 4, lh: .98 }), mo, col: cols[i % 4], y: Y + i * (sh + gap), t0: q.up + .55 + i * .66 };
    });
    const tEnd = q.up + .55 + n * .66 + .35;
    return { Y, q, eras, n, sh, x0, sw, a, bottom: Y + n * sh + (n - 1) * gap + 62 + a.h, ay: Y + n * sh + (n - 1) * gap + 62, tEnd, dur: tEnd + 1.5 };
  },
  draw(g, t, s, live) {
    const Y = s.Y;
    const up = s.q.up, out = ei(seg(t, up, up + .6));
    // intro: franjas de color que entran desde la derecha
    if (out < 1) s.eras.forEach((er, i) => {
      const e = eo5(seg(t, .3 + i * .1, 1.2 + i * .1));
      box(g, 60 + (1 - e) * 1200 - out * 1300 * (1 + i * .2) + Math.sin(live * 1.2 + i) * 10, 1060 + i * 178, 1100, 160, 80, er.col);
    });
    drawQ(g, t, s.q);
    // riel de la línea de tiempo
    const rx = M + 22, y0 = s.eras[0].y + s.sh / 2, y1 = s.eras[s.n - 1].y + s.sh / 2;
    const rp = seg(t, s.eras[0].t0 + .6, s.tEnd);
    if (rp > 0) { g.lineWidth = 6; g.lineCap = 'round'; g.strokeStyle = C.ink; g.beginPath(); g.moveTo(rx, y0); g.lineTo(rx, lerp(y0, y1, eio(rp))); g.stroke(); }
    s.eras.forEach((er, i) => {
      const e = eo5(seg(t, er.t0, er.t0 + .34)); if (e <= 0) return;
      const p = eio(seg(t, er.t0 + .44, er.t0 + .92));
      const A = { x: 50, y: Y - 10, w: 980, h: 1380, r: 70 }, B = { x: s.x0, y: er.y, w: s.sw, h: s.sh, r: 40 };
      const b = morph(A, B, p), dy = (1 - e) * 1800, fg = on(er.col);
      box(g, b.x, b.y + dy, b.w, b.h, b.r, er.col);
      if (p < 1) alpha(g, 1 - seg(p, 0, .6), () => { tx(g, er.big, b.x + 60, b.y + dy + b.h * .5 - er.big.h / 2 - 40, fg); line(g, er.mo, b.x + 64, b.y + dy + b.h * .5 + er.big.h / 2 + 50, 64, 500, fg); });
      alpha(g, seg(p, .55, 1), () => {
        tx(g, er.lab, b.x + 40, b.y + (b.h - er.lab.h) / 2 + 2, fg);
        g.globalAlpha *= .82; line(g, er.mo, b.x + b.w - 40, b.y + b.h / 2 + 12, 34, 600, fg, 'r');
      });
      const dot = spring(seg(t, er.t0 + .8, er.t0 + 1.4));
      if (dot > 0) { circ(g, rx, er.y + s.sh / 2, 19 * dot, C.ink); circ(g, rx, er.y + s.sh / 2, 8 * dot, er.col); }
    });
    drawA(g, t, s.a, M, s.ay, s.tEnd);
  }
});

/* ═════════════════════════ SLIDES 12 a 16 ═════════════════════════ */

/* 12 · Edad mental: un contador de rodillos gira de fondo, frena de a poco y clava la edad */
SC.push({ key: 'edad_mental',
  blobs: [[C.cyan, 820, 560, 780, .46], [C.volt, 180, 900, 600, .34], [C.lime, 860, 1500, 600, .4], [C.pink, 220, 1640, 480, .3]],
  init(d, Y) {
    const q = mkQ('edad_mental', { hl: C.volt, cy: 880 });
    Y = q.bottom + QGAP + Y;
    const age = clamp(Math.round(num(d.age, 30)), 0, 99), nd = age >= 10 ? 2 : 1;
    const unit = str(d.value).replace(/[\d.,]+/, '').trim();
    const proofs = (Array.isArray(d.proofs) ? d.proofs : []).slice(0, 3).map(x => fit(str(x), [40, 38, 36, 34], { wt: 500, maxW: CW - 84, maxLines: 2, lh: 1.22 }));
    const ts = q.up + .45, tl = ts + 3.1, FS = 350;
    const ny = Y - 30, ry = ny + FS * .86 + 76;      // número arriba; debajo la regla
    let py = ry + 96; const rows = proofs.map(L => { const y = py; py += Math.max(L.h, 52) + 26; return { L, y }; });
    const dt = fit(d.detail, [46, 44, 42, 40, 38, 36, 34], { wt: 400, maxW: CW, maxLines: 7, lh: 1.36, maxH: BOTTOM - py - 34 });
    return { Y, q, age, nd, unit, rows, ts, tl, FS, ny, ry, dt, dy: py + 34, bottom: py + 34 + dt.h, dur: tl + 3.3 };
  },
  draw(g, t, s, live) {
    const Y = s.Y;
    const up = s.q.up, p = eio(seg(t, up, up + .9)), x = seg(t, s.ts, s.tl);
    // valor continuo del contador: gira parejo durante la pregunta y desacelera hasta la edad
    const v = t < s.ts ? s.age - 92 - (s.ts - t) * 26 : s.age - 92 * Math.pow(1 - x, 4);
    const vv = ((v % 100) + 100) % 100, un = vv % 10, te = Math.floor(vv / 10) + Math.max(0, un - 9);
    const p2 = eio(seg(t, s.tl + .5, s.tl + 1.35));
    const bump = 1 + .09 * Math.sin(Math.PI * seg(t, s.tl, s.tl + .45));
    const size = lerp(lerp(900, 700, p), s.FS, p2) * bump;
    g.font = F(size, 800); const dw = g.measureText('0').width * 1.02, tw = dw * s.nd;
    const bx = lerp(W / 2 - tw / 2, M - size * .03, p2), by = lerp(lerp(1010, 980, p) + size * .36, s.ny + s.FS * .8, p2);
    const col = mix(C.ink, C.ink, 0);
    alpha(g, lerp(.1, 1, p), () => {
      g.fillStyle = col; g.textAlign = 'center'; g.textBaseline = 'alphabetic';
      const cols = s.nd === 2 ? [te, un] : [un];
      // al asentarse, los dígitos pasan de celdas parejas a su ancho natural
      const fin = String(s.age).split(''), nat = fin.map(ch => g.measureText(ch).width); let acc = 0;
      cols.forEach((pos, i) => {
        const d0 = Math.floor(pos), fr = pos - d0, cx = lerp(bx + dw * (i + .5), bx + acc + nat[i] / 2, p2); acc += nat[i];
        g.save(); g.beginPath(); g.rect(cx - dw * .6, by - size * .78, dw * 1.2, size * .98); g.clip();
        g.fillText(String(d0 % 10), cx, by - fr * size);
        if (fr > 0) g.fillText(String((d0 + 1) % 10), cx, by + (1 - fr) * size);
        g.restore();
      });
      g.textAlign = 'left';
    });
    burst(g, W / 2, 1010, 200, 760, seg(t, s.tl, s.tl + .8), C.cyan, 20);
    drawQ(g, t, s.q);
    // unidad al lado del número
    if (s.unit) alpha(g, seg(t, s.tl + 1.1, s.tl + 1.5), () => line(g, s.unit, M + measure(String(s.age), s.FS, 800) + 14, s.ny + s.FS * .8, 84, 800, C.ink));
    // regla de 0 a 100 con el marcador
    const ra = eo(seg(t, s.tl + 1.0, s.tl + 1.6));
    if (ra > 0) {
      g.globalAlpha = ra;
      for (let i = 0; i <= 100; i++) { const k = i % 10 === 0; g.fillStyle = k ? 'rgba(14,14,20,.5)' : 'rgba(14,14,20,.2)'; g.fillRect(M + CW * i / 100 * ra - 1.5, s.ry - (k ? 34 : 18), 3, k ? 34 : 18); }
      const mk2 = eo5(seg(t, s.tl + 1.2, s.tl + 2.0)), mx = M + CW * s.age / 100 * mk2;
      box(g, mx - 7, s.ry - 52, 14, 62, 7, C.volt); circ(g, mx, s.ry - 60, 17, C.volt);
      line(g, '0', M, s.ry + 40, 28, 500, C.mute); line(g, '100', W - M, s.ry + 40, 28, 500, C.mute, 'r');
      g.globalAlpha = 1;
    }
    // las tres pruebas
    s.rows.forEach((r, i) => {
      const t0 = s.tl + 1.6 + i * .24, e = spring(seg(t, t0, t0 + .7)); if (e <= 0) return;
      circ(g, M + 26, r.y + 24, 26 * e, C.ink);
      const ck = eo(seg(t, t0 + .2, t0 + .55));
      if (ck > 0) { g.lineWidth = 6; g.lineCap = 'round'; g.lineJoin = 'round'; g.strokeStyle = C.lime; g.beginPath(); g.moveTo(M + 15, r.y + 25); g.lineTo(M + 15 + 8 * Math.min(1, ck * 2), r.y + 25 + 8 * Math.min(1, ck * 2)); if (ck > .5) g.lineTo(M + 23 + 15 * (ck - .5) * 2, r.y + 33 - 17 * (ck - .5) * 2); g.stroke(); }
      txFade(g, r.L, M + 76, r.y + (52 - r.L.size * 1.06) / 2 - 2, t, t0 + .1, C.ink);
    });
    txFade(g, s.dt, M, s.dy, t, s.tl + 2.4, C.ink2);
  }
});

/* 13 · El cuadro 3x3: una luz salta de casillero en casillero cada vez más lento hasta caer en el tuyo */
SC.push({ key: 'cuadro',
  blobs: [[C.volt, 760, 760, 800, .42], [C.lime, 200, 480, 600, .46], [C.cyan, 260, 1560, 620, .34], [C.pink, 900, 1640, 500, .3]],
  init(d, Y) {
    const q = mkQ('cuadro', { hl: C.volt, cy: 880, style: 'pop', al: 'c' });
    Y = q.bottom + QGAP + Y;
    const col = clamp(Math.round(num(d.order, 1)), 0, 2), row = clamp(Math.round(num(d.trust, 1)), 0, 2);
    const a = mkA(d.value, d.detail, { vs: [72, 66, 60, 54, 48, 44] });
    const gap = 14, gsz = clamp(BOTTOM - Y - 140 - 56 - a.h, 520, CW - 124), cell = (gsz - 2 * gap) / 3;
    const gx = M + 124 + (CW - 124 - gsz) / 2, gy = Y + 140, gb = gy + gsz;
    const r = rng(col * 7 + row * 3 + 5), hops = []; let last = -1, tt = q.up + 1.0;
    for (let k = 0; k < 17; k++) { let c; do { c = r() * 9 | 0; } while (c === last || (k === 15 && c === row * 3 + col)); if (k === 16) c = row * 3 + col; hops.push({ c, t: tt }); last = c; tt += .07 + .42 * Math.pow(k / 16, 2.3); }
    const tl = hops[16].t + .25;
    return { Y, q, col, row, gx, gap, cell, gy, gb, hops, tl, a, bottom: gb + 56 + a.h, dur: tl + 1.7 };
  },
  draw(g, t, s, live) {
    const Y = s.Y;
    const up = s.q.up, p = eio(seg(t, up, up + .9)), P = s.cell + s.gap;
    const gcx = s.gx + (3 * s.cell + 2 * s.gap) / 2, gcy = s.gy + (3 * s.cell + 2 * s.gap) / 2;
    const sc = lerp(1.42, 1, p), ox = lerp(540, gcx, p), oy = lerp(930, gcy, p);
    let hi = -1, ht = 0; for (const h of s.hops) if (t >= h.t) { hi = h.c; ht = h.t; }
    const landed = t >= s.tl, tgt = s.row * 3 + s.col;
    for (let k = 0; k < 9; k++) {
      const c = k % 3, r = k / 3 | 0, e = spring(seg(t, .1 + (c + r) * .09, 1.0 + (c + r) * .09)); if (e <= 0) continue;
      const cx = ox + (c - 1) * P * sc, cy = oy + (r - 1) * P * sc, me = landed && k === tgt;
      const bump = me ? 1 + .14 * Math.sin(Math.PI * seg(t, s.tl, s.tl + .5)) : 1;
      at(g, cx, cy, sc * e * bump, 0, () => {
        const hw = s.cell / 2;
        if (me) { box(g, -hw, -hw, s.cell, s.cell, 34, C.volt); }
        else {
          g.globalAlpha *= landed ? lerp(1, .78, seg(t, s.tl, s.tl + .5)) : 1;
          glass(g, -hw, -hw, s.cell, s.cell, 34, .9);
          if (!landed && k === hi) { g.globalAlpha *= clamp(1 - (t - ht) * 1.6, .35, 1); box(g, -hw, -hw, s.cell, s.cell, 34, C.lime); }
        }
      });
      if (me) { const e2 = spring(seg(t, s.tl + .05, s.tl + .7)); at(g, cx, cy + 16, e2, 0, () => line(g, T.you, 0, 0, 58, 800, C.white, 'c')); }
    }
    burst(g, gcx + (s.col - 1) * P, gcy + (s.row - 1) * P, s.cell * .5, s.cell * 1.5, seg(t, s.tl, s.tl + .7), C.volt, 16);
    drawQ(g, t, s.q);
    // ejes y categorías
    const la = seg(t, up + .5, up + 1.0);
    alpha(g, la, () => {
      line(g, T.axOrder, gcx, s.gy - 84, 40, 400, C.grey, 'c', 'S');
      T.order.forEach((lb, i) => { const on2 = landed && i === s.col; line(g, lb, s.gx + s.cell / 2 + i * P, s.gy - 24, 31, on2 ? 800 : 500, on2 ? C.ink : C.grey, 'c'); });
      g.save(); g.translate(s.gx - 24, gcy); g.rotate(-Math.PI / 2);
      T.trust.forEach((lb, i) => { const on2 = landed && i === s.row; line(g, lb, -(i - 1) * P, 0, 31, on2 ? 800 : 500, on2 ? C.ink : C.grey, 'c'); });
      line(g, T.axTrust, 0, -58, 40, 400, C.grey, 'c', 'S');
      g.restore();
    });
    drawA(g, t, s.a, M, s.gb + 56, s.tl + .35);
  }
});

/* 14 · Algo de vos: una huella de anillos irregulares se dibuja sola y uno de ellos se enciende */
SC.push({ key: 'algo_de_vos',
  blobs: [[C.cyan, 300, 600, 780, .46], [C.volt, 900, 700, 640, .36], [C.lime, 760, 1560, 600, .36], [C.coral, 180, 1500, 480, .3]],
  init(d, Y) {
    const q = mkQ('algo_de_vos', { hl: C.coral, cy: 900, style: 'slide' });
    Y = q.bottom + QGAP + Y;
    const a = mkA(d.value, d.detail, { maxH: BOTTOM - (Y + 640) });
    return { Y, q, a, Y, n: 9, hot: 5, bottom: Y + 640 + a.h, dur: q.up + 3.0 };
  },
  draw(g, t, s, live) {
    const Y = s.Y;
    const up = s.q.up, p = eio(seg(t, up, up + .95));
    const R = lerp(700, 270, p), cx = lerp(540, 540, p), cy = lerp(900, Y + 285, p), th = up + .9;
    g.lineCap = 'round'; g.lineJoin = 'round';
    for (let k = 0; k < s.n; k++) {
      const e = eo5(seg(t, .1 + k * .1, 1.3 + k * .1)); if (e <= 0) continue;
      const rk = R * (k + 1.2) / (s.n + .2), hot = k === s.hot ? spring(seg(t, th, th + .8)) : 0;
      const gapA = (k * 2.3 + live * (k % 2 ? .12 : -.09)) % TAU, gapW = k < 2 ? 0 : .5 + (k % 3) * .22, span = (TAU - gapW) * e;
      g.beginPath();
      for (let i = 0; i <= 90; i++) {
        const an = gapA + gapW / 2 + span * i / 90;
        const rad = rk * (1 + .085 * Math.sin(2 * an + k * .55 + live * .35) + .045 * Math.sin(3 * an - k * .9 - live * .22));
        const x = cx + Math.cos(an) * rad * 1.08, y = cy + Math.sin(an) * rad;
        i ? g.lineTo(x, y) : g.moveTo(x, y);
      }
      g.lineWidth = R * (.03 + .022 * hot);
      g.strokeStyle = hot > 0 ? mix(mix(C.cyan, C.volt, k / s.n), C.coral, Math.min(1, hot)) : mix(C.cyan, C.volt, k / (s.n - 1));
      g.globalAlpha = lerp(.32, 1, p); g.stroke(); g.globalAlpha = 1;
    }
    circ(g, cx, cy, R * .055 * eo(seg(t, .1, .6)), C.ink);
    burst(g, cx, cy, 80, 420, seg(t, th, th + .8), C.coral, 14);
    drawQ(g, t, s.q);
    drawA(g, t, s.a, M, Y + 640, th + .3);
  }
});

/* 15 · Descripción (clímax): miles de puntos que flotaban se juntan y forman tu arquetipo */
SC.push({ key: 'descripcion',
  blobs: [[C.volt, 240, 560, 800, .46], [C.coral, 900, 880, 700, .42], [C.cyan, 300, 1540, 700, .38], [C.sun, 900, 300, 480, .36]],
  init(d, Y) {
    const q = mkQ('descripcion', { hl: C.volt, cy: 900, al: 'c', up: 2.7 });
    Y = q.bottom + QGAP + Y;
    const mkTile = (txt, label, col) => str(txt).trim() ? { label, col, L: fit(str(txt), [44, 40, 37, 34, 31], { wt: 700, maxW: (CW - 20) / 2 - 76, maxLines: 5, lh: 1.14 }) } : null;
    const tiles = [mkTile(d.superpower, T.power, C.volt), mkTile(d.kryptonite, T.krypto, C.ink)].filter(Boolean);
    const th = tiles.length ? Math.max(...tiles.map(x => x.L.h)) + 150 : 0;
    let v, dt, need;
    for (const vs of [160, 144, 128, 112, 98, 86, 76]) {
      v = fit(d.value, [vs], { wt: 800, maxW: CW, maxLines: 4, lh: .96 });
      dt = fit(d.detail, [46, 44, 42, 40, 38, 36], { wt: 400, maxW: CW, maxLines: 8, lh: 1.36, maxH: BOTTOM - Y - v.h - (th ? 56 + th : 0) - 44 });
      need = v.h + 44 + dt.h + (th ? 56 + th : 0);
      if (v.w <= CW + .5 && Y + need <= BOTTOM) break;
    }
    const vy = Y, dy = vy + v.h + 44, ty = dy + dt.h + 56;
    // puntos: se muestrea la silueta del título para que cada punto tenga su lugar
    const k = 4, oc = document.createElement('canvas'); oc.width = W / k; oc.height = H / k;
    const og = oc.getContext('2d', { willReadFrequently: true }); og.scale(1 / k, 1 / k); tx(og, v, M, vy, '#000');
    const px = og.getImageData(0, 0, oc.width, oc.height).data, spots = [];
    for (let y = 0; y < oc.height; y++) for (let x = 0; x < oc.width; x++) if (px[(y * oc.width + x) * 4 + 3] > 128) spots.push([x * k + k / 2, y * k + k / 2]);
    const r = rng(1515), N = 1500, cols = [C.volt, C.coral, C.cyan, C.volt, C.ink], pts = [];
    for (let i = 0; i < N; i++) {
      const sp = spots.length ? spots[r() * spots.length | 0] : [W / 2, vy];
      pts.push({ hx: r() * W, hy: 60 + r() * (H - 200), tx: sp[0] + (r() - .5) * 3, ty: sp[1] + (r() - .5) * 3, d: r() * .75, ph: r() * TAU, c: cols[i % 5], z: 3 + r() * 5, stay: r() < .16 });
    }
    const tg = q.up + .35;
    return { Y, q, v, vy, dt, dy, tiles, th, ty, pts, tg, bottom: Y + need, dur: tg + 4.4 };
  },
  draw(g, t, s, live) {
    const Y = s.Y;
    const up = s.q.up, tg = s.tg, tr = tg + 2.0, intro = seg(t, 0, 1.2);
    const solid = seg(t, tg + 1.75, tg + 2.25);
    // puntos
    for (const pt of s.pts) {
      const ga = eio(seg(t, tg + pt.d, tg + pt.d + 1.25)), rl = eio(seg(t, tr + pt.d * .6, tr + pt.d * .6 + 1.3));
      const k = ga - rl;
      const hx = pt.hx + Math.sin(live * .42 + pt.ph) * 34, hy = pt.hy + Math.cos(live * .36 + pt.ph * 1.7) * 34;
      // en el camino hacen una curva, no una línea recta
      const sw = Math.sin(k * Math.PI) * 70;
      const x = lerp(hx, pt.tx, k) + Math.cos(pt.ph) * sw, y = lerp(hy, pt.ty, k) + Math.sin(pt.ph) * sw;
      if (pt.stay && rl >= 1) continue;
      const tw = .5 + .5 * Math.sin(live * 1.6 + pt.ph * 3);
      g.globalAlpha = intro * lerp(pt.stay ? 0 : .16 + .34 * tw, .95, k);
      g.fillStyle = k > .6 ? C.ink : pt.c;
      const z = lerp(pt.z, 5, k);
      g.fillRect(x - z / 2, y - z / 2, z, z);
    }
    g.globalAlpha = 1;
    drawQ(g, t, s.q);
    alpha(g, solid, () => at(g, W / 2, s.vy + s.v.h / 2, 1 + .03 * Math.sin(Math.PI * seg(t, tg + 1.75, tg + 2.4)), 0, () => tx(g, s.v, M - W / 2, -s.v.h / 2, C.ink)));
    txFade(g, s.dt, M, s.dy, t, tg + 2.5, C.ink2);
    // superpoder y kriptonita
    const tw = s.tiles.length === 2 ? (CW - 20) / 2 : CW;
    s.tiles.forEach((tl, i) => {
      const t0 = tg + 3.0 + i * .18, e = spring(seg(t, t0, t0 + .9)); if (e <= 0) return;
      const x = M + i * (tw + 20), fg = C.white, ac = i ? C.lime : C.sun;
      at(g, x + tw / 2, s.ty + s.th / 2, .6 + .4 * e, (1 - e) * (i ? .08 : -.08), () => {
        g.globalAlpha *= Math.min(1, e * 4);
        box(g, -tw / 2, -s.th / 2, tw, s.th, 44, tl.col);
        const ix = -tw / 2 + 38, iy = -s.th / 2 + 36;
        g.fillStyle = ac; g.beginPath();
        if (!i) { g.moveTo(ix + 30, iy); g.lineTo(ix + 4, iy + 34); g.lineTo(ix + 22, iy + 34); g.lineTo(ix + 14, iy + 62); g.lineTo(ix + 44, iy + 24); g.lineTo(ix + 26, iy + 24); }
        else { g.moveTo(ix + 22, iy); g.lineTo(ix + 44, iy + 22); g.lineTo(ix + 22, iy + 62); g.lineTo(ix, iy + 22); }
        g.closePath(); g.fill();
        line(g, tl.label, ix + 62, iy + 42, 30, 600, ac);
        tx(g, tl.L, -tw / 2 + 38, s.th / 2 - 40 - tl.L.h, fg);
      });
    });
  }
});

/* 16 · Cierre: título y una grilla de baldosas de distinto tamaño con lo más importante del año */
SC.push({ key: 'closing',
  blobs: [[C.volt, 220, 420, 760, .4], [C.coral, 920, 1000, 700, .38], [C.cyan, 200, 1500, 700, .38], [C.sun, 900, 300, 520, .4]],
  init() {
    const title = fit(T.closeTitle(DATA.name, YEAR), [92, 84, 76, 68, 60], { wt: 800, maxW: CW, maxLines: 3, lh: 1.02 });
    const ty = 116, gy = ty + title.h + 46, gap = 16, has = k => D[k] && typeof D[k] === 'object';
    const sp = D.starter_pack && Array.isArray(D.starter_pack.items) ? D.starter_pack.items.filter(x => str(x).trim()).slice(0, 4) : [];
    // filas de la grilla: [alto relativo, [baldosa, ancho relativo] ...]. Una baldosa puede ser una pila de dos.
    const spec = [
      [1.0, [['arq', has('descripcion'), 2.05], ['edad', has('edad_mental'), 1]]],
      [1.36, [['starter', sp.length > 0, 1.12], [['work', has('trabajo')], ['amab', has('amabilidad')], 1]]],
      [.98, [['cuadro', has('cuadro'), .92], ['frase', has('frase_del_ano'), 2]]],
      [.82, [['obs', has('obsesion_72h'), 1], ['flag', has('red_flag'), 1]]]
    ];
    const rows = spec.map(([h, items]) => [h, items.map(it => Array.isArray(it[0]) ? [it.slice(0, -1).filter(x => x[1]).map(x => x[0]), it[it.length - 1]] : (it[1] ? [[it[0]], it[2]] : null)).filter(it => it && it[0].length)]).filter(r => r[1].length);
    const totalH = rows.reduce((n, r) => n + r[0], 0), unit = Math.min(330, (BOTTOM - gy - gap * (rows.length - 1)) / (totalH || 1));
    const tiles = []; let y = gy;
    rows.forEach(([hr, items]) => {
      const h = hr * unit, tw = items.reduce((n, it) => n + it[1], 0); let x = M;
      items.forEach(([keys, wr]) => {
        const w = (CW - gap * (items.length - 1)) * wr / tw, hh = (h - gap * (keys.length - 1)) / keys.length;
        keys.forEach((k, j) => tiles.push({ k, x, y: y + j * (hh + gap), w, h: hh }));
        x += w + gap;
      });
      y += h + gap;
    });
    tiles.forEach((tl, i) => { tl.i = i; this.prep(tl, sp); });
    return { title, ty, tiles, dur: 1.0 + tiles.length * .1 + 1.0 };
  },
  // Prepara el contenido de cada baldosa (textos ya medidos para su tamaño)
  prep(tl, sp) {
    const w = tl.w - 64, k = tl.k, f = (txt, sizes, o) => fit(str(txt), sizes, Object.assign({ wt: 800, maxW: w, lh: 1.04 }, o));
    if (k === 'arq') { tl.bg = C.volt; tl.label = T.tl.arq; tl.L = f(D.descripcion.value, [92, 84, 76, 68, 60, 52, 46], { maxLines: 3, maxH: tl.h - 110 }); }
    if (k === 'edad') { tl.bg = C.coral; tl.label = T.tl.edad; tl.big = String(clamp(Math.round(num(D.edad_mental.age, 0)), 0, 99)); }
    if (k === 'starter') { tl.bg = null; tl.label = T.tl.starter; const n = sp.length, each = (tl.h - 104 - 20) / n; tl.items = sp.map(x => fit(str(x), [40, 37, 34, 31, 28], { wt: 700, maxW: w - 40, maxLines: 2, lh: 1.08, maxH: each - 10 })); tl.each = each; }
    if (k === 'work') { tl.bg = C.ink; tl.label = T.tl.work; tl.big = Math.round(clamp(num(D.trabajo.work, 0), 0, 100)) + '%'; tl.work = clamp(num(D.trabajo.work, 0), 0, 100) / 100; }
    if (k === 'amab') { tl.bg = C.sun; tl.label = T.tl.amab; tl.level = clamp(Math.round(num(D.amabilidad.level, 3)), 1, 5); tl.L = f(T.amab[tl.level - 1], [64, 56, 50, 44, 38], { maxLines: 1 }); }
    if (k === 'cuadro') { tl.bg = null; tl.label = T.tl.cuadro; tl.col = clamp(Math.round(num(D.cuadro.order, 1)), 0, 2); tl.row = clamp(Math.round(num(D.cuadro.trust, 1)), 0, 2); tl.L = f(T.order[tl.col] + ' · ' + T.trust[tl.row], [30, 27, 24], { wt: 600, maxLines: 1 }); }
    if (k === 'frase') { tl.bg = C.cyan; tl.label = T.tl.frase; tl.L = fit('“' + str(D.frase_del_ano.value) + '”', [96, 86, 76, 68, 60, 52, 46, 40], { fam: 'S', maxW: w, maxLines: 3, lh: 1.0, maxH: tl.h - 110 }); }
    if (k === 'obs') { tl.bg = C.lime; tl.label = T.tl.obs; tl.L = f(D.obsesion_72h.value, [50, 46, 42, 38, 34, 30], { maxLines: 3, maxH: tl.h - 120 }); tl.sub = str(D.obsesion_72h.range); }
    if (k === 'flag') { tl.bg = '#FFD9D4'; tl.label = T.tl.flag; tl.L = f(D.red_flag.value, [50, 46, 42, 38, 34, 30], { maxW: w, maxLines: 3, maxH: tl.h - 100 }); }
    tl.fg = tl.bg ? on(tl.bg) : C.ink;
  },
  drawTile(g, tl, live) {
    const { w, h, k, fg } = tl, x = -w / 2, y = -h / 2, px = x + 32;
    if (tl.bg) box(g, x, y, w, h, 40, tl.bg); else glass(g, x, y, w, h, 40, .86);
    const lab = (yy) => { g.globalAlpha *= .72; line(g, tl.label, px, yy, 29, 500, fg); g.globalAlpha /= .72; };
    if (k === 'arq' || k === 'frase' || k === 'flag') { lab(y + 62); tx(g, tl.L, px, y + h - 30 - tl.L.h, fg); }
    if (k === 'obs') { lab(y + 62); tx(g, tl.L, px, y + 86, fg); g.globalAlpha *= .72; line(g, tl.sub, px, y + h - 34, 30, 600, fg); g.globalAlpha /= .72; }
    if (k === 'flag') { // banderita
      const fx = x + w - 96, fy = y + 30; g.lineWidth = 6; g.lineCap = 'round'; g.strokeStyle = C.ink; g.beginPath(); g.moveTo(fx, fy); g.lineTo(fx, fy + 60); g.stroke();
      g.fillStyle = C.red; g.beginPath(); g.moveTo(fx + 3, fy + 2); g.quadraticCurveTo(fx + 26, fy - 6 + Math.sin(live * 3) * 4, fx + 54, fy + 6); g.lineTo(fx + 54, fy + 36); g.quadraticCurveTo(fx + 26, fy + 26 + Math.sin(live * 3) * 4, fx + 3, fy + 34); g.closePath(); g.fill();
    }
    if (k === 'edad') { const fs = Math.min(h * .62, w * .72); line(g, tl.big, px - fs * .03, y + 30 + fs * .78, fs, 800, fg); lab(y + h - 36); }
    if (k === 'work') {
      const fs = Math.min(h * .5, 110); line(g, tl.big, px, y + 28 + fs * .8, fs, 800, C.white);
      g.globalAlpha *= .75; line(g, tl.label, px, y + 28 + fs * .8 + 42, 29, 500, C.white); g.globalAlpha /= .75;
      const bw = w - 64, by = y + h - 44; box(g, px, by, bw, 14, 7, 'rgba(255,255,255,.2)'); box(g, px, by, bw * tl.work, 14, 7, C.lime);
    }
    if (k === 'amab') {
      lab(y + 58); tx(g, tl.L, px, y + 72, fg);
      for (let i = 0; i < 5; i++) { const r = 15, cx = px + r + i * 44, cy = y + h - 48; g.beginPath(); g.arc(cx, cy, r, 0, TAU); if (i < tl.level) { g.fillStyle = C.ink; g.fill(); } else { g.lineWidth = 4; g.strokeStyle = 'rgba(14,14,20,.35)'; g.stroke(); } }
    }
    if (k === 'starter') {
      lab(y + 62);
      const cols = [C.volt, C.coral, C.cyan, C.gold];
      tl.items.forEach((L, i) => { const cy = y + 104 + i * tl.each + tl.each / 2; circ(g, px + 12, cy, 12, cols[i % 4]); tx(g, L, px + 42, cy - L.h / 2 + 1, fg); });
    }
    if (k === 'cuadro') {
      lab(y + 62);
      const gs = Math.min(w - 64, h - 96 - 62), c = (gs - 12) / 3, gx0 = px, gy0 = y + 84;
      for (let i = 0; i < 9; i++) { const cc = i % 3, rr2 = i / 3 | 0, me = cc === tl.col && rr2 === tl.row; box(g, gx0 + cc * (c + 6), gy0 + rr2 * (c + 6), c, c, 9, me ? C.volt : 'rgba(14,14,20,.09)'); }
      tx(g, tl.L, px, y + h - 22 - tl.L.h, fg);
    }
  },
  draw(g, t, s, live) {
    const Y = s.Y;
    txRise(g, s.title, M, s.ty, t, .15, C.ink, { st: .06, du: .7 });
    for (const tl of s.tiles) {
      const t0 = .8 + tl.i * .1, e = spring(seg(t, t0, t0 + .9)); if (e <= 0) continue;
      at(g, tl.x + tl.w / 2, tl.y + tl.h / 2 + (1 - Math.min(1, e)) * 140, .55 + .45 * e, (1 - e) * (tl.i % 2 ? .1 : -.1), () => { g.globalAlpha *= Math.min(1, e * 3.5); this.drawTile(g, tl, live); });
    }
  }
});

/* ═════════════════════════ REPRODUCTOR ═════════════════════════ */
// Las slides sin datos en el JSON se saltean (portada y cierre van siempre)
const DECK = SC.filter(s => s.key === 'cover' || s.key === 'closing' || (D[s.key] && typeof D[s.key] === 'object'));
const cv = document.getElementById('cv'), G = cv.getContext('2d');
const bars = document.getElementById('bars'), shareBtn = document.getElementById('share'), hint = document.getElementById('hint'), replay = document.getElementById('replay');
const prevB = document.getElementById('prev'), nextB = document.getElementById('next'), modal = document.getElementById('modal');
shareBtn.querySelector('span').textContent = T.share;
replay.textContent = T.replay;
DECK.forEach(() => { const s = document.createElement('span'); s.appendChild(document.createElement('b')); bars.appendChild(s); });

let cur = -1, st = null, tcur = 0, rate = 1, lastN = 0, shownAt = 0, paused = false, revealed = false, old = null;
let vw = 0, vh = 0, dpr = 1, S = 1, SX = 0, SY = 0;
const now = () => performance.now() / 1000;
let frozen = null;
const liveAt = n => REDUCE ? 0 : frozen != null ? frozen : n;

// Calcula dónde cae el lienzo 9:16 en la pantalla y acomoda la interfaz alrededor
function layout() {
  vw = window.innerWidth; vh = window.innerHeight; dpr = Math.min(window.devicePixelRatio || 1, 2);
  cv.width = Math.round(vw * dpr); cv.height = Math.round(vh * dpr);
  const band = 66;                                    // franja de arriba para progreso y compartir
  S = Math.min(vw / W, (vh - band - 4) / H);
  const sw = W * S, sh = H * S;
  SX = (vw - sw) / 2; SY = band + (vh - band - 4 - sh) / 2;
  const pad = Math.max(10, M * S * .5), l = SX + pad, r = vw - (SX + sw) + pad;
  Object.assign(bars.style, { left: l + 'px', right: r + 'px', top: Math.max(10, SY - 56) + 'px' });
  Object.assign(shareBtn.style, { right: r + 'px', top: Math.max(10, SY - 56) + 17 + 'px' });
  const fy = SY + 1838 * S;
  Object.assign(hint.style, { left: SX + M * S + 'px', top: fy + 'px' });
  Object.assign(replay.style, { left: SX + M * S + 'px', top: fy + 'px' });
  prevB.style.left = Math.max(12, SX - 64) + 'px'; nextB.style.left = Math.min(vw - 56, SX + sw + 20) + 'px';
}

// Momento en que arranca la transición pregunta → respuesta de la slide actual
const upOf = s => s.q ? s.q.up : (s.up || 0);
// Arma el estado de una slide: la pregunta va lo más grande posible; solo se achica si el contenido no entra
function build(sc) {
  const d = D[sc.key] || {};
  let s;
  for (const z of [112, 104, 96, 88, 80, 72, 64, 58]) { QMAX = z; s = sc.init(d, 0); if (!s.bottom || s.bottom <= BOTTOM) break; }
  // si sobra lugar abajo, el contenido baja un poco para quedar equilibrado en el lienzo
  if (s.bottom && s.bottom < BOTTOM - 40) s = sc.init(d, Math.min(200, (BOTTOM - s.bottom) * .46));
  return s;
}
function show(i, back) {
  if (i < 0 || i >= DECK.length) return;
  const n = now();
  if (cur >= 0 && !REDUCE) old = { sc: DECK[cur], st, t: Math.min(tcur, st.dur + 30), at: n, dir: i >= cur ? 1 : -1 };
  cur = i; revealed = false; paused = false; rate = 1; shownAt = n;
  const sc = DECK[i];
  st = build(sc);
  // al volver atrás: la pregunta un instante y enseguida la transición hacia la respuesta
  tcur = REDUCE ? st.dur + 1 : back ? Math.max(0, upOf(st) - .7) : 0;
  setBlobs(sc.blobs, n);
  [...bars.children].forEach((b, j) => { b.firstChild.style.width = j < i ? '100%' : '0'; });
  shareBtn.classList.remove('on', 'pulse'); hint.classList.remove('on');
  replay.classList.toggle('on', sc.key === 'closing');
}
function onRevealed() {
  revealed = true;
  shareBtn.classList.add('on');
  if (cur === 1) shareBtn.classList.add('pulse');
  const key = DECK[cur].key;
  hint.textContent = key === 'cover' ? T.tap : T.next;
  if (key !== 'closing') hint.classList.add('on');
  bars.children[cur].firstChild.style.width = '100%';
}
// Lleva la slide de golpe a su estado final (el que se comparte)
function finishNow() { if (cur < 0) return; paused = false; if (tcur < st.dur) tcur = st.dur + .001; old = null; if (!revealed) onRevealed(); }
// Tocar adelanta pero nunca saltea la transición: en la intro salta al inicio de la transición;
// durante la transición la acelera; recién con la slide terminada pasa a la siguiente.
function next() {
  if (cur < 0) return;
  if (!revealed) { const up = upOf(st); if (tcur < up) { tcur = up; rate = 1; } else rate = Math.min(3, rate + 1); return; }
  if (cur < DECK.length - 1) show(cur + 1);
}
function prev() { if (cur > 0) show(cur - 1, true); }

function frame() {
  requestAnimationFrame(frame);
  if (cur < 0) return;
  const n = now(), live = liveAt(n);
  if (!paused) tcur += Math.min(.1, Math.max(0, n - lastN)) * rate;
  lastN = n;
  const t = tcur;
  G.setTransform(dpr, 0, 0, dpr, 0, 0);
  drawBG(G, vw, vh, S, SX, SY, live, n);
  G.setTransform(dpr * S, 0, 0, dpr * S, dpr * SX, dpr * SY);
  G.globalAlpha = 1;
  // la slide anterior se va rápido mientras entra la nueva
  if (old) {
    const k = seg(n, old.at, old.at + .32);
    if (k >= 1) old = null;
    else { G.save(); G.globalAlpha = 1 - eo(k); G.translate(W / 2 - old.dir * 90 * ei(k), H / 2); G.scale(1 - .05 * k, 1 - .05 * k); G.translate(-W / 2, -H / 2); old.sc.draw(G, old.t, old.st, live); G.restore(); G.globalAlpha = 1; }
  }
  const inA = REDUCE ? seg(n, shownAt, shownAt + .4) : 1;
  G.save(); G.globalAlpha = inA; DECK[cur].draw(G, t, st, live); G.restore();
  G.globalAlpha = 1; drawFooter(G);
  if (!revealed) { bars.children[cur].firstChild.style.width = (clamp(t / st.dur, 0, 1) * 100).toFixed(1) + '%'; if (t >= st.dur) onRevealed(); }
}

/* ───────────── Navegación: toque (izquierda / derecha), swipe, teclado, botones ───────────── */
let tX = null, tY = null, tT = 0, lastTouch = 0;
// toque: mitad derecha avanza, mitad izquierda vuelve
const tapAt = x => { if (x < SX + W * S * .5) prev(); else next(); };
window.addEventListener('touchstart', e => { tX = e.touches[0].clientX; tY = e.touches[0].clientY; tT = Date.now(); }, { passive: true });
window.addEventListener('touchend', e => {
  if (tX == null) return;
  const x = e.changedTouches[0].clientX, dx = x - tX, dy = e.changedTouches[0].clientY - tY;
  tX = null; lastTouch = Date.now();
  if (e.target.closest && e.target.closest('button, a, #modal')) return;
  // swipe horizontal: el sentido define si avanza o vuelve
  if (Math.abs(dx) > 50 && Math.abs(dx) > Math.abs(dy)) { dx < 0 ? next() : prev(); return; }
  // toque corto y quieto: se resuelve acá porque iOS no siempre dispara "click"
  if (Math.abs(dx) < 12 && Math.abs(dy) < 12 && Date.now() - tT < 500) tapAt(x);
}, { passive: true });
// mouse (desktop): el click normal; se ignora si viene justo después de un toque para no avanzar dos veces
window.addEventListener('click', e => {
  if (Date.now() - lastTouch < 700) return;
  if (e.target.closest('button, a, #modal')) return;
  tapAt(e.clientX);
});
window.addEventListener('keydown', e => {
  if (modal.classList.contains('on')) { if (e.key === 'Escape') closeModal(); return; }
  if (['ArrowRight', ' ', 'Enter'].includes(e.key)) { e.preventDefault(); next(); }
  if (e.key === 'ArrowLeft') prev();
});
prevB.addEventListener('click', e => { e.stopPropagation(); prev(); });
nextB.addEventListener('click', e => { e.stopPropagation(); next(); });
replay.addEventListener('click', e => { e.stopPropagation(); show(0); });
window.addEventListener('resize', layout);

/* ───────────── Exportar: se redibuja el estado final a 1080x1920 con el mismo código que la pantalla ───────────── */
async function renderJPG() {
  finishNow();
  blobFrom = null;                                   // el fondo también va a su estado asentado
  const n = now(), live = liveAt(n), t = Math.max(tcur, st.dur);
  const c = document.createElement('canvas'); c.width = W; c.height = H;
  const g = c.getContext('2d');
  drawBG(g, W, H, 1, 0, 0, live, n);
  g.globalAlpha = 1; DECK[cur].draw(g, t, st, live);
  g.globalAlpha = 1; drawFooter(g);
  return new Promise((res, rej) => c.toBlob(b => b ? res(b) : rej(new Error('toBlob')), 'image/jpeg', .92));
}
// Capacidad de descarga de los artifacts de claude.ai (null si no está disponible)
let dlPromise = null;
function getDownloads() {
  if (!dlPromise) dlPromise = (window.claude && typeof window.claude.use === 'function')
    ? Promise.race([window.claude.use('downloads'), new Promise(r => setTimeout(() => r(null), 2500))]).catch(() => null)
    : Promise.resolve(null);
  return dlPromise;
}
getDownloads();
function closeModal() { modal.classList.remove('on'); const u = modal.querySelector('img').src; if (u.startsWith('blob:')) setTimeout(() => URL.revokeObjectURL(u), 1000); }
modal.querySelector('.btn.light').textContent = T.close;
modal.querySelector('a.btn').textContent = T.download;
modal.querySelector('p').textContent = T.saveHint;
modal.querySelector('.btn.light').addEventListener('click', closeModal);
modal.addEventListener('click', e => { if (e.target === modal) closeModal(); });

let sharing = false;
shareBtn.addEventListener('click', async e => {
  e.stopPropagation();
  if (sharing) return; sharing = true;
  const lbl = shareBtn.querySelector('span');
  lbl.textContent = T.busy;
  try {
    const blob = await renderJPG();
    const name = `claude-wrapped-${YEAR}-${String(cur).padStart(2, '0')}-${DECK[cur].key}.jpg`;
    const file = new File([blob], name, { type: 'image/jpeg' });
    // 1) share nativo del dispositivo (si el navegador y el iframe lo permiten)
    if (navigator.canShare && navigator.canShare({ files: [file] })) {
      try { await navigator.share({ files: [file], title: 'Claude Wrapped' }); return; }
      catch (err) { if (err && err.name === 'AbortError') return; }
    }
    // 2) adentro de un artifact de claude.ai: capacidad "downloads"
    const dl = await getDownloads();
    if (dl) {
      try { await dl.save({ filename: name, data: blob }); return; }
      catch (err) { if (err && (err.code === 'declined' || err.code === 'rate_limited')) return; }
    }
    // 3) último recurso: vista previa para mantener apretado + botón de descarga
    const url = URL.createObjectURL(blob);
    modal.querySelector('img').src = url;
    const a = modal.querySelector('a.btn'); a.href = url; a.download = name;
    modal.classList.add('on');
  } catch (err) { console.error(err); }
  finally { lbl.textContent = T.share; sharing = false; }
});

/* ───────────── Arranque: esperar las fuentes para medir y dibujar bien desde el primer cuadro ───────────── */
const ready = [];
if (document.fonts && document.fonts.load) ready.push(document.fonts.load('800 40px ' + FR), document.fonts.load('italic 400 40px ' + FS));
Promise.race([Promise.all(ready).catch(() => {}), new Promise(r => setTimeout(r, 4000))]).then(() => { layout(); lastN = now(); show(0); requestAnimationFrame(frame); });

// Gancho para pruebas automáticas. seek(seg) congela la slide actual en ese instante (null la suelta).
window.__wrapped = { show, finishNow, renderJPG, seek(s) { if (s == null) { paused = false; return; } paused = true; tcur = s; revealed = false; old = null; }, freeze(v) { frozen = v ? now() : null; }, get t() { return tcur; }, get up() { return upOf(st); }, get dur() { return st.dur; }, get qsize() { return st.q ? st.q.L.size : 0; }, get cur() { return cur; }, get count() { return DECK.length; }, get keys() { return DECK.map(s => s.key); } };

})();
</script>
</body>
</html>

````

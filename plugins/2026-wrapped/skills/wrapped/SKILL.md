---
name: wrapped
description: Genera el "Claude Wrapped" del usuario, una presentación vertical animada estilo Spotify Wrapped con 15 insights graciosos sobre cómo usó Claude en los últimos 12 meses, cada uno compartible como JPG. Usala cuando pidan "claude wrapped", "mi wrapped", "/wrapped", "resumen de mi año con Claude" o algo equivalente. Corre sola, sin pedirle nada al usuario.
license: MIT
metadata:
  author: Ambolt Studio
  version: "1.0.6"
---

# Claude Wrapped

Esta skill lee una muestra grande del historial de chats del usuario, saca 15 insights sobre **la persona** (no sobre Claude) y arma una presentación HTML vertical, animada y compartible. Para el usuario es un solo paso: pide su Wrapped y lo recibe.

**Regla de oro: no le hagas ninguna pregunta al usuario.** Si algo es ambiguo, decidí vos con criterio y seguí. La única razón para cortar es que falten las herramientas de historial (ver Paso 0).

Archivos de esta carpeta:
- `reference/template.md`: el reproductor (animaciones, export a JPG, share nativo), dentro de un bloque de código. No lo edites.
- `reference/build.md`: el script que valida tu JSON, lo inyecta en el reproductor e incrusta las tipografías del diseño, dentro de un bloque de código.
- `assets/`: las dos imágenes del diseño (el ícono de GitHub del pie y la estrella de los copos de la portada), que el script incrusta en el HTML.
- `reference/ambolt.md`: quién hizo el plugin. Leelo solo si el usuario pregunta por Ambolt o por quién hizo esto.

En el Paso 5 extraés el reproductor y el script a una carpeta de trabajo con un comando y los usás desde ahí.

---

## Paso 0 · Chequeo de requisitos

Necesitás las herramientas de historial de chats de claude.ai: una para listar chats por fecha (su nombre contiene `recent_chats`) y otra de búsqueda (`conversation_search`). Si no aparecen en tu lista, buscalas con la herramienta de búsqueda de herramientas, si la tenés.

Si no existen, no inventes nada. Respondé en el idioma del usuario, en dos o tres oraciones, que el Wrapped necesita:
- un plan pago de Claude (Pro, Max, Team o Enterprise),
- el toggle **"Search and reference chats"** prendido en Settings,
- y correrlo en un chat que esté fuera de cualquier proyecto (adentro de un proyecto solo se ven los chats de ese proyecto).

Después cortá.

## Paso 1 · Juntar la muestra

Cuantos más chats leas, mejor sale. El límite real es tu ventana de contexto: cada chat que leés ocupa lugar. Por eso hay dos modos.

**Modo amplio (si podés lanzar subagentes).** Si tenés una herramienta para lanzar subagentes, repartí el año entre **6 subagentes de 2 meses cada uno**, todos en paralelo. A cada uno pasale: el rango de fechas, la instrucción de usar `recent_chats` en ventanas de una semana con `n = 10` (y una segunda pasada con `before` = el `updated_at` más viejo de cada ventana que vuelva llena), el formato de una línea por chat del Paso 2, las reglas de privacidad del Paso 3, y el pedido de devolver **solo las líneas de notas y hasta 10 citas textuales del usuario** (las más graciosas, amables o groseras), sin texto adicional. Objetivo: **todos los chats del año, hasta 600**. Si el primer subagente responde que no tiene la herramienta de historial, cancelá ese camino y seguí con el modo normal.

**Modo normal (sin subagentes).** El objetivo es **entre 100 y 140 chats** repartidos a lo largo del año:

1. Tomá la fecha de hoy y armá **24 ventanas de medio mes** hacia atrás (del 1 al 15 y del 16 a fin de mes, por ejemplo), cubriendo los últimos 12 meses.
2. Hacé las 24 llamadas a `recent_chats` con `n = 5`, `after` = inicio de la ventana y `before` = fin de la ventana. Lanzalas **en paralelo**, en una o dos tandas.
3. Descartá este mismo chat (el del Wrapped), los chats vacíos y los que la herramienta marca como ilegibles.
4. Si después de eso tenés **menos de 80 chats** y hubo ventanas que devolvieron 5 (o sea que tenían más), hacé una segunda pasada solo en esas ventanas: `n = 5` y `before` = el `updated_at` más viejo que te devolvió esa ventana.
5. **Tope: 140 chats.** No uses `read_conversation`, porque cada chat leído entero se come el contexto que necesitás para pensar.
6. Si en total juntaste **menos de 10 chats**, decile al usuario en una oración que todavía no tiene historial suficiente para un Wrapped y cortá.

**Cómo vienen los chats.** Los recientes suelen venir con los mensajes textuales (turnos `H:` o `Human:` del usuario y `A:` de Claude). Los más viejos vuelven como **resumen** ("Summary"), que es más corto y por eso permite leer muchos. Los resúmenes sirven para temas, tipos de pedido, desvíos y correcciones, y muchas veces citan frases textuales del usuario entre comillas: esas citas valen como textuales.

Para lo que depende de sus palabras exactas (frase del año, citas amables y groseras), hacé además **hasta 4 búsquedas** con `conversation_search` (`max_results` 5), por ejemplo una con agradecimientos ("gracias", "genio", "buenísimo" o lo equivalente en su idioma) y una con señales de enojo (insultos, "te dije", mayúsculas). Los turnos `H:` que devuelvan son textuales.

## Paso 2 · Fichar cada chat

Escribí un archivo de trabajo `wrapped-notes.md` con **una línea por chat** a medida que leés cada tanda, así no dependés de recordar todo al final. Formato:

```
[fecha] título exacto | tema general | ¿trabajo o "trabajo"? | cómo pide (ordenado / caótico) | ¿acepta, verifica o discute? | correcciones a Claude | citas textuales (graciosas, amables, groseras) | candidato a pregunta tonta / pedido ambicioso / premio / red flag
```

Usá "-" cuando no aplique. Con 3 a 8 palabras por campo alcanza, salvo las citas, que van textuales.

## Paso 3 · Calcular los 15 insights

### El tono: roast respetuoso con humblebrag

Cada slide tiene que lograr **dos cosas a la vez**:
1. que el usuario **se ría de sí mismo**;
2. que al compartirla pueda tirar un **pequeño humblebrag** (se nota que hace cosas interesantes, que labura en cosas grandes, que viaja, que es exigente, que piensa).

El ejemplo perfecto: "¿Cuál fue la pregunta más estúpida que le hiciste a Claude?" → *"¿Esto se come?" (foto de un mango)* → *"Estabas en un mercado de Bangkok y usaste un modelo de frontera para confirmar que un mango era una fruta. Lo era."* Te reís de vos y de paso contás que estabas en Bangkok.

Reglas de tono:
- Las descripciones son un **roast respetuoso**: cargada de amigo, nunca humillación, nunca diagnóstico, nunca moraleja.
- Cuando haya lugar, **rematá**. Una estructura que funciona: *cosa normal, cosa normal, cosa completamente absurda que igual cumple el patrón* ("El presupuesto de un cliente, un plan de entrenamiento y si los pingüinos tienen rodillas").
- Usá arquetipos graciosos cuando sumen ("el jefe que lo quiere para ayer", "el pasante que pregunta todo dos veces").
- Los slides finales (`rol_claude`, `rol_usuario`, `descripcion`) pueden ser más elogiosos: que se sienta bien leerlos, sin caer en el elogio genérico.
- Siempre en segunda persona. No uses guiones largos (—).

**Idioma.** El template trae las consignas fijas en tres variantes; elegí `lang` según cómo escribe el usuario:
- `"es"`: español con voseo (rioplatense). Usalo si el usuario escribe con "vos" ("tenés", "querés").
- `"es-tu"`: español con tuteo (México, España, resto de Latinoamérica). Usalo si escribe con "tú" o en un español neutro.
- `"en"`: inglés, para cualquier otro idioma.

Escribí `value` y `detail` en esa misma variante, copiando su registro y sus expresiones, no el neutro de manual.

**Género.** Si el usuario no dejó claro su género en los chats, escribí en forma neutra: evitá adjetivos con género ("fuiste ordenado") y usá construcciones sin marca ("tus pedidos vienen con orden", "le tenés paciencia cero").

**Formato de cada respuesta.** `value` es el título corto con el valor. `detail` es la descripción: una o dos oraciones con el contexto y el remate.

### Ejemplos de calidad (inventados, para calibrar el nivel)

Estos ejemplos son de una persona ficticia. Sirven para calibrar el tono y la especificidad, no para copiarlos: cada usuario tiene que recibir respuestas sacadas de **sus** chats.

| Consigna | Respuesta floja (no hagas esto) | Respuesta buena |
|---|---|---|
| Título más raro | "Pregunta sobre animales": genérico, sin chiste. | *"¿Los pingüinos tienen rodillas?"* → "Así figura en tu historial, entre 'Plan de lanzamiento Q3' y 'Modelo financiero 2027'. Sí, tienen, escondidas." |
| Frase del año | "Sos muy directo": describe en lugar de citar. | *"ok pero ahora en serio"* → "Se lo escribiste después de pedirle un plan de negocios para una cervecería. El plan era en serio desde el principio." |
| Red flag | "Sos perfeccionista": horóscopo sin prueba. | *"Pedís feedback brutal y después lo discutís"* → "Once veces pediste que no tenga piedad con tu pitch. En nueve explicaste por qué estaba equivocado. El pitch igual levantó plata." |
| Edad mental | "35 años", sin justificar. | *"72 años"* con pruebas ("Preguntaste cómo sacar una mancha de un mantel", "Pediste que te imprima un mail", "Empezás los mensajes con 'Estimado'") → "Y en paralelo armaste un agente con tres herramientas. Sos un jubilado con stack." |
| Premio | Un premio de dos renglones. | *"Más propenso a pedir tres opciones y elegir la primera"* → "Pasó con nombres, logos y un itinerario por Japón. Las otras dos existían para que te sientas acompañado." |
| Descripción final | "Sos curioso, creativo y trabajador": cumplido genérico. | *"La planificadora en llamas"* → "Hacés cronogramas para todo y los rompés en la semana dos. Lo increíble es que igual llegás." |

Reglas que salen de esos ejemplos:
- Cada respuesta tiene un **dato concreto** de sus chats (un título real, una cita, una situación, un número aproximado). Sin dato concreto no hay chiste.
- La descripción **suma** algo al título: contexto, contraste o remate. Nunca repite el título con otras palabras.
- El humblebrag va **escondido** en el contexto (dónde estaba, qué estaba armando, para quién), nunca dicho de frente.
- Si una respuesta podría aplicarse a cualquier persona, está mal: buscá otra.

### Privacidad: cada slide termina en un JPG público

Nunca incluyas, ni siquiera parafraseado:
- salud (propia o de otros), medicación, cuerpo, genética, salud mental;
- plata personal: sueldos, deudas, saldos, montos de facturas;
- hijos, pareja o familia con detalle identificable, o nombres de terceros;
- nombres de clientes, empresas con las que trabaja, colegas, proyectos confidenciales;
- temas legales, policiales, sexuales, religiosos o políticos personales;
- direcciones, lugares precisos, datos de contacto.

Si el mejor candidato para un insight cae en esta lista, **elegí el siguiente**. Si un tema solo se puede nombrar generalizándolo ("propuestas para clientes" en vez del nombre del cliente), generalizalo. Las puteadas del usuario sí pueden aparecer (son parte del chiste), pero nunca insultos dirigidos a grupos de personas.

### Honestidad

Todo tiene que salir de la muestra. Podés parafrasear y acortar, pero nunca inventar una pregunta, una frase o un patrón que no viste. **Las citas textuales tienen que ser textuales.** Las cifras van como proporción ("1 de cada 5 charlas") o redondeadas; **no muestres cuántos chats leíste**. Si un insight no se puede sostener, **omití esa clave** del JSON y el template saltea la slide.

### Los insights, en el orden en que aparecen (de lo más puntual a lo más general)

**1 · `pregunta_estupida`: la pregunta más estúpida que le hizo a Claude.**
La más obvia, absurda o graciosa por cómo está hecha: algo que se respondía solo, una foto de algo evidente, una premisa delirante, un "SÍ O NO" a algo que no era de sí o no.
- `value`: la pregunta, parafraseada y acortada a ≤ 90 caracteres, sin comillas (el template las agrega). Si era una foto, describila entre paréntesis.
- `detail`: ≤ 170 caracteres, con el remate y, si se puede, el humblebrag escondido.

**2 · `titulo_random`: el título de chat más absurdo leído fuera de contexto.**
Mirá los títulos de todos los chats de la muestra (es el dato más confiable que tenés) y elegí el que, leído solo, suena más delirante. Tiene que pasar el filtro de privacidad.
- `value`: el título exacto, tal como aparece, ≤ 60 caracteres, sin comillas.
- `detail`: ≤ 170. Contrastalo con títulos serios de su historial ("entre 'Plan de lanzamiento Q3' y 'Modelo financiero 2027'") para el humblebrag.

**3 · `pedido_ambicioso`: lo más grande que pidió en un solo mensaje.**
- `value`: el pedido en imperativo, como lo diría él, ≤ 90 caracteres, sin comillas.
- `detail`: ≤ 170, celebrándolo con ironía.

**4 · `frase_del_ano`: la frase textual que mejor lo representa.**
Una cita textual suya, corta, que resuma cómo le habla a Claude. Tiene que ser literal (de un turno `H:` o de una cita entre comillas en un resumen).
- `value`: la frase textual, ≤ 60 caracteres, sin comillas, respetando sus minúsculas y errores de tipeo.
- `detail`: ≤ 170, con el contexto en el que la escribió y el remate.

**5 · `obsesion_72h`: su obsesión más intensa y más corta.**
Un tema de curiosidad o hobby (no de trabajo con clientes) con varios chats en pocos días y después nunca más, según las fechas de la muestra. Redactalo como "que Claude sepa", porque leíste una muestra.
- `value`: el tema, ≤ 50 caracteres.
- `range`: el rango de fechas corto, ≤ 20 caracteres ("25 al 28 de abril").
- `detail`: ≤ 170, con lo que hizo en esos días y cómo terminó.

**6 · `no_perdonas`: lo que no le perdona a Claude.**
El patrón de corrección que más se repite, contado como manía del usuario (que escriba de más, que rehaga todo, que use listas, que invente, que no busque…).
- `value`: la manía, empezando con "Que…" (o "That it…" en inglés), ≤ 60.
- `detail`: ≤ 170, idealmente con la estructura *ejemplo, ejemplo, tu frase estrella*.

**7 · `amabilidad`: cuán amable fue con Claude (escala de 5).**
Escala: 1 Hostil, 2 Cortante, 3 Cordial, 4 Amable, 5 Un sol.
- `level`: 1 a 5.
- `rudest`: **la frase más grosera que le escribió**, textual, ≤ 80 caracteres. Va enorme y tenue de fondo.
- `rude_quotes`: 1 o 2 citas textuales suyas siendo groseras, ≤ 45 caracteres cada una.
- `nice_quotes`: 1 o 2 citas textuales suyas siendo amables, humildes o simpáticas, ≤ 45 caracteres cada una. Si no hay, dejalo vacío; no las inventes.
- `value`: título gracioso, ≤ 50.
- `detail`: ≤ 170, contrastando las dos caras.

**8 · `trabajo`: cuánto fue trabajo y cuánto fue "trabajo".**
Clasificá cada chat de la muestra en trabajo real o "trabajo" (curiosidades, hobbies, compras, dudas random en horario laboral).
- `work`: % de chats de trabajo real (0 a 100, redondeado a 5).
- `value`: "70% trabajo, 30% “trabajo”" o equivalente, ≤ 50.
- `detail`: ≤ 170, con tres ejemplos del "trabajo" (*normal, normal, absurdo*) y un remate sobre que igual le alcanzó.

**9 · `premio`: el premio que se ganó este año.**
Una categoría de premio de anuario hecha a medida a partir de su patrón más marcado. El título solo ya tiene que ser el chiste.
- `value`: el premio empezando con "Más propenso a…" (o "Most likely to…"), **corto**: ≤ 45 caracteres. El título solo tiene que ser el chiste; el resto del contexto va en `detail`.
- `detail`: ≤ 170, con la prueba concreta.

**10 · `red_flag`: su red flag del año.**
Un patrón de conducta que se repite en varios chats, dicho de frente pero con cariño. Siempre con evidencia concreta (una situación real o una cita).
- `value`: la red flag, ≤ 60 caracteres.
- `detail`: ≤ 170, con la prueba y un remate que la convierta en humblebrag.

**11 · `eras`: los grandes momentos de su año.**
La consigna que ve el usuario es "¿Cuáles fueron tus grandes momentos de este año?". Agrupá los temas por período usando las fechas de los chats y nombrá 3 o 4 etapas consecutivas que cubran el año (en la lista podés llamarlas "Era…").
- `eras`: lista de 3 o 4 `{ "label": "Era Excel", "months": "Ene–Mar" }`. `label` ≤ 24 caracteres; `months` ≤ 10.
- `value`: las eras resumidas en una línea, ≤ 70.
- `detail`: ≤ 170, contando el arco del año con un remate.

**12 · `edad_mental`: su edad mental según sus chats.**
Estimá una edad a partir de temas, forma de escribir y preocupaciones. Tiene que ser sorprendente y estar justificada.
- `age`: número entero entre 8 y 99.
- `proofs`: exactamente 3 pruebas concretas de la muestra, ≤ 60 caracteres cada una.
- `value`: "72 años" o equivalente, ≤ 20.
- `detail`: ≤ 170, el remate que junta las pruebas con algo que lo contradice ("sos un jubilado con stack").

**13 · `cuadro`: dónde cae en el cuadro de 3x3.**
Dos ejes: cómo pide las cosas (`order`: 0 ordenado, 1 neutral, 2 caótico) y cuánto confía en Claude (`trust`: 0 acepta, 1 verifica, 2 discute). Decidí con evidencia: largo y estructura de sus pedidos, cuántas veces pide fuentes, repregunta o discute.
- `order`, `trust`: 0, 1 o 2.
- `value`: el nombre de su casillero, gracioso, ≤ 40 ("Caótico y crédulo").
- `detail`: una o dos oraciones, ≤ 170, que expliquen por qué cae ahí.

**14 · `algo_de_vos`: algo de él que quizás no sabía.**
Un patrón no obvio que cruza varios chats. Tiene que sentirse como una revelación, no como un horóscopo: siempre con 2 o 3 ejemplos concretos.
- `value`: el patrón, ≤ 60.
- `detail`: ≤ 170, con los ejemplos y el remate.

**15 · `descripcion`: cómo lo describiría Claude, con superpoder y kriptonita.**
El cierre emocional: un arquetipo con nombre, una descripción cálida y específica, y las dos caras.
- `value`: el arquetipo, ≤ 40.
- `detail`: ≤ 200, dos oraciones como máximo.
- `superpower`: su superpoder, ≤ 60 caracteres.
- `kryptonite`: su kriptonita, ≤ 60 caracteres.

**Starter pack (`starter_pack`, va en el cierre, no es una slide).**
- `items`: exactamente 4 objetos, frases o temas que lo resumen, como el meme, ≤ 28 caracteres cada uno ("Una planilla", "“una más y listo”").

La portada y el cierre se arman solos con estos datos. El cierre es una grilla de baldosas con sus números y su starter pack.

## Paso 4 · Escribir `data.json`

```json
{
  "lang": "es",
  "year": 2026,
  "name": "Nombre o null",
  "slides": {
    "pregunta_estupida": { "value": "…", "detail": "…" },
    "titulo_random":     { "value": "…", "detail": "…" },
    "pedido_ambicioso":  { "value": "…", "detail": "…" },
    "frase_del_ano":     { "value": "…", "detail": "…" },
    "obsesion_72h":      { "value": "…", "range": "25 al 28 de abril", "detail": "…" },
    "no_perdonas":       { "value": "Que …", "detail": "…" },
    "amabilidad":        { "value": "…", "detail": "…", "level": 3, "rudest": "…", "rude_quotes": ["…"], "nice_quotes": ["…"] },
    "trabajo":           { "value": "70% trabajo, 30% “trabajo”", "detail": "…", "work": 70 },
    "premio":            { "value": "Más propenso a …", "detail": "…" },
    "red_flag":          { "value": "…", "detail": "…" },
    "eras":              { "value": "…", "detail": "…", "eras": [ { "label": "…", "months": "Ene–Mar" } ] },
    "edad_mental":       { "value": "72 años", "detail": "…", "age": 72, "proofs": ["…", "…", "…"] },
    "cuadro":            { "value": "…", "detail": "…", "order": 0, "trust": 2 },
    "algo_de_vos":       { "value": "…", "detail": "…" },
    "descripcion":       { "value": "…", "detail": "…", "superpower": "…", "kryptonite": "…" },
    "starter_pack":      { "items": ["…", "…", "…", "…"] }
  }
}
```

- `year`: el año en curso.
- `name`: el nombre de pila del usuario, solo si ya lo sabés por el contexto de esta conversación. No lo busques. Si no lo sabés, `null`.

## Paso 5 · Armar y entregar

1. Prepará la carpeta de trabajo. Extraé el reproductor y el script de armado de sus `.md` (reemplazá `<carpeta de esta skill>` por la ruta real):
   ```bash
   mkdir -p /tmp/wrapped && cd /tmp/wrapped
   python3 - "<carpeta de esta skill>" <<'PY'
   import re, sys, pathlib
   ref = pathlib.Path(sys.argv[1]) / "reference"
   for src, dst, lang in (("template.md", "template.html", "html"), ("build.md", "build.py", "python")):
       text = (ref / src).read_text(encoding="utf-8")
       code = re.search(r"````" + lang + r"\n(.*)\n````", text, re.S).group(1)
       pathlib.Path(dst).write_text(code, encoding="utf-8")
   PY
   ```
   Después bajá las dos tipografías del diseño, Bricolage Grotesque e Instrument Serif. Son fuentes libres (licencia OFL) publicadas en npm por Fontsource. `npm pack` solo descarga el paquete comprimido, sin instalarlo ni correr nada:
   ```bash
   mkdir -p /tmp/wrapped/fonts && cd /tmp/wrapped/fonts
   npm pack --silent @fontsource-variable/bricolage-grotesque@5.3.0 @fontsource/instrument-serif@5.3.0
   for f in *.tgz; do tar -xzf "$f"; done
   ```
   Si no hay red o `npm` falla, seguí igual: el Wrapped sale con las fuentes del sistema y todo lo demás funciona.
2. Armá el HTML (sin `--fonts` si no pudiste bajar las fuentes):
   ```bash
   python3 /tmp/wrapped/build.py data.json claude-wrapped-<year>.html --images "<carpeta de esta skill>/assets" --fonts /tmp/wrapped/fonts
   ```
   - Si imprime `ERROR`, corregí el JSON y volvé a correrlo.
   - Si imprime `AVISO` por textos largos, acortalos y volvé a correrlo. El aviso de fuente del sistema no requiere nada.
3. Entregá el HTML, en este orden de preferencia:
   - si tenés una herramienta para publicar artifacts desde un archivo, publicalo con el título `Claude Wrapped <year>`. Si además existe una herramienta para declarar capacidades del artifact, declarale `{ "downloads": true }` después de publicar: es lo que permite guardar o compartir los JPG desde adentro del artifact (en la app de iOS abre la hoja de compartir nativa);
   - si no, creá un artifact HTML con el contenido completo del archivo;
   - si tampoco podés, mandá el archivo con la herramienta para compartir archivos.
4. Cerrá con una o dos oraciones en su idioma: que lo abra en pantalla completa (mejor en el celular), que toque para avanzar y que cada slide tiene un botón para compartirla como imagen. No resumas los insights en el chat: la gracia es descubrirlos en la presentación.

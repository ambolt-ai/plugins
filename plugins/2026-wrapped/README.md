# AI Wrapped 2026

Plugin para Claude creado por [Ambolt Studio](https://ambolt.studio).

## Qué hace

Cuando le pedís tu Wrapped, Claude:

1. Repasa una muestra amplia de tus chats de los últimos 12 meses con su búsqueda de chats.
2. Busca patrones en cómo lo usaste: de qué hablás, cómo pedís las cosas, qué corregís y en qué te obsesionaste.
3. Escribe 15 insights sobre vos, en tono de roast respetuoso.
4. Arma una presentación vertical animada, pensada para el celular, con una slide por insight. Cada slide muestra primero la pregunta y después la respuesta, y tiene un botón para guardarla o compartirla como imagen.
5. Te la entrega como un artifact privado de tu cuenta.

Los 15 insights, en orden:

1. La pregunta más estúpida que le hiciste a Claude
2. El título de chat más raro de tu historial
3. Lo más grande que le pediste en un solo mensaje
4. Tu frase del año
5. Tu obsesión más intensa y más corta
6. Lo que no le perdonás a Claude
7. Qué tan amable fuiste con Claude
8. Cuánto fue trabajo y cuánto fue "trabajo"
9. El premio que te ganaste este año
10. Tu red flag del año
11. Tus grandes momentos del año
12. Tu edad mental según tus chats
13. Dónde caés en el cuadro de cómo pedís las cosas
14. Algo de vos que quizás no sabías
15. Cómo te describiría Claude, con tu superpoder y tu kriptonita

Cierra con una slide que resume tu año y tu starter pack.

## Marca de Ambolt en las imágenes

Cada slide de la presentación, y cada imagen que compartas desde ella, lleva un pie chico abajo a la derecha con el ícono de GitHub, el texto "ambolt-ai/plugins" y la marca "ambolt" de Ambolt Studio, que es quien hizo el plugin. Es lo único propio que el plugin agrega a lo que publicás: no hay links de afiliados ni otra publicidad.

## Cómo usarlo

Una vez instalado, pedile a Claude algo como:

- "Haceme mi Claude Wrapped"
- "Quiero ver mi wrapped del año"
- "Armame el resumen de mi año con Claude"

No hace falta darle nada más. Claude junta la información, arma la presentación y te la entrega lista.

## Requisitos

- Funciona en claude.ai y en la app de escritorio.
- Necesita un plan pago de Claude (Pro, Max, Team o Enterprise) con la opción **Search and reference chats** activada en Settings.
- Corrélo en un chat que esté fuera de cualquier proyecto. Adentro de un proyecto, Claude solo ve los chats de ese proyecto.
- Está en español (con voseo o tuteo, según cómo escribas) y en inglés.

## Privacidad

Wrapped funciona entero dentro de Claude. Cuando se lo pedís, Claude repasa tus conversaciones anteriores con su búsqueda de chats (la opción **Search and reference chats** de Settings) y arma la presentación en esa misma conversación.

El plugin son instrucciones y una plantilla. No incluye servidores ni conectores, así que lo que Claude lee no le llega a Ambolt ni a nadie más, y tampoco queda guardado para otros chats. Lo único que baja de internet son las dos tipografías libres del diseño, desde npm, sin mandar nada tuyo. La presentación es un artifact privado de tu cuenta y solo la ve otra persona si decidís compartirla.

Como cada slide se puede compartir como imagen, Claude deja afuera los temas personales y los nombres de otras personas. Igual conviene mirar cada imagen antes de publicarla.

## Instalación

En claude.ai o en la app de escritorio, agregá el marketplace `ambolt-ai/plugins` desde **Customize > Plugins > Add > Add marketplace** y activá **AI Wrapped 2026**. Las instrucciones completas están en el [repositorio de plugins de Ambolt](https://github.com/ambolt-ai/plugins).

En Claude Code:

```bash
/plugin install 2026-wrapped --marketplace ambolt-ai/plugins
```

## Licencia

MIT. Ver [LICENSE](../../LICENSE).

## Contacto

¿Dudas o sugerencias? Escribinos a través de [ambolt.studio](https://ambolt.studio).

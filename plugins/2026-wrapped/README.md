# Wrapped

Plugin para Claude creado por [Ambolt Studio](https://ambolt.studio).

## Qué hace

Arma tu año con Claude al estilo Spotify Wrapped. Claude lee una muestra de tus chats de los últimos 12 meses y saca 15 insights sobre vos: la pregunta más absurda que le hiciste, tu frase del año, tu red flag, tu edad mental según tus chats, dónde caés en el cuadro de cómo pedís las cosas, y más. El resultado es una presentación vertical animada, con un botón en cada slide para compartirla como imagen.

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

En claude.ai o en la app de escritorio, agregá el marketplace `ambolt-ai/plugins` desde **Customize > Plugins > Add > Add marketplace** y activá **Wrapped**. Las instrucciones completas están en el [repositorio de plugins de Ambolt](https://github.com/ambolt-ai/plugins).

En Claude Code:

```bash
/plugin install 2026-wrapped --marketplace ambolt-ai/plugins
```

## Licencia

MIT. Ver [LICENSE](../../LICENSE).

## Contacto

¿Dudas o sugerencias? Escribinos a través de [ambolt.studio](https://ambolt.studio).

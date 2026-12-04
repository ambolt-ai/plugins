# Plugins de Ambolt Studio para Claude

Plugins y skills para Claude creados por [Ambolt Studio](https://ambolt.studio). Cada plugin le enseña a Claude a resolver una tarea concreta de trabajo de punta a punta, con el mismo criterio cada vez.

## Cómo instalarlos

### En claude.ai o en la app de escritorio

**Opción 1: agregar el catálogo completo (recomendada).** Lo hacés una sola vez y recibís las actualizaciones.

1. Entrá a **Customize > Plugins**.
2. Elegí **Add > Add marketplace**.
3. Pegá `ambolt-ai/plugins` y confirmá.
4. Los plugins de Ambolt aparecen en la lista. Abrí el que quieras y activalo.

**Opción 2: instalar un plugin suelto.** Descargá el `.zip` del plugin desde [ambolt.studio](https://ambolt.studio) y subilo en **Customize > Plugins > Add > Upload plugin**. Esta opción no recibe actualizaciones.

### En Claude Code

```bash
claude plugin marketplace add ambolt-ai/plugins
claude plugin install <nombre-del-plugin>@ambolt
```

## Plugins disponibles

| Plugin | Para qué sirve |
| :- | :- |
| [AI Wrapped 2026](plugins/2026-wrapped) | Cada diciembre, Spotify te muestra lo que escuchaste en el año. Nos preguntamos cómo sería ese resumen con Claude: tu pregunta más absurda, tu frase del año, tu red flag. Pedile tu Wrapped y descubrilo. |

## Contacto

¿Dudas, problemas o ideas? Escribinos a través de [ambolt.studio](https://ambolt.studio) o abrí un issue en este repositorio.

## Privacidad

Los plugins no tienen servidores propios y Ambolt no recibe tus datos. Ver la [política de privacidad](PRIVACY.md).

## Licencia

MIT. Ver [LICENSE](LICENSE).

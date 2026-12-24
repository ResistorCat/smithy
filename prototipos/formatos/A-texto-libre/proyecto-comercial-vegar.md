# Proyecto: Comercial Vegar

Configuración de proyecto de smithy, versión 0 (prototipo). Los valores marcados **[ejemplo a confirmar]** o **[por llenar]** no están decididos todavía.

## Versión de smithy

Este proyecto lee smithy en latest.

## Tipo de proyecto

Proyecto personal de negocio. Se trabaja con Claude, Antigravity y Linear.

## Repos

- **ResistorCat/vegar.cl:** monorepo con pnpm y Turborepo. Tiene tres apps: `apps/panel`, `apps/catalog` y `apps/mcp`.
- **ResistorCat/workspace:** repo compartido con otros proyectos.

Cada ticket dice en cuál de los dos se trabaja.

## Gestor de tickets

Linear, equipo DEV, proyecto "[Business] Comercial Vegar". Ahí viven los tickets y el plan del proyecto (hitos y prioridades).

## Destino de conocimiento

Obligatorio. **[por llenar]** Aquí va dónde viven el glosario, los ADRs y las specs de este proyecto. Smithy no parte sin este valor.

## Modelos por rol

- **Orquestador:** Claude, en Claude Code.
- **Implementador:** Antigravity. Lo fundacional lo implementa Claude.
- **Revisor:** Claude, en Claude Code. Es de otro proveedor que el implementador, como pide un proyecto personal. Cuando lo fundacional lo implementó Claude, revisa Gemini en Antigravity. **[ejemplo a confirmar]**
- **Segunda opinión al planificar y revisar:** **[ejemplo a confirmar]** Gemini en Antigravity.

## Tamaño de PR

Tope de 400 líneas cambiadas por PR, sin contar archivos generados ni lockfiles. **[ejemplo a confirmar]**

Los tickets se cortan para quedar bajo este tope. Si al implementar la PR lo pasa, el implementador se detiene y propone partir el ticket.

## Rúbrica de priorización

Escala de 1 a 3 para impacto y para esfuerzo. Al poner cada nota se nombra la regla que cumple. **[ejemplo a confirmar]**

Impacto:
- **1:** mejora algo interno que el negocio no nota.
- **2:** ahorra trabajo manual repetido o quita un error que hoy se corrige a mano.
- **3:** desbloquea ventas o algo que hoy no se puede hacer.

Esfuerzo:
- **1:** cabe en un ticket.
- **2:** necesita varios tickets, sin cambiar la forma de los datos.
- **3:** cambia la forma de los datos o toca más de una app.

## Recetas

Se usan las recetas de smithy sin cambios. En este proyecto está activa la regla de escribir un script chico para cambios repetitivos o mecánicos, por ser personal.

La herramienta para probar que los tests miden comportamiento (por ejemplo, mutation testing) es **[por llenar]**.

## Archivos de reglas

AGENTS.md es la única fuente de reglas, escrita sin depender de un agente. No hay CLAUDE.md.

## Pull requests

- El cuerpo de la PR va en español. El código va en inglés.
- Ninguna PR se mergea sin el QA manual del dev. Smithy nunca hace merge.

## Stack

- UI con ReUI (sobre shadcn) y Base UI. No se usa Radix.
- Textos de la interfaz con next-intl.

## Reglas de código

El revisor las aplica como criterios propios del proyecto, además de los fijos.

- `types.ts`, `constants.ts` y `helpers.ts` van como archivos hermanos del módulo que los usa.
- Cada componente vive en su carpeta, con un `index.tsx`.
- Sin lógica dentro del `return` de un componente.
- Los tests van en `tests/`, junto a `src/`, con sus fixtures como archivos hermanos.
- Sin comentarios ni docstrings.
- Las constantes van en MAYÚSCULAS.
- Sin strings hardcodeados.
- Sin código placeholder.

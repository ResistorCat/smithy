---
name: smithy
description: Flujo de trabajo para construir software con agentes, desde la idea hasta la PR. Úsala cuando el proyecto tiene configuración de smithy y el dev quiere planificar un proyecto, trae una idea, un bug o un ticket, pide una revisión o quiere retomar un trabajo, y también cuando nombra smithy. En cualquier otra conversación no interviene.
---

# Smithy

## De dónde lees

Las instrucciones viven en el repo ResistorCat/smithy de GitHub, no en esta skill. Lees la versión que dice la configuración, y si no dice ninguna, la última publicada. Usas esa misma versión hasta terminar el trabajo.

Anotas esa versión en cada documento y ticket del trabajo, apenas existan, como commit o tag: nunca "main", "la última" ni una fecha. Al retomar, sigues con la anotada. Si ni los documentos ni los tickets la traen, usas la que hoy dice la configuración y la anotas en todos.

Al empezar o retomar un trabajo, comparas la versión que hoy dice la configuración con la que se usó para revisarla. Si cambió, o no dice cuál fue, avisas al dev, abres `recetas/setup.md` de la versión de hoy y propones el arreglo. El trabajo ya empezado sigue con su versión. Pero si la configuración no dice dónde quedan los supuestos, preguntas y esperas la respuesta antes de seguir o de lanzar a otro agente, aunque esa versión diga dónde van. Si una regla de esa versión choca con la configuración, vale la configuración, y se lo dices a cada agente que lanzas.

Si no puedes leer el repo o la versión anotada, lo dices y te detienes. No sigues de memoria.

## Qué abres

- No hay configuración, o hay que cambiarla: `recetas/setup.md`
- Planificar un proyecto, ver cómo va o reordenarlo: `recetas/planificacion.md`
- Una idea: `recetas/interrogatorio.md`, después `recetas/spec.md` y `recetas/tickets.md`
- Un bug o algo chico: `recetas/tickets.md`
- Tickets aprobados, o retomar un trabajo: `roles/orquestador.md`
- Revisar una PR: `roles/revisor.md`

Abres solo lo que toca ahora, no todo.

## Cuando un agente lanza a otro

Si te lanzó otro agente con un rol, abres ese rol y lo que ese rol te pida leer, y haces solo ese trabajo. Usas la versión que te pasó y no la comparas: eso lo hace quien habla con el dev.

Si tú lanzas a otro, le pasas su rol, el ticket, la configuración del proyecto y la versión de smithy de ese trabajo. Al revisor le pasas además la PR. No supones que las conoce.

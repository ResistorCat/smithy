---
name: smithy
description: Flujo de trabajo para construir software con agentes, desde la idea hasta la PR. Úsala cuando el proyecto tiene configuración de smithy y el dev quiere planificar un proyecto, trae una idea, un bug o un ticket, pide una revisión o quiere retomar un trabajo, y también cuando nombra smithy. En cualquier otra conversación no interviene.
---

# Smithy

## De dónde lees

Las instrucciones viven en el repo ResistorCat/smithy de GitHub, no en esta skill. Lees la versión que dice hoy la configuración, y si no dice ninguna, la última publicada. Vale también para un trabajo a medias. Si smithy y la configuración chocan, vale la configuración.

Al empezar o retomar un trabajo, comparas esa versión con la que se usó para revisar la configuración. Si cambió, lees qué sumó el changelog entre las dos. Solo si pide cambiar algo en esta configuración o fuera de ella, como reinstalar la skill, avisas al dev, abres `recetas/setup.md` y propones el arreglo. Si no pide nada, sigues sin avisar. Si la configuración no dice un commit o un tag con que se revisó, también avisas y abres el setup.

Si no puedes leer el repo o esa versión, lo dices y te detienes. No sigues de memoria.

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

Si tú lanzas a otro, le pasas su rol, el ticket, la configuración del proyecto, el repo de smithy y la versión que leíste, como commit o tag. Al revisor le pasas además la PR. No supones que las conoce.

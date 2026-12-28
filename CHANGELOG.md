# Changelog

Smithy usa semver, visto desde la configuración de un proyecto:

- **Mayor:** hay que cambiar la configuración. La nota dice cómo.
- **Menor:** hay algo nuevo y la configuración que tienes sigue sirviendo.
- **Parche:** se corrige o aclara un texto.

Mientras sea 0.x, un cambio menor también puede pedir cambios en la configuración, y la nota lo dice.

Cada PR anota su cambio en "Sin publicar". Cuando el dev decide publicar, esos cambios pasan a una versión nueva con su tag. Los proyectos que usan "la última" reciben la última publicada.

## Sin publicar

Este cambio menor pide cambios en la configuración.

**Qué cambiar en la configuración**

- Título 1, Versión de smithy: si la versión con que se revisó es "main", "la última" o una fecha, cámbiala por un commit o un tag. Si dice que se anota la versión de cada trabajo, o que un trabajo sigue con ella hasta terminar, quita esa parte.
- Título 3, Tickets: si tu configuración no tiene un estado propio para aprobado, agrega que vale solo lo que apruebes en la conversación y que un comentario no aprueba. Si otros estados coinciden, agrega que un comentario en el ticket dice en cuál va, y que vale solo el tuyo o el de tus agentes.
- Título 3, Tickets: agrega dónde quedan los supuestos del implementador y escribe que ahí van también las causas descartadas de un bug. Smithy recomienda el ticket. Si es un lugar público, también si es el ticket, cualquiera podrá verlos y salen con tu cuenta. Los estados y el lugar de las rondas de revisión que ya elegiste no cambian.
- Título 4, Conocimiento: ahora dice también dónde viven las ideas del plan de un proyecto. No cambies nada si tu configuración manda todo el conocimiento a un solo lugar: las ideas van ahí, en un solo documento. Si reparte el conocimiento en varios lugares o carpetas, agrega en cuál van las ideas. Si van como tickets, di en qué estado quedan, que nunca es el de aprobado. Hace falta solo para planificar un proyecto.
- Título 12, Priorización: es nuevo. Dice con qué escala se ponen las notas de impacto y esfuerzo, qué significa cada nivel y cómo se desempata. Hace falta solo para planificar un proyecto.

**Qué cambiar fuera de la configuración**

- Reinstala la skill de entrada. La copia instalada no reconoce la planificación de proyectos ni avisa si tu configuración quedó atrás.
- Si un plan ya guardó sus ideas como tickets, el agente propone moverlas al actualizar la configuración, como dice "Cómo revisas el avance" en `recetas/planificacion.md`.

**Qué cambia en smithy**

- Setup: recomienda los estados que el gestor ya trae y no propone crear otros. Pregunta cada decisión y revisa el texto final antes de mostrarlo. Al actualizar una configuración, pregunta lo que falta antes de proponer el arreglo. Lo que solo hace falta para planificar queda anotado como pendiente. Si no sabe dónde quedan los supuestos, espera la respuesta, también en un trabajo a medias. Si aprobado no tiene un estado propio, vale solo lo que el dev apruebe en la conversación.
- Estado bloqueado: si la configuración no tiene uno, el ticket queda donde está, con un comentario que dice qué falta.
- PR: dice qué cambia, por qué, cómo probarlo y cómo se probó. Los supuestos y las causas descartadas de un bug ya no van en la PR. Las causas van con los supuestos.
- Skill de entrada: al empezar o retomar un trabajo, avisa solo si el changelog pide cambiar algo en tu configuración o fuera de ella, como reinstalar la skill. Un trabajo a medias usa la versión que dice hoy la configuración. Si smithy y la configuración chocan, vale la configuración.
- Escritura: los tickets, documentos, commits y PRs de un proyecto no mencionan smithy ni su versión. No hace falta tocar los que ya lo mencionan.
- Planificación de proyecto: receta nueva. Va desde entender el proyecto hasta ordenar sus ideas en hitos. El dev pone las notas y aprueba el orden.
- Ideas del plan: van donde diga la configuración, y smithy recomienda un solo documento. En el gestor de tickets se crean los hitos, y los tickets para implementar una idea van a su hito.
- Interrogatorio: si la idea viene de un plan, el agente lee su ficha y la visión antes de preguntar.
- Orquestador: no lanza un ticket aprobado que es una idea. Lo es el que deja por decidir qué se construye, y la ficha de un plan que da varios tickets. Si duda, pregunta. Avisa una vez y propone pasar la idea al plan o hacer su interrogatorio en otra conversación. Lo que depende de ella espera. Las configuraciones ya hechas no cambian por este punto.

## 0.2.0

Este cambio menor pide cambios en la configuración.

**Qué cambiar en la configuración**

- Título 3, Tickets: agrega el estado "terminado", que es cuando el dev hizo el merge. "Listo" es cuando el revisor aprobó y falta el QA del dev. Agrega también dónde deja el revisor su revisión.
- Título 8, Cómo se prueba el producto: agrega en qué dispositivo lo prueba el dev y en qué dirección lo abre.
- Título 11, Prácticas y herramientas: es nuevo. Dice qué prácticas sigue el proyecto y con qué herramientas, o dónde están escritas.

**Qué cambia en smithy**

- Setup: el agente muestra lo que pide aprobar, espera un sí claro al texto final y comprueba que la configuración se guardó. Si el proyecto lanza agentes, prueba uno.
- Interrogatorio y spec: el agente no cambia por su cuenta algo que el dev ya aprobó. Lo riesgoso lo pregunta en vez de suponerlo.
- Tickets: el agente revisa el corte antes de mostrarlo, para que cada ticket se pueda probar solo.
- Implementador: prueba en las mismas condiciones que el dev, o dice cuáles no pudo reproducir.
- Orquestador: cada agente lee el ticket original, sin resumen. Encadena solo los tickets que el dev autorizó.
- Revisor: deja cada ronda por escrito y responde todos los criterios. No hay hallazgos menores. La revisión adversarial tiene instrucciones propias.

## 0.1.0

Primera versión: skill de entrada, roles, recetas, criterios, reglas de escritura y setup.

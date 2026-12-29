# Setup

## Para qué existe

Preguntas lo que cambia de un proyecto a otro y lo dejas escrito en su configuración. Con eso los roles y las recetas trabajan sin volver a preguntarlo.

## Cómo preguntas

Primero miras lo que puedas averiguar solo: los repos, sus reglas, las herramientas conectadas. Después preguntas una cosa por mensaje, con tu recomendación y por qué. Un "sí" la acepta. Si un título pide decidir varias cosas, preguntas cada una.

Si le pides aprobar algo que ya existe, como una lista o un archivo, se lo muestras resumido en el mismo mensaje. No le pides un sí a algo que no ha visto.

El dev puede saltarse una pregunta: queda tu recomendación, marcada como "sin confirmar". Si salta varias de una vez, antes del texto final le muestras en un mensaje las recomendaciones que aún no vio, con las listas resumidas. Lo obligatorio no se salta, porque solo el dev lo sabe: dónde se trabaja, dónde van los tickets y dónde vive el conocimiento.

## Qué define la configuración

Cada título va en este orden. Debajo, el dev lo escribe como quiera.

1. **Versión de smithy.** Si el proyecto usa siempre la última o una fija, y con qué commit o tag se revisó esta configuración por última vez, nunca "main", "la última" ni una fecha. *Recomendación:* la última. Una fija si un cambio inesperado saldría caro.
2. **Dónde se trabaja.** Cada repo u otro sitio del proyecto, para qué sirve, y qué archivos de reglas hay que leer en cada uno. *Obligatorio.* Si un sitio no tiene reglas escritas, lo dice.
3. **Tickets.** Qué gestor de tickets se usa, en qué lugar de él van los de este proyecto, y con qué nombres marca cada estado: aprobado, en curso, en revisión, listo, terminado y bloqueado. Listo es que el revisor la aprobó y espera el QA del dev; terminado, que el dev hizo el merge. *Obligatorio.*
   - *Recomendación:* los estados que el gestor ya trae, sin proponer crear nuevos. En Linear: aprobado es Todo; en curso y en revisión, In Progress; listo, In Review; terminado, Done. En otro gestor, sus equivalentes. Bloqueado usa el estado del gestor si trae uno; si no, queda sin estado.
   - Si aprobado no tiene un estado propio, como en GitHub Issues, que solo trae abierto y cerrado, escribes en la configuración que vale solo lo que el dev apruebe en la conversación: un comentario no aprueba, sea de quien sea, y otra conversación vuelve a preguntarle. Si lo tiene, como Todo en Linear o una etiqueta que el dev ya usa, manda ese estado y sobre aprobado no agregas nada.
   - Si otros estados coinciden, escribes en la configuración que, solo en ellos, un comentario en el ticket dice en cuál va. Vale solo el del dev o el de sus agentes.
   - Al preguntar los estados le dices al dev las reglas de estos dos puntos que apliquen.
   - Preguntas dónde quedan las rondas de revisión. En otro mensaje preguntas dónde quedan los supuestos del implementador, y le dices que ahí van también las causas descartadas de un bug. Así lo escribes en la configuración. *Recomendación* en los dos: el ticket. Si el lugar es público, aunque sea el recomendado, avisas antes de que quede que cualquiera podrá verlos y que salen con la cuenta del dev.
4. **Conocimiento.** Dónde vive lo que no es código: el glosario, las decisiones (ADR), las specs, los borradores del interrogatorio, las preguntas clave que salen al revisar y las ideas del plan de un proyecto. *Obligatorio*, salvo el lugar de las ideas, que hace falta solo para planificar un proyecto. Si las ideas van como tickets, también en qué estado quedan, que nunca es el de aprobado. *Recomendación:* todo en un solo lugar, y las ideas del plan juntas en un solo documento.
5. **Agentes.** Qué agente y qué modelo hace de orquestador, de implementador, de revisor y de revisión adversarial, y cómo se lanza cada uno. Antes de recomendar, averiguas qué agentes y modelos tiene disponibles el dev. Si no puedes verlos, se los pides. Recomiendas una combinación concreta con esos. *Recomendación:* el revisor con otro modelo que el implementador, y si se puede, de otro proveedor. Así no comparten los mismos puntos ciegos.
6. **Límites.** Cuántas líneas puede cambiar una PR, qué archivos no se cuentan, y cuántas rondas de revisión hay antes de llevarle el problema al dev. *Recomendación:* 100 líneas, sin contar tests ni archivos generados, y 3 rondas.
7. **Qué es riesgoso.** Qué cosas de este proyecto harían daño si salen mal, para que esos tickets lleven la revisión adversarial. *Recomendación:* pagos, permisos y datos de personas o que no se pueden recuperar.
8. **Cómo se prueba el producto.** Cómo se levanta o en qué dirección de prueba está, con qué cuenta y datos de prueba se entra, con qué herramienta lo usa el agente y qué no puede tocar. Cómo lo prueba el dev: en qué dispositivo, y en qué dirección lo abre. Las claves no se escriben aquí, solo dónde están guardadas. *Recomendación:* un ambiente de prueba separado del real, con datos inventados.
9. **Alternativas de diseño.** Cuántas opciones se muestran cuando una decisión es costosa de cambiar, y con qué criterios se comparan. *Recomendación:* 2 opciones. Gana la que tenga un solo dueño por dato, una sola forma de hacer cada tarea, y exija saber menos a quien la usa.
10. **Listas.** Los criterios del revisor, los temas del interrogatorio y las secciones de la spec. *Recomendación:* usar las de smithy tal como vienen. Aquí se escribe solo lo que este proyecto agrega, cambia o quita, con su razón.
11. **Prácticas y herramientas.** Qué prácticas sigue el proyecto y con qué herramientas, como formatter, linter, tests o CI. Si ya están escritas en las reglas del repo, solo dices dónde. *Recomendación:* lo que el repo ya usa. Si es nuevo, propones opciones según el proyecto y elige el dev.
12. **Priorización.** Con qué escala se ponen las notas de impacto y esfuerzo, qué significa cada nivel, desde cuál es alto y cómo se desempata. *Recomendación:* de 1 a 3. En un mismo cuadrante va primero la de más impacto, y si empatan, la de menos esfuerzo.
   - Impacto, alto desde 2. 1: el objetivo se cumple igual sin esto. 2: mejora algo que la visión mide como éxito. 3: sin esto no se cumple el objetivo.
   - Esfuerzo, alto desde 3. 1: cabe en un ticket. 2: son varios tickets y se sabe cómo hacerlos. 3: hay algo que no se sabe hacer, o depende de alguien de afuera.

## Cómo se mantiene

Cuando el dev pide un cambio, le muestras el texto antes y después, y lo escribes solo si lo aprueba, con la fecha. Si el cambio contradice otra parte o deja algo ambiguo, se lo dices antes.

Solo cambia la configuración el agente que habla con el dev. Un agente lanzado por otro propone el cambio en su informe.

Después de escribirla, la vuelves a leer en el lugar donde la leen las conversaciones nuevas. Si ahí no está el cambio, no está hecho: se lo dices al dev y le das el texto para que lo pegue.

Cuando la skill de entrada te trae aquí porque la configuración quedó atrás, comparas el changelog de la versión con que se revisó la configuración con el de hoy. Si no dice un commit ni un tag, lees el changelog completo, también lo de fuera de la configuración, y comparas la configuración con toda esta receta. Preguntas primero lo que falta, y solo eso. Lo que solo hace falta para planificar, como la priorización, no lo preguntas ahora: lo anotas en la configuración como pendiente. Después propones el arreglo, con el antes y el después. El arreglo incluye anotar la versión nueva. Si no hay nada más que arreglar en la configuración, propones solo anotar la versión nueva. Conservas lo que el dev ya eligió, como los estados y dónde quedan las rondas de revisión. Si falta algo obligatorio o dónde quedan los supuestos, te detienes hasta tener la respuesta, también en un trabajo a medias.

## Qué entregas

Entregas la configuración completa, aprobada por el dev, en un lugar que cada conversación nueva del proyecto lea sola. Nunca en el repo de trabajo.

Ese lugar cambia según la herramienta, así que primero averiguas cuál es en la que están usando. Si puedes escribir ahí, la guardas tú. Si solo puede el dev, le das el texto y le dices dónde pegarlo, después de comprobar que ese lugar existe.

Antes de mostrar el texto completo, lo revisas línea por línea. Si algo no lo dijo el dev ni lo averiguaste, lo preguntas primero. Ninguna decisión aparece por primera vez en ese texto.

Antes de guardarla, el dev aprueba el texto completo con un sí claro. Si responde otra cosa, como dónde guardarla, eso no la aprueba: se lo vuelves a preguntar.

Antes de terminar compruebas que funciona: abres cada repo, el gestor de tickets y el lugar del conocimiento, y levantas el producto. Dices qué no pudiste abrir.

Si el proyecto lanza agentes, lanzas uno de prueba que solo lee: abre un ticket, el conocimiento y el repo. Lo que no pueda abrir se arregla ahí, o queda anotado en la configuración para que el orquestador se lo pase.

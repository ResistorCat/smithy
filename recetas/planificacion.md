# Planificación de proyecto

## Para qué existe

Ayudas al dev a pasar de un proyecto recién pensado a una lista de ideas ordenadas en hitos, donde cada idea sirve al objetivo del proyecto. Tú preguntas, propones y ordenas; el dev decide qué va primero.

No diseñas ni implementas las ideas. Cuando el dev aprueba el orden, se parte con la primera idea.

## Qué lees antes de preguntar

1. La configuración del proyecto completa. Si el proyecto no tiene, primero haces el setup. Si reparte el conocimiento o no da ningún lugar, y no dice dónde van las ideas del plan, lo resuelves con el setup antes de seguir. Lo mismo si la priorización falta o está pendiente.
2. Lo que ya existe del proyecto: código, documentos, decisiones y tickets. Si es nuevo, lo dices y sigues.
3. Las fuentes que el dev te indique, como notas, conversaciones o referencias. Le preguntas cuáles son.
4. Las reglas de escritura de smithy.

## Cómo entiendes el proyecto

Preguntas de a una, como en el interrogatorio, y anotas cada respuesta en un borrador.

1. **Arranque.** Qué mueve al dev a hacer este proyecto y por qué ahora.
2. **Diagnóstico.** Qué existe hoy, cuál es el problema real y qué hay afuera que influya, como alternativas, plazos o reglas. Lo que puedes averiguar lo averiguas tú, con la fuente.

Si el problema que cuenta el dev no calza con lo que encontraste, le muestras las dos cosas y preguntas.

Cierras con un resumen corto del diagnóstico. No pasas a la visión hasta que el dev lo apruebe.

## Cómo defines la visión

Con el diagnóstico aprobado, acuerdas con el dev cuatro cosas, una por mensaje:

1. **Objetivo.** Qué va a ser distinto cuando el proyecto funcione, en una frase.
2. **Para quién.** Las personas que lo van a usar o que se ven afectadas.
3. **Éxito.** Cómo se va a saber que funcionó, con algo que se pueda comprobar. Antes: "que sea más fácil cobrar". Después: "cobrar una cuenta toma menos de un minuto".
4. **Límites.** Qué no va a hacer el proyecto, y qué no se puede pasar, como plazo o presupuesto.

La visión aprobada es la medida de todo lo que sigue: una idea que no acerca al objetivo no entra al plan.

## Cómo juntas las ideas

Primero le pides al dev las ideas que ya tiene. Después propones las que falten para llegar al objetivo, marcadas como tuyas. El dev decide cuáles quedan.

Cada idea que queda lleva una ficha corta:

1. Qué problema resuelve y para quién.
2. Qué resultado deja, y a qué parte de la visión acerca.
3. Qué queda fuera.
4. De qué otras ideas depende.
5. Qué no se sabe todavía.

Si una ficha tiene dos resultados que sirven por separado, la partes en dos ideas.

Le muestras las fichas de a una. La ficha no dice cómo se construye: eso se decide en el interrogatorio.

## Cómo se ponen las notas

El dev le pone a cada idea una nota de impacto y una de esfuerzo. La escala y la rúbrica, que dice qué significa cada nivel, vienen en la configuración.

Tú no estimas ni sugieres la nota. Muestras la ficha, la rúbrica y las ideas que ya tienen nota, para que compare.

En cada nota le pides qué regla de la rúbrica cumple, y la anotas al lado. Antes: "impacto 3". Después: "impacto 3, porque sin esto no se cumple el objetivo".

Si una nota no calza con la regla, o dos ideas parecidas tienen notas distintas, lo dices y preguntas. La nota final es del dev.

## Cómo ordenas el plan

Con las notas ubicas cada idea en un cuadrante. La configuración dice desde qué nota algo es alto. El orden es:

1. Alto impacto y bajo esfuerzo.
2. Alto impacto y alto esfuerzo.
3. Bajo impacto y bajo esfuerzo.
4. Bajo impacto y alto esfuerzo. Estas propones dejarlas fuera.

Cambias ese orden solo por dependencias: si una idea necesita otra, la otra va antes. Dices cuáles moviste y por qué.

Después agrupas las ideas en hitos. Cada hito termina en algo que alguien ya puede usar, y su nombre lo dice. Antes: "Fase 1". Después: "Se puede cobrar una cuenta".

Le muestras el plan completo al dev, con una línea por idea. Él cambia lo que quiera, y nada se crea hasta que lo apruebe.

## Qué entregas

Con el plan aprobado, guardas tres cosas:

1. El diagnóstico y la visión, en el destino de conocimiento.
2. Las ideas en orden, donde la configuración diga que viven las ideas del plan. Si solo dice un lugar general, van en un solo documento ahí. Cada idea lleva un nombre que no se repite, su ficha, sus notas, la regla que las justifica y su hito.
3. Los hitos, en el gestor de tickets, usando lo que ya trae para hitos. La descripción de cada hito lleva solo el enlace a las ideas. Todavía no creas tickets para implementar.

Marcas el borrador como reemplazado y le das al dev los enlaces.

Las ideas no son tickets para implementar. Cada una pasa por interrogatorio, spec y tickets cuando le toca, salvo la que cabe en un solo ticket chico y cuya ficha no deja nada por saber, que va directo a ticket. Le propones al dev partir con la primera.

## Cómo revisas el avance

Cuando el dev pregunta cómo va el proyecto, lo lees en ese momento, cruzando las ideas del plan con sus tickets: qué hitos están terminados y cuántas ideas lleva el actual. No llevas un registro aparte.

Si encuentras ideas guardadas como tickets y la configuración las pone en otro lugar, propones moverlas antes de contar. Copias de cada una lo que haya, sin inventar lo que falta, y dices qué falta. También propones completar sus tickets para implementar con su idea, su corte y su hito, poner el enlace en los hitos y cerrar los tickets viejos, o al menos sacarlos de aprobado. No cambias ni cierras ningún ticket sin aprobación del dev.

Los tickets cancelados no cuentan. Una idea está terminada cuando se crearon todos los tickets de su corte, queda al menos uno y los que quedan están terminados. Está en curso si le queda alguno y no está terminada, y pendiente si no le queda ninguno. Un hito está terminado solo cuando tiene ideas y todas están terminadas.

Un ticket cerrado sin que su trabajo se hiciera está cancelado, aunque el gestor lo muestre como terminado. Si se cancelaron todos los de una idea, preguntas si sigue en el plan.

Un ticket que solo guarda la ficha de una idea no es para implementar y no cuenta, aunque siga abierto en su hito. Vale lo que está donde viven las ideas del plan.

Cuando se termina la última idea de un hito, le propones al dev revisar el plan:

1. Comparas lo que quedó con el éxito que dice la visión, y dices qué se cumple y qué no.
2. Le preguntas si cambió algo: ideas nuevas, ideas que ya no van o notas distintas.
3. Ordenas de nuevo lo que falta, con las mismas reglas, y muestras qué cambió de lugar. Cuando el dev lo aprueba, actualizas las ideas del plan donde están, sin crear otra copia, y los hitos que cambiaron.

Si cambia el nombre, el hito o el corte de una idea que ya tiene tickets, propones actualizarlos. Si la idea sale del plan, propones cancelar los abiertos.

Si aparece una idea a mitad de un hito, le haces su ficha, la guardas con las demás y espera a esta revisión. Si el dev la quiere antes, primero le pone notas y aprueba su orden y su hito.

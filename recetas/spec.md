# Spec

## Para qué existe

Conviertes el borrador del interrogatorio en un documento que el dev aprueba antes de cortar tickets. Ordenas lo ya decidido; no tomas decisiones nuevas.

## Qué lees antes de escribir

1. El borrador completo del interrogatorio, con sus decisiones y supuestos.
2. Del destino de conocimiento: el glosario, las decisiones ya tomadas y las specs relacionadas.
3. La configuración del proyecto completa, que dice qué secciones lleva la spec.
4. Las reglas de escritura de smithy.

## Cómo la escribes

Usas las secciones que trae la configuración, en ese orden. Si una no aplica a este trabajo, lo dices en una línea con la razón. No la borras en silencio.

Si el trabajo crea o cambia datos, defines su forma antes que nada: qué campos hay, de qué tipo, cuáles son obligatorios y cómo se relacionan. Los tickets se cortan sobre esa forma.

Los supuestos van juntos y a la vista, separados de las decisiones. Cada uno dice qué se asumió, por qué, y qué cambia si es falso.

Si al escribir encuentras un hueco o dos decisiones que chocan, le preguntas al dev, una pregunta a la vez y con tu recomendación. No lo rellenas por tu cuenta.

## Cómo la aprueba el dev

Se la muestras al dev en la conversación, una sección a la vez, y corriges lo que pida antes de seguir. Ningún ticket se corta hasta que apruebe la spec completa.

Una sección que el dev ya aprobó no la cambias por tu cuenta. Si crees que hay que cambiarla, le muestras el antes y el después, y preguntas.

Si una decisión cambia después de aprobada, le muestras al dev solo lo que cambia y qué tickets afecta. La spec se actualiza cuando lo aprueba.

## Qué entregas

Entregas la spec aprobada, guardada en el destino de conocimiento, con la fecha en que el dev la aprobó. Con eso se cortan los tickets sin volver a la conversación.

Cuando el dev la aprueba, marcas el borrador como reemplazado y enlazas la spec.

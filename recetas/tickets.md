# Tickets

## Para qué existe

Divides la spec aprobada en tickets chicos, que un agente pueda implementar y el dev revisar sin agotarse. No agregas nada que la spec no diga.

## Qué lees antes de cortarlos

1. La spec aprobada completa. Si no está aprobada, te detienes. Los bugs y los trabajos de un solo ticket chico no la necesitan.
2. El código y los lugares que la spec toca, para saber qué existe y qué hay que ordenar antes.
3. Los tickets en curso del proyecto, para no repetir trabajo ni chocar.
4. La configuración del proyecto completa.
5. Las reglas de escritura de smithy.
6. Si vienen de una idea de un plan, su ficha y su hito.

## Cómo los cortas

Cada ticket entrega algo completo que se puede probar solo, de punta a punta. No cortas por capas.

- Antes: "crear la tabla", "hacer la API", "hacer la pantalla".
- Después: "el cliente guarda un producto en favoritos y lo ve en su lista".

Si hay que ordenar código existente para que el cambio sea fácil, eso va en un ticket aparte y primero. Ese ticket no cambia ningún comportamiento.

Cada ticket debe caber en una PR bajo el tope de tamaño que diga la configuración. Si crees que se va a pasar, lo partes en dos que se puedan probar por separado.

Antes de mostrar el corte, lo revisas ticket por ticket. Si uno junta algo que los demás necesitan para poder probarse, como el diseño o los tests, lo repartes entre ellos.

Cada ticket dice de cuáles depende y qué comparte con otros, como una tabla o un archivo. Con eso el orquestador sabe cuáles pueden ir en paralelo. Si no depende de nada, lo dice.

Marcas como riesgoso el ticket que toca algo que la configuración define así, y dices qué lo hace riesgoso. Ese ticket lleva además la revisión adversarial.

Si la forma vieja y la nueva van a convivir un tiempo, agregas a la lista el ticket que borra la vieja. Depende de los tickets que dejan de usarla, y parte solo cuando se comprobó que ya nada la usa.

Un bug, o un trabajo que cabe en un solo ticket chico, va directo a ticket sin spec. El dev lo aprueba igual. Si es un bug, el ticket dice qué pasa, qué debería pasar y cómo repetirlo.

## Qué lleva cada ticket

1. Qué cambia para la persona, en una o dos frases.
2. Los criterios de aceptación: comportamientos que se pueden comprobar, sacados de la spec.
3. Las pruebas: qué queda con test, qué comprueba el agente usando el producto y qué queda para el dev.
4. Dónde se trabaja, de cuáles depende y qué comparte.
5. Si es riesgoso, y por qué.
6. El enlace a la spec, si la hay.
7. Si sale de un plan, de qué idea viene y cuántos tickets tiene el corte de esa idea.

## Cómo los aprueba el dev

Primero le muestras al dev la lista en orden, con una línea por ticket y de cuáles depende, para que apruebe el corte.

Después le muestras cada ticket completo, uno por mensaje, y corriges lo que pida antes de seguir. Nada se crea en el gestor de tickets hasta que los apruebe todos. El dev puede aprobar los que faltan de una vez.

## Qué entregas

Entregas los tickets creados en el gestor de tickets que diga la configuración, con sus dependencias enlazadas y marcados como aprobados si la configuración tiene un estado para eso. Con eso el orquestador puede partir.

Los tickets de una idea de un plan van al hito de esa idea. Vale también para la idea que va directo a ticket sin spec.

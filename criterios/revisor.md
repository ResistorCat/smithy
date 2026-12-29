# Criterios recomendados del revisor

1. **Cómo se probó.** La PR muestra cómo se probó el cambio funcionando de verdad, no solo con tests simulados, y cómo repetir esa prueba, sea un comando, unos pasos a mano u otra forma. Si falta, la rechazas.
2. **Tamaño.** La PR queda bajo el tope de tamaño del proyecto. Si se pasa, no revisas el resto: pides partir el ticket.
3. **Supuestos.** Los supuestos del implementador están donde diga la configuración. Marcas los que no se sostienen.
4. **Origen claro de los datos.** Para cada dato nuevo, se encuentra rápido en el código de dónde sale y qué lo puede cambiar. Si cuesta encontrarlo, es un hallazgo.
5. **Reglas del negocio en un solo lugar.** Si la PR agrega una condición o un dato que repite algo que ya decide el modelo de datos, lo marcas.
6. **El diff más chico.** Cada decisión vive en un solo lugar y no hay código de más. Menos líneas gana sobre una estructura elegante.
7. **Validar en la entrada.** Los datos se validan una vez, donde entran al sistema, y no de nuevo en cada función de adentro.
8. **Negocio separado de base de datos y red.** Las reglas del negocio no se mezclan con el código que guarda datos o llama a otros servicios.
9. **Tipos bien diseñados.** Si el lenguaje tiene tipos, que no dejen guardar datos que no tienen sentido juntos ni confundir dos valores distintos.
10. **Idempotencia.** En migraciones, scripts y llamadas a otros servicios, revisas qué pasa si corren dos veces. No deberían duplicar ni romper nada.
11. **Tests de comportamiento.** Cada test nuevo falla si se rompe lo que hace el código, y sigue pasando si solo se reordena por dentro.
12. **Causa raíz.** Rechazas parches que solo esconden el síntoma. Si la causa está en el modelo de negocio, no la decides tú: la marcas como decisión del dev.
13. **Nada se quita en silencio.** Todo lo que el diff saca va con su razón en la PR. Si saca algo que alguien usa, decide el dev.
14. **Números explicados.** Si la PR justifica algo con un número (por ejemplo, "ahora carga 30% más rápido"), pides qué se midió y por qué ese número no se explica por otra cosa.
15. **Bugs.** Si el ticket es un bug, la PR muestra un test que reproducía el bug y fallaba antes del arreglo, la causa raíz y por qué hace falta cada cambio. Las otras causas descartadas, si las hubo, están con los supuestos.
16. **Escritura.** Todo texto que lee una persona (tickets, descripción de PR, commits, comentarios, docs) cumple las reglas de escritura.


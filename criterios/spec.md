# Secciones recomendadas de la spec

1. **Problema y solución.** Qué le cuesta hoy a quién, cómo queda resuelto y cómo se sabrá que funcionó. Cabe en un párrafo cada uno, sin detalles técnicos.
2. **Historias de usuario.** Qué puede hacer cada persona y para qué, numeradas. Cada una se puede comprobar usando el producto, incluidos los casos de falla.
3. **Forma de los datos.** Los campos nuevos o que cambian, con un ejemplo inventado de un registro. Si ya hay datos guardados, qué pasa con ellos.
4. **Decisiones de implementación.** Qué partes se tocan, qué se eligió y por qué, y qué se descartó. Sin código, salvo que explique una decisión mejor que las palabras.
5. **Pruebas.** Tres listas:
   - Qué queda con test, y en qué puntos del sistema.
   - Qué comprueba el agente usando el producto, como abrir la pantalla y completar el flujo, y qué evidencia deja.
   - Qué comprueba solo el dev, porque pide su criterio o un acceso que el agente no tiene.
6. **Supuestos.** Lo que se asumió sin que el dev lo decidiera. Los más riesgosos van primero: los que obligarían a rehacer más si resultan falsos.
7. **Fuera de alcance.** Lo que alguien podría esperar de este trabajo y no se va a hacer, cada cosa con su razón. Si algo queda para después, lo dice.

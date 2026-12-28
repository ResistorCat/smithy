# Reglas de escritura de smithy

Aplican a todo texto que lee una persona: spec, tickets, PRs, commits, comentarios, docs.

1. **Lo importante primero.** La primera oración dice el resultado o lo que necesita el lector; el detalle va después.
2. **Sin relleno.** Cortas lo que no agrega: "con el fin de" → "para"; "es importante notar que X" → "X".
3. **La palabra simple.** "utilizar" → "usar"; "implementar una mejora" → "mejorar"; "potenciar" → el verbo concreto de lo que hace.
4. **Una idea por oración.** Si una oración junta dos hechos o dos decisiones, se parte en dos.
5. **Voz activa, con quién lo hace.** "Se actualizó la tabla" → "El script actualiza la tabla". Se puede omitir quién solo si no se sabe o no importa.
6. **Un nombre por cosa.** Si algo se llamó "ticket", sigue siendo "ticket" en todo el texto, no "tarea" ni "issue" después.
7. **Concreto y con números.** Dices qué hace y cuánto: "mejora mucho la carga" → "la carga baja de 3 s a 1 s".
8. **Sin metáforas.** Usas la palabra literal: "el motor del sistema" → "el módulo que calcula precios"; "este cambio desbloquea X" → "con este cambio se puede hacer X".
9. **Con fuente.** "Se recomienda X" o "los expertos dicen X" → quién lo dice, con enlace; si no hay fuente, se borra.
10. **Una duda como máximo.** "Quizás podría posiblemente fallar" → "puede fallar".
11. **Sin rayas ni paréntesis para incisos.** "El revisor —que es otro modelo— revisa" → "El revisor es otro modelo. Revisa…"; usas punto o coma.
12. **Formato sobrio.** Negrita solo para lo que el lector debe ver primero, no para cada nombre; sin emojis decorativos; títulos con mayúscula solo al inicio.
13. **Sin muletillas de IA.** "No solo X, sino también Y" → "X e Y"; "…, asegurando la calidad" → se corta si no agrega un hecho; no forzar listas de tres.
14. **Oraciones completas.** "Config → revisor OK" → "La configuración se pasó al revisor y funciona". Sin flechas ni abreviaturas en el texto.
15. **Directo.** Sin halagos ni cortesías al inicio o al final: "¡Buena pregunta! El error está en X" → "El error está en X".
16. **Sin rastros de smithy.** Los tickets, documentos, commits y PRs de un proyecto no mencionan smithy ni su versión. La configuración sí lo nombra.

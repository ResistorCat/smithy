# smithy

Un flujo de trabajo para construir software con agentes. Te interroga sobre una idea, escribe la spec y los tickets, los implementa y los revisa, y te deja una PR para tu QA. El merge siempre es tuyo.

## Cómo empezar

Pégale esto a tu agente, dentro de tu proyecto:

> Instala y configura smithy en este proyecto: https://github.com/ResistorCat/smithy

Él se encarga del resto y te pregunta solo lo que no puede averiguar.

### Si eres el agente

1. Instala la skill `skills/smithy` con el medio que tenga tu herramienta. Si el último paso solo lo puede dar el dev, déjale todo listo y dile cuál es.
2. Abre `recetas/setup.md` y síguela.

## Qué hay aquí

- `skills/`: la entrada, lo único que instalas.
- `recetas/`: setup, planificación, interrogatorio, spec y tickets.
- `roles/`: orquestador, implementador y revisor.
- `criterios/`: listas recomendadas que cada proyecto puede ajustar.
- `reglas/`: cómo se escribe todo lo que lee una persona.
- `CHANGELOG.md`: qué cambia en cada versión.

## Créditos

smithy toma ideas de dos proyectos con licencia MIT.

- [pstack](https://github.com/cursor/plugins/tree/main/pstack), de Lauren Tan: smithy toma ideas de su flujo de revisión, y las reglas de escritura adaptan reglas de su skill unslop.
- [skills](https://github.com/mattpocock/skills), de Matt Pocock: smithy toma ideas de cómo escribir instrucciones para agentes y otras ideas de flujo.

### Licencia de pstack

```
MIT License

Copyright (c) 2026 Lauren Tan

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

### Licencia de skills

```
MIT License

Copyright (c) 2026 Matt Pocock

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

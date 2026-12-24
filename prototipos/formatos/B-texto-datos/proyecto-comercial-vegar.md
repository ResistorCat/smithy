---
formato: smithy-proyecto
version_formato: 0
proyecto: Comercial Vegar

# Valores con "POR_LLENAR" o con "# ejemplo a confirmar" no están decididos todavía.

smithy: latest
tipo: personal

repos:
  - nombre: ResistorCat/vegar.cl
    apps: [apps/panel, apps/catalog, apps/mcp]
    herramientas: [pnpm, turborepo]
  - nombre: ResistorCat/workspace

gestor_de_tickets:
  herramienta: linear
  equipo: DEV
  proyecto: "[Business] Comercial Vegar"

destino_de_conocimiento: POR_LLENAR   # obligatorio, sin valor por defecto

modelos:
  orquestador: claude-code
  implementador: antigravity
  implementador_fundacional: claude-code
  revisor: claude-code
  revisor_si_implemento_claude: antigravity   # ejemplo a confirmar
  segunda_opinion: antigravity                # ejemplo a confirmar

tope_pr:
  lineas_cambiadas: 400                       # ejemplo a confirmar
  excluye: [generados, lockfiles]             # ejemplo a confirmar

rubrica:                                      # ejemplo a confirmar
  escala: [1, 2, 3]
  impacto:
    1: mejora algo interno que el negocio no nota
    2: ahorra trabajo manual repetido o quita un error que hoy se corrige a mano
    3: desbloquea ventas o algo que hoy no se puede hacer
  esfuerzo:
    1: cabe en un ticket
    2: necesita varios tickets, sin cambiar la forma de los datos
    3: cambia la forma de los datos o toca más de una app

recetas:
  script_para_cambios_mecanicos: true
  tests_de_comportamiento_herramienta: POR_LLENAR

archivos_de_reglas:
  fuente: AGENTS.md
  claude_md: false

pr:
  idioma_cuerpo: es
  idioma_codigo: en
  merge: nunca
  qa_manual_del_dev: obligatorio

stack:
  ui: [reui, base-ui]
  ui_prohibido: [radix]
  i18n: next-intl
---

# Proyecto: Comercial Vegar

## Tipo de proyecto

Proyecto personal de negocio. Se trabaja con Claude, Antigravity y Linear.

## Repos

Cada ticket dice en cuál de los repos de `repos` se trabaja. workspace es un repo compartido con otros proyectos.

## Gestor de tickets

Ahí viven los tickets y el plan del proyecto (hitos y prioridades).

## Destino de conocimiento

Aquí va dónde viven el glosario, los ADRs y las specs de este proyecto. Smithy no parte sin este valor.

## Modelos por rol

El revisor es de otro proveedor que el implementador, como pide un proyecto personal. Lo fundacional lo implementa Claude; en ese caso revisa el modelo de `revisor_si_implemento_claude`.

## Tamaño de PR

Los tickets se cortan para quedar bajo `tope_pr`. Si al implementar la PR lo pasa, el implementador se detiene y propone partir el ticket.

## Rúbrica de priorización

Al poner cada nota de impacto o esfuerzo se nombra la regla de `rubrica` que cumple.

## Recetas

Se usan las recetas de smithy sin cambios. `script_para_cambios_mecanicos` activa la regla de escribir un script chico para cambios repetitivos o mecánicos, por ser proyecto personal.

## Archivos de reglas

AGENTS.md es la única fuente de reglas, escrita sin depender de un agente.

## Pull requests

Ninguna PR se mergea sin el QA manual del dev. Smithy nunca hace merge.

## Reglas de código

El revisor las aplica como criterios propios del proyecto, además de los fijos.

- `types.ts`, `constants.ts` y `helpers.ts` van como archivos hermanos del módulo que los usa.
- Cada componente vive en su carpeta, con un `index.tsx`.
- Sin lógica dentro del `return` de un componente.
- Los tests van en `tests/`, junto a `src/`, con sus fixtures como archivos hermanos.
- Sin comentarios ni docstrings.
- Las constantes van en MAYÚSCULAS.
- Sin strings hardcodeados.
- Sin código placeholder.

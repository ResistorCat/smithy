# Prototipo: formato de configuración y de roles

La spec de smithy deja abierto el formato de la configuración de un proyecto y el formato de los roles. Este prototipo compara dos formas con el mismo contenido.

- **A, texto libre** (`A-texto-libre/`): Markdown con secciones y reglas en prosa, como una SKILL.md.
- **B, texto + datos** (`B-texto-datos/`): el mismo Markdown, con un bloque YAML arriba para los valores fijos. La prosa no repite esos valores: los nombra.

Cada forma tiene dos archivos:

- `rol-revisor.md`: el rol revisor.
- `proyecto-comercial-vegar.md`: la configuración de un proyecto real.

El contenido es el mismo en A y en B. Los valores marcados como ejemplo a confirmar o por llenar no están decididos.

## Cómo se mide (pendiente)

1. Un agente revisa la misma PR real con cada forma. Gana la que aplica más reglas y criterios sin saltarse ninguno.
2. El dev cambia el mismo valor (el tope de tamaño de PR) en las dos formas y dice cuál le costó menos.

Este prototipo no se mergea.

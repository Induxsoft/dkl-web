# websencia.dkl (2.0)

Renderizador DKL de vistas Websencia (`.jsnwm`). Desde dkl-web 1.0.4 es el renderizador nuevo de Websencia 2, con el
mismo nombre de archivo y la misma interfaz pública que el 1.x: quien hace `#include "websencia.dkl"` (CRUD-L con
`crudl/websencia.dk`, páginas con `websencia.renderView`) no cambia.

Contrato completo: `websencia/ESPEC.md` §9 en `Induxsoft-AI-Code/medida` (privado), con sus pruebas en
`websencia/dkl/pruebas/` (`comparar.py` contra el render de JavaScript, `inyeccion.py` con los casos de inyección y
de compatibilidad 1.x).

## Diferencias con 1.x
- Cada marca `#<expr>` se evalúa una vez y su valor **se escapa**; `#<!expr>` deja HTML crudo. Un dato que contiene
  `#<…>`, `<script>` o comillas sale como texto.
- `styles` y `jscode` de la vista se escriben tal cual (no se evalúan).
- Atributos declarables: `data-ws-bool-<atributo>`, `data-ws-if-<atributo>`, `data-ws-class-<clase>`.
- El texto suelto sale en su lugar, `to.json` de los datos funciona después de `@foreach`, y una marca puede llevar
  `>` y `:` (`#<expr:formato>`).

## Interfaz
| Función | Qué hace |
|---|---|
| `websencia.load(archivo)` / `websencia.view(&doc, nombre)` | Documento `.jsnwm` y una de sus vistas |
| `websencia.html(&datos, &vista)` | HTML de la vista (cadena) |
| `websencia.deps(&doc, carpeta)` / `websencia.deps_html(&doc, carpeta)` | Dependencias `.dep` de una carpeta y URL ad hoc |
| `websencia.body_attrs(&datos, &vista)` | Atributos de `<body>` (`bodyAttributes`) |
| `websencia.page(&datos, &doc, &vista)` (1.0.5) | Documento HTML completo: `<head>` con charset, viewport, `template.title` y las dependencias; `<body>` con la vista |
| `websencia.loadViewModels(archivo)` (1.x) | Igual que `websencia.load` |
| `websencia.renderView(&datos, &vista)` (1.x) | Escribe la vista en el nodo abierto, dentro de `<websencia-view style="display:contents">` |
| `@foreach`, `@if`, `downloadImages` (1.x) | Se conservan; `@no_styles` y `@no_script` se respetan |

Globales: `@websencia_on_error` (`"raise"` o `"empty"`), `@websencia_error`, `@websencia_no_styles`,
`@websencia_no_script`, `@websencia_version`.

## Sitios independientes (dkl-web 1.0.5)
Fuera del webshell de V12 nadie envuelve la vista en una página. Desde 1.0.5:
- `crudl/websencia.dk` entrega la **página completa** (`websencia.page`) cuando el sitio **no** tiene
  `_protected/render.dk`; si lo tiene (V12: el webshell envuelve toda respuesta HTML), sigue entregando el fragmento.
- Las dependencias `.dep` se buscan en `<raíz web>/_protected/websencia.deps/` y, si no existe, en `websencia.deps/` de
  la raíz de Devkron (la instala dkl-web: `bootstrap5`, `html5`, `induxsoft-webcomponents`). Las URL ad hoc
  (`/assets/css/sitio.css`) se escriben tal cual.
- `crudl/view.dk` usa `crudl/websencia.dk` de la raíz si la carpeta de la entidad no trae su `websencia.dk` de una línea.
- `crudl/entity.dk`: un detalle de `@childs` que llega como **texto JSON** en un campo de formulario (`edit-table`
  `name="<miembro>" data-form-format="json"`) se convierte en lista antes de guardar; `blank` trae cada detalle como
  lista vacía (la vista pinta `data="[]"`, no `null`).
- Una página que no es CRUD-L (p. ej. entrar) pinta su vista con
  `websencia.page(datos, websencia.load("x.jsnwm"), websencia.view(doc, "vista"))` en `response/text`.
- En CRUD-L de dkl-web la lista llega en `output` (arreglo: `@foreach(@('&output'))`), no en `output/items` como en
  el enlace de `element` de V12.
- 1.0.6: el `<style>` de la vista va en `<head>` de la página completa; la vista de error de CRUD-L sale como página
  completa en un sitio sin `render.dk`; «Elemento no encontrado» ya no repite los parámetros de la petición.

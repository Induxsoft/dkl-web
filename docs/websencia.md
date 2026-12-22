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
- **Dentro de `<script>` (1.0.8):** el valor queda bien dentro de una cadena JS con comilla simple, doble o invertida
  (`var n='#<@('$nombre')>';` con «O'Brien»): la barra invertida, las comillas, `$`, `<` y los saltos de línea pasan a
  `\uXXXX`. Un objeto o arreglo JSON válido (`var d=#<to.json(@('&datos'))>;`) conserva sus comillas dobles y solo
  escapa la comilla simple e invertida, `$` y `<`; por eso un dato JSON dentro de una cadena con comilla **doble** puede
  cerrarla: póngalo sin comillas o con comilla simple. Hasta 1.0.7 solo se cambiaba `<`, y una comilla en el dato
  cerraba la cadena (se podía ejecutar código). El mismo escape se aplica a un valor dentro de `<style>` (CSS no
  entiende `\uXXXX`: una comilla del dato ya no cierra la cadena CSS, pero se ve como texto). Las URL `javascript:` en
  atributos siguen sin filtrarse.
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
| `websencia.page(&datos, &doc, &vista)` (1.0.5) | Documento HTML completo: `<head>` con charset, viewport, `template.title`, las `<meta>` de `properties` y el favicon (1.0.7), las dependencias, `view.head` (1.0.7) y el `<style>` de la vista; `<body>` con la vista |
| `websencia.meta_html(&vista)` (1.0.7) | `<meta>` de `properties` y `<link rel="icon">` de `properties.favicon` |
| `websencia.head_html(&datos, &vista)` (1.0.7) | Elementos extra de `<head>` de la vista (`view.head`) |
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

## El `<head>` de la página completa (dkl-web 1.0.7)
`websencia.page` escribe, en este orden:

1. `<meta charset="utf-8">`, el viewport y `<title>` (`template.title`), como antes.
2. **`<meta>` de `properties` de la vista** (`websencia.meta_html`), solo las que tienen valor, escapadas y sin evaluar
   marcas (como el título):
   - `description` y `keywords` (las guarda `fromHTML` de Websencia al importar una página) → `<meta name="…" content="…">`;
   - `fb_url`, `fb_type`, `fb_title`, `fb_description`, `fb_image` (hoja de propiedades de las plantillas de Websencia 1)
     → `<meta property="og:url|og:type|og:title|og:description|og:image" …>`;
   - `tw_card`, `tw_domain`, `tw_url`, `tw_title`, `tw_description`, `tw_image` → `<meta name="twitter:…" …>`;
   - `favicon` (URL) → `<link rel="icon" href="…">`.
3. Las dependencias (`.dep` y URL ad hoc), como antes.
4. **`view.head`** (`websencia.head_html`): lista de elementos extra, en su orden, con la forma de un componente sin
   hijos:
   ```json
   "head": [
     {"tagName": "link", "attributes": {"rel": "preconnect", "href": "https://fonts.gstatic.com", "crossorigin": ""}},
     {"tagName": "link", "attributes": {"rel": "stylesheet", "href": "https://cdn…/bootstrap.min.css", "integrity": "sha384-…", "crossorigin": "anonymous"}},
     {"tagName": "meta", "attributes": {"property": "og:image", "content": "https://…/og.png"}},
     {"tagName": "script", "attributes": {"src": "js/app.js", "defer": ""}}
   ]
   ```
   Solo `meta`, `link` y `script` (otra etiqueta se omite); los atributos se escriben como los de `bodyAttributes`
   (nombre válido, valor escapado y marcas `#<…>` evaluadas una vez con los datos de la vista); un atributo booleano va
   con valor vacío (`defer=""`, equivalente a `defer`); un `script` sale vacío (`<script src="…" defer=""></script>`): el
   JS en línea sigue yendo en `jscode`.
5. El `<style>` de la vista.

Una vista sin `properties` con valor ni `view.head` produce exactamente lo mismo que con 1.0.6 (comprobado byte a byte
con 101 vistas del laboratorio). El renderizador de JavaScript de Websencia (diseñador, vista previa, Exportar HTML) todavía
no escribe `view.head` ni el favicon; los conserva al guardar el documento (copia los miembros que no conoce).

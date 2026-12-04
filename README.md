# UBS · DESIGN.md

Sistema de diseño de **United Barcode Systems** en un único archivo, [`DESIGN.md`](DESIGN.md), pensado para que **cualquier IA** (Claude, ChatGPT, Copilot, Cursor, Stitch, v0, Lovable…) genere páginas, apps, documentos, presentaciones, emails y piezas gráficas con la misma imagen de marca.

Basado en el **Manual de Identidad Corporativa 2026** de Marketing.

## Contenido

| Ruta | Qué es |
|---|---|
| [`DESIGN.md`](DESIGN.md) | El sistema de diseño: tokens (front matter YAML) + reglas en Markdown |
| [`assets/logos/`](assets/logos/) | Logotipos y claim en SVG + PNG transparente (extraídos del PDF del brand book) |
| [`preview.html`](preview.html) | Vista previa visual de colores, tipografía, logos y componentes |

## Cómo usarlo en tu proyecto

1. Copia `DESIGN.md` (y la carpeta `assets/logos/` si vas a necesitar el logo) a la raíz de tu repo.
2. Dile a tu agente que lo siga. Por ejemplo, en `CLAUDE.md` o `AGENTS.md`:

   ```md
   ## Diseño
   Todo lo visual (UI, documentos, slides, emails) debe seguir `DESIGN.md`.
   Usa los logos de `assets/logos/`, nunca los recrees con texto.
   ```

3. En herramientas sin repo (ChatGPT, Claude.ai, Stitch…), adjunta `DESIGN.md` o pega su contenido al inicio de la conversación.

## Versionado y cambios

- Versión actual: **v1.0.0** (campo `version` del front matter).
- Cambios vía Pull Request. Si cambia un color, una fuente o una regla del logo, sube la versión **minor**; si es una corrección de texto, la **patch**.
- Las reglas marcadas como *derived* en `DESIGN.md` son propuestas para producto digital que no están en el brand book. Marketing puede validarlas o ajustarlas.

## Pendiente para próximas versiones

- [ ] Ficheros maestros oficiales del logo (todas las variantes de idioma, escala de grises, B/N, imagotipo solo).
- [ ] Logos de producto (TJX, APLINK, LCX, LRX, MRX, HRX, RCX, UVLED, APL, LabMan, Designer, Label Library).
- [ ] Licencia web de Univers Pro (archivos `woff2`) o confirmación de usar Arial en web.
- [ ] Colores identificativos de cada gama de producto (triángulo de redes sociales).
- [ ] Plantillas base (slides, Word, newsletter).

## Erratas detectadas en el brand book 2026

- El gris 20% indica `# FE6B00` (es el naranja); por su RGB 218/218/218 el correcto es **`#DADADA`**.
- El naranja se especifica como `#FE6B00`, pero en el PDF se renderiza como `#FF6C00`.
- Las páginas de logos de producto repiten numeración (33 y 47).

Dudas de marca: **marketing@ubscode.com**

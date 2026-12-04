# Instructions for agents editing this repo

This repo holds the UBS (United Barcode Systems) design system. `DESIGN.md` is the product: other teams copy it into their projects.

- Source of truth: *Manual de Identidad Corporativa 2026* (Marketing). Do not change brand values (colours, typefaces, logo rules) unless the user or a new brand book says so.
- Keep the YAML front matter and the Markdown body of `DESIGN.md` in sync. If you change a token, update every table, snippet (CSS/Tailwind) and `preview.html` that repeats it.
- Mark anything that is not in the brand book as *derived*.
- Bump `version` in the front matter: minor for rule, token or asset changes; patch for wording fixes. Also update `updated`.
- Logos in `assets/logos/` are vector extractions from the brand-book PDF. Never hand-edit their paths. Replace them only with official files from Marketing.
- Write `DESIGN.md` in English, since it is used by every subsidiary. Write `README.md` in Spanish.

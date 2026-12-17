# Estructura / Structure

The national law of Paraguay, by kind: the Constitution, the codes and the Leyes, each a Ley of the Congreso as the
Biblioteca y Archivo Central del Congreso Nacional (BACN) publishes it.

## Top-level folders

- `constitucion/`: the Constitution of 1992 with its amendment, one file per article (`constitucion/art-120.md`).
- `codigos/`: the eight codes, each consolidated, one folder each, one file per article, one commit per version:
  `codigos/codigo-civil/` (Ley N° 1183/1985), `codigos/codigo-penal/`, `codigos/codigo-procesal-civil/`,
  `codigos/codigo-procesal-penal/`, `codigos/codigo-aduanero/`, `codigos/codigo-electoral/`,
  `codigos/codigo-ninez-adolescencia/`, `codigos/codigo-sanitario/`.
- `leyes/`: the Leyes, in two forms:
  - consolidated, one folder each named after the law, one file per article, one commit per version (84):
    `leyes/ley-defensa-consumidor/`, `leyes/ley-cooperativas/`, `leyes/estatuto-agrario/` (Ley N° 1863/2002);
  - every other Ley as enacted, in `leyes/<año>/<número>-<objeto>/texto.md` (year of promulgation, four-digit
    number, short title; at most 1,000 folders per year): `texto.md` is the text exactly as the BACN publishes it,
    one commit per law, dated 12:00 America/Asuncion on the day it came into force; the commit trailers give
    `In-force`, `In-force-basis`, `Promulgated`, `Published` and `Source`. Laws with no readable in-force day are not
    committed (see the held list kept with the build scripts).
- `data/`: the tables the tools and global-law read: `versions.json` (every consolidated act and the day each version
  took effect), `laws.csv`, `commits.csv`, `paths.json` (each act id and its folder), `repo.json`, and the README
  charts.
- `tools/`: the build, append, check and reading scripts (`on.py` and `en_vigor_el.py` read an act on a given day).
- `vulnerabilities/` and `visualisations/`: each holds only a README so far.

`data/paths.json` maps every consolidated act's id (the folder's own name, which `tools/on.py` and
`data/versions.json` use) to its folder: `codigo-civil` -> `codigos/codigo-civil`.

## Inside a consolidated act's folder

- `README.md`: the act's provisions and when each changed; `indice.md`, where the act has one, its headings.
- `art-001.md`, `art-0036.md`, `art-266-bis.md`, ...: one file per article, numbered as the act numbers them.
- `sancion.md` and similar files: the closing formula, where the act has one.

## The move of 2026-12-17

Until 2026-12-17 the consolidated acts were at the top of the repository (`codigo-civil/`, `ley-*/`,
`estatuto-agrario/`). The commit `Layout: codes in codigos/, consolidated Leyes in leyes/` moved them, file for file,
with no change to any text, and added `data/paths.json`; commits before it, and the other branches, hold the old paths.
`git log --follow codigos/codigo-civil/art-0036.md` follows a file across the move, and `tools/on.py` takes an act id
and reads either layout: `python tools/en_vigor_el.py 2011-10-17 constitucion 120`.

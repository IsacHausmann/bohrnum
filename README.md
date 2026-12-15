# funnum

**Scientific and decorative page numbering for LaTeX**

funnum replaces ordinary page numbers with compact scientific illustrations.
The implemented styles are:

- **Bohr:** an atom-inspired illustration with electron shells and electrons.
- **DNA:** a circular double helix with document-progress rendering, color
  themes, optional shading, a background helix, and drawing caches.

A titration flask and spiral galaxy are planned but not yet implemented.

## Quick start

```latex
\documentclass{article}
\usepackage[style=dna,auto=true,theme=classic,shadow=true]{funnum}
\begin{document}
Hello world!
\newpage
Second page.
\end{document}
```

For Bohr numbering, use `\usepackage[style=bohr,auto=true]{funnum}`.
Alternatively, load the package without `auto=true` and call `\Funnum`
in the document. Compile at least twice for DNA progress to resolve the
final page number.

## Installation

Keep the following files together in a directory searched by TeX:

- `funnum.sty`
- `funnum-keys.sty`
- `funnum-registers.sty`
- `funnum-atom.sty`
- `funnum-dna.sty`

Load only `funnum`; the other `.sty` files are internal modules.
Dependencies: LaTeX2e, TikZ/PGF (including the `calc` library), `calc`,
`xparse`, `everypage-1x`, `lastpage`, `refcount`, and `xcolor`.

## Configuration and commands

Set options when loading the package or with, for example:

```latex
\Funnumsetup{style=dna,theme=modern,shade=true}
```

Common options include `style`, `auto`, `corner`, `xshift`, `yshift`,
`scale`, `font`, and `pages`. Bohr options include `disp name`,
`empty shells`, `electron scale`, `rscale`, `dis`, `offset`, and
shell/electron colors. DNA options include `dna dis`, `lobe number`,
`amplitude`, `in out`, `on off`, `shade`, `shadow`, `full render`,
`rna rendering`, strand and base-pair colors, and the `classic`,
`modern`, `print`, and `shadow` themes.

Public commands: `\Funnum[<keys>]`, `\Funnumsetup{<keys>}` and
`\FunnumPos[<keys>]{<label>}`.

The drawing and cache interfaces are `\FunnumRender`,
`\FunnumRenderBohr`, `\FunnumRenderDNA`, `\FunnumDNA`,
`\FunnumStrand`, `\FunnumRibs`, `\PlaceElectrons`,
`\FunnumCreateShadow`, `\FunnumResetShadow`,
`\FunnumCreateStrandA`, and `\FunnumResetStrandA`.
Additional internal helpers include `\FunnumProgress`, `\AufbauFill`,
`\ApplyAufbauExceptions`, `\ShellAdvance`, `\MoveElectrons`,
`\AufbauList`, and `\PeriodicList`. See the full documentation for
signatures, defaults, and internal interfaces. Cache resets are needed
if drawing settings change after the corresponding cache is created.

## Status and limitations

Only Bohr and DNA are currently implemented. DNA progress uses the
`LastPage` reference unless a positive manual `pages` value is supplied.
Bohr's element lookup and electron model have a limited supported range.
Compatibility has not been tested with every TeX distribution and class.

## Author, license, and contact

Author and maintainer: Isac D. Hausmann.

Copyright (c) 2026 Isac D. Hausmann.

Distributed under the LaTeX Project Public License (LPPL), version 1.3
or later. See https://www.latex-project.org/lppl.txt.

Contact: See the package's CTAN maintainer listing for current contact
information. No email address is supplied in this README.

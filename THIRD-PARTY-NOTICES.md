# Third-Party Notices

KM4SECO is a static website. It bundles no third-party source code, and this
repository contains no copy of any third-party library.

The only third-party component the site uses is the VLibras Widget, which is
loaded at runtime from the official VLibras infrastructure. This document
records its provenance, its licence and the way KM4SECO integrates it.

This file is published for transparency. As explained under
[Licence obligations](#licence-obligations), KM4SECO is not required to
publish it.

Licences for KM4SECO's own work are in `LICENSE` (MIT, for the software) and
`LICENSE-CONTENT` (CC BY 4.0, for the catalogue content).

## VLibras Widget

VLibras is a suite of free and open-source tools that translates digital
content in Brazilian Portuguese into Brazilian Sign Language (Libras),
making websites more accessible to deaf people.

| | |
|---|---|
| Project | VLibras (VLibras Suite) |
| Component used | VLibras Widget, version 7.12.x |
| Official website | <https://www.vlibras.gov.br/> |
| Official organisation on GitHub | <https://github.com/spbgovbr-vlibras> |
| Repository of the component loaded | <https://github.com/spbgovbr-vlibras/vlibras-portal> |
| Licence | GNU Lesser General Public License v3.0 (LGPL-3.0) |
| Integration method | Remote script, loaded from the official infrastructure |
| Entry point | `https://vlibras.gov.br/app/vlibras-plugin.js` |

### Developers

The attribution below follows the wording of the official VLibras page at
the Brazilian Government's Digital Government portal,
<https://www.gov.br/governodigital/pt-br/acessibilidade-e-usuario/vlibras>.

VLibras results from a partnership between the Ministério da Gestão e
Inovação em Serviços Públicos (MGISP), through the Secretaria de Governo
Digital (SGD); the Ministério dos Direitos Humanos e da Cidadania (MDHC),
through the Secretaria Nacional dos Direitos da Pessoa com Deficiência
(SNDPD); and the Universidade Federal da Paraíba (UFPB), through the
Laboratório de Aplicações de Vídeo Digital (LAVID).

The same page states that the solution was conceived through joint work
between the Ministério da Gestão e da Inovação em Serviços Públicos, LAVID
at UFPB, the MDHC, the Rede Nacional de Ensino e Pesquisa (RNP) and the
Câmara dos Deputados.

### Licence verification

The LGPL-3.0 licence was read from the `LICENSE` file of the
`spbgovbr-vlibras/vlibras-portal` repository, at the exact tag that serves
the assets KM4SECO loads, `v7.12.3`. It was not inferred from documentation
or from memory.

The repository carries no `NOTICE`, `THIRD-PARTY` or per-asset licence file,
so LGPL-3.0 is the only licence the project states for the material it
distributes under that tag.

### How KM4SECO integrates it

KM4SECO adds a single script tag to `index.html`, `sobre.html` and
`referencias.html`, following the basic integration described in the
official VLibras Widget 7 manual,
<https://www.vlibras.gov.br/doc/widget/installation/webpageintegration.html>.

```html
<script src="https://vlibras.gov.br/app/vlibras-plugin.js"></script>
```

This has the following consequences.

- No VLibras source code, asset, font or binary is copied into this
  repository, hosted by KM4SECO or served from GitHub Pages.
- No VLibras code is modified, adapted, recompiled or redistributed.
- No VLibras code is linked into, bundled with or statically combined with
  KM4SECO's own code.
- The visitor's browser requests every VLibras resource directly from the
  official VLibras infrastructure at `vlibras.gov.br`, which redirects to
  the project's own public CDN distribution of the repository tag above.
- Translation itself runs on VLibras servers. KM4SECO operates no part of
  the service.

### Components loaded at runtime

These are not all covered by the same terms, so they are listed separately.
Everything in this list is fetched from VLibras infrastructure, not from
KM4SECO.

**Widget scripts.** `vlibras-plugin.js` and `vlibras-plugin-app.js`, from
`vlibras-portal`, under LGPL-3.0 as verified above.

**Sign-language player.** A Unity WebGL build (`unity-loader.js`,
`playerweb.json`, `playerweb.wasm.code.unityweb`,
`playerweb.wasm.framework.unityweb`, `playerweb.data.unityweb`), distributed
inside the same `vlibras-portal` tag and therefore under that repository's
LGPL-3.0 declaration. The loader is build output of the Unity engine and
embeds further third-party code, which carries no visible notice in the
minified files. Any notice obligation arising from the Unity engine or from
code embedded in its build output falls on the party that distributes those
files, which is the VLibras project, not KM4SECO.

**Icons and images.** WebP assets from the same repository, including the
VLibras avatar and the gov.br mark. The gov.br mark is a Brazilian
Government visual identity asset. A trademark or official identity mark is
not granted for reuse by a software licence, and KM4SECO does not reproduce
it; it appears only inside the widget's own interface.

**Fonts.** The Rawline typeface, served from the same repository. The
repository ships the font files without an accompanying licence file, and
the licence could not be confirmed from an official VLibras or gov.br
Design System source. It is therefore deliberately left unstated here
rather than guessed. The point is moot for KM4SECO, which neither hosts nor
redistributes the font files.

**Remote services.** The widget calls VLibras translation and dictionary
endpoints at `traducao2.vlibras.gov.br` and `dicionario2.vlibras.gov.br`.
These are network services. Their source projects are published by the same
organisation under LGPL-3.0, but no code from them is delivered to KM4SECO
or to this repository, and using a service over the network is not
distribution of that service's software.

## Licence obligations

KM4SECO has no obligation under LGPL-3.0 arising from this integration.

The obligations of LGPL-3.0, such as supplying the licence text, giving
notice of the library's use, offering corresponding source and allowing the
library to be replaced, attach to *conveying* the Library or a work combined
with it. Conveying means distributing copies to other parties.

KM4SECO distributes no copy of VLibras. It publishes HTML that names a URL
on the VLibras project's own servers. Each visitor's browser then obtains
the software directly from the copyright holder's infrastructure, under
whatever terms that project offers it. KM4SECO is a user of a hosted
service, not a distributor of the library, and the pages it serves are not
a combined work containing the library.

This document is therefore voluntary. It is published because KM4SECO is an
academic artefact, the result of an undergraduate final project, and
recording the provenance and licence of every external dependency is good
scholarly practice regardless of whether a licence compels it.

Should KM4SECO ever vendor, bundle, modify or self-host any part of VLibras,
this analysis would no longer hold, and the full LGPL-3.0 obligations would
apply to the resulting distribution.

## Disclaimers

VLibras remains the property of its respective copyright holders and is
subject to its own licensing terms. Nothing in this document, in the MIT
licence of KM4SECO's source code or in the CC BY 4.0 licence of its content
extends to VLibras.

KM4SECO is an independent academic project. It is not affiliated with,
sponsored by or endorsed by the VLibras project, the Universidade Federal da
Paraíba or any body of the Brazilian Government.

The official VLibras page states that VLibras does not replace a human
interpreter and advises against using it as a substitute in courses,
classes, seminars, hearings and similar settings. KM4SECO offers it as one
accessibility resource among others, and it does not replace the other
accessibility practices the catalogue follows.

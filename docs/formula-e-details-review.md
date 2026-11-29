# Formula E circuit details audit — 29 November 2026

The bundled catalog and the published editor catalog now contain three timing sectors for nine retained Season 12 layouts. These are not equal-third placeholders. IP1/IP2 positions are matched to the official sporting maps; the eight published distance pairs are retained in `formulaEDetailReview` as physical distances, separately from the display fractions. Stylised outlines are not survey drawings.

| Layout | Lap length | IP1 / IP2 from finish |
|---|---:|---:|
| São Paulo / Anhembi | 2,933 km | 980 / 2,160 m |
| Mexico City 2026 | 2,608 km | 947 / 1,815 m |
| Miami FE | 2,320 km | 895 / 1,720 m |
| Jeddah FE | 3,001 km | 780 / 1,845 m |
| Madrid / Jarama FE | 3,934 km | 1,152 / 2,567 m |
| Berlin / Tempelhof | 2,374 km | 660 / 1,631 m |
| Sanya | 2,520 km | 924 / 1,779 m |
| Shanghai FE | 3,051 km | 1,020 / 2,095 m |
| Tokyo | 2,575 km | IP1/IP2 located on official V3 map; no distance published |

Sources: [official Formula E timing documents](https://results.formulae.fia.com/results), Season 12 → event → Event Information → Circuit Map. Exact public PDF URLs and versions are stored per layout in `tracks.json`. The Jarama [official results booklet](https://www.jarama.org/jarama/wp-content/uploads/2026/04/FORMULA-E_BOOKLET.pdf) independently confirms three timing sectors.

## Length and elevation

- Austin FE: added **3,862 km**, the National Course length matching the official 2027 spectator route. [Published layout analysis](https://e-formula.news/news/formula-e-news/formula-e-news-detail/formula-e-ticket-sales-reveal-austin-circuit-layout-gen4-cars-set-to-race-on-nascar-configuration-17236). Final homologation can still revise this.
- Jarama FE: added **30 m** elevation range. Published by [track-day organiser Motor Extremo](https://motorextremo.es/eventos/ven-a-rodar-con-nosotros-al-circuito-del-jarama/) and [racing driver Luca Viișoreanu](https://lucaviisoreanu.com/round-2-circuito-del-jarama-27-february-1-march-2026/). FE retains the full uphill/downhill course, with an additional local final chicane. This is a published circuit figure, not a new FE-specific survey; some databases instead list 27 m.
- Mexico **2027**, 22 corners: exact length of the modified route remains unavailable. The old 2,608 km FE length and unmodified F1 4,304 km figure are not substituted.
- No current-layout elevation range could be verified for São Paulo, Sanya, Berlin, Tokyo, Jeddah FE, Miami FE, Shanghai FE, Mexico FE or Austin FE. These fields remain absent instead of being guessed.
- Sanya's 12 m claim was rejected because its source specifies the old 2,236 km / 11-turn configuration. ABB's 11 m is city altitude, not lap elevation change.
- Shanghai's official event map and team/event publications agree on 3,051 km; the 3,501 km FIA licence-list entry is not used. Miami's official event map specifies 2,320 km rather than the licence-list 2,323 km.

Monaco, Brands Hatch GP and Zandvoort retain their existing circuit lengths/elevation data. No new duplicate FE layout is created without evidence of a different route. The Season 12 sector maps do not establish final 2027 GEN4 timing-loop positions.

## Validation

Both catalogs pass editor schema checks and the app's actual Swift decoding/routing checks. All nine maps remain closed and free from centerline self-intersections; corner labels, map bounds and orientations are preserved. The original nine source maps were visually compared with the coloured display outlines.

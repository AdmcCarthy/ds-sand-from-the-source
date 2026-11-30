# Sand from the Source

[![Pages](https://github.com/AdmcCarthy/ds-sand-from-the-source/actions/workflows/pages.yml/badge.svg)](https://github.com/AdmcCarthy/ds-sand-from-the-source/actions/workflows/pages.yml)
[![Licence](https://img.shields.io/badge/licence-MIT%20with%20acknowledgement-lightgrey)](LICENSE)

A SubScout data story about where North-east Europe's sand comes from today: the drainage catchments of Norway, Sweden and Finland, Britain and Ireland and the continental lowlands, what bedrock they erode, how much sediment they can deliver, how clean the sand should be, how the four terrains compare, and where the present day stops standing for the basins' past.

Live at https://admccarthy.github.io/ds-sand-from-the-source/ once Pages has deployed.

## The argument

Reservoir sand is somebody's hillside. Around the North Sea there are three kinds: the Norwegian shield with its Caledonian nappes, the Paleozoic and Mesozoic layered rock of Britain and Ireland, and the glacial plains that drain to the southern North Sea and the Baltic. A BQART budget on today's catchments gives Norway and the flat shield the lowest yields and the cleanest sand-to-mud ratio, Britain the highest yield per square kilometre of the four and the most mud, and the lowlands the largest rivers. A quality proxy read from the sources puts Norway and Britain both low, for opposite reasons: the nappes' schist and mafic rock and a cold that delivers fresh feldspar on one side, interbedded sandstone and mudstone with carbonate on the other. Ice, relief, divides and exposure all differed in the past, so the present composition is a bound, not a reconstruction.

## Layout

- `story/story.md`: the narrative, every number a `{{ metric }}`.
- `story/story.py`: metrics with method, source and confidence; the per-terrain comparison table.
- `story/figures/basin.js`: the map, on Relief's landscape (2 : 1) regions for the North-east Europe, North Sea and Norwegian Sea frames, drawing one Europe-wide catchment set.
- `story/data/`: small extracts (CSV, GeoJSON) made once by the author's private source-to-sink pipeline and kept as they are. `compare.csv` holds the per-terrain totals.
- `DATA-LICENCE.md`: the terms of every source and the attribution lines the page prints.

## Build

```
uv run --project ../core-subscout python -m subscout build story --out _site
python ../core-subscout/scripts/readability.py _site
```

The extracts are written into this repository by the author's private pipeline; this repository holds only the finished files, so it builds without it.

## Licence and acknowledgement

MIT License with Acknowledgement ([LICENSE](LICENSE)): the MIT terms plus one condition. Anything built with this work says so,
visibly and in plain words, and does not imply endorsement: "Built with Sand from the Source by Adam McCarthy (https://github.com/AdmcCarthy/ds-sand-from-the-source)". The wording is custom, so
the licence is not OSI-approved. Data terms and attribution lines are in DATA-LICENCE.md; third-party data and vendored code keep their own terms.

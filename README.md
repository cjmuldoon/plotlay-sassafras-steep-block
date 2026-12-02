# A steep block in Sassafras: where the house goes

Data and results for the Plotlay showcase at https://www.getplotlay.com/showcase/sassafras-steep-block/

A real 5,659 m² lot in Sassafras, Victoria, in the Dandenong Ranges, falls 23.5 m from the road to its lowest corner. The same four-bedroom house (196 m², a Plotlay Quick start sample on a slab) was tried all over it with Plotlay's Site the building, and the ground works were priced at every spot: excavation, fill and batters, retaining walls, foundations and the floor.

| Place | Ground works | Cut | Retaining walls |
|---|---|---|---|
| First idea: near the road, facing it | $59,331 | 276 m³ | 19.7 m, up to 2.7 m |
| Cheapest spot, facing west | $39,717 | 217 m³ | none |
| Dearest spot, in the north-west corner | $182,510 | 955 m³ | 37.3 m, up to 4.6 m |

The cost field tried 72 spots at twelve turns each (864 places) and ran from about $40,000 to $180,000.

Open the example in Plotlay (no account needed): https://app.plotlay.io/?example=sassafras-steep-block

## Files

- `data/lot.geojson`: the lot from Vicmap Property (property PFI 1624971), WGS 84.
- `data/heights.json`: bare-earth heights round the lot on a 2 m grid, 111 by 111 points. `x0`, `y0` and `d` are metres east and north of `lat0`, `lng0`; heights run row by row from the south-west, in metres (AHD). Sampled from Plotlay's terrain tiles, which carry Geoscience Australia's 5 m LiDAR DEM here.
- `results/app_figures.json`: the figures shown in the app at each place (the page quotes these). `place` is the house's centre in metres east and north of the project origin and its turn in degrees; `groups` is the cost by group in AUD.
- `results/engine_figures.json`: the same run in Plotlay's engine against `data/heights.json`, with the piers comparison, the foundation rule, the method and the disclaimers. Its figures differ from the app's by a few per cent, because the app reads the terrain tiles again when the example opens.
- `results/cost_field_one_turn.json`, `results/cost_field_twelve_turns.json`: every place the cost field tried: centre, turn, cost (AUD), platform level, foundation, cut and fill (m³) and the tallest wall (m).
- `sections/`: sections through the platform at the first idea, the cheapest and the dearest spot (engine run).

## Reading it in Python

```python
import json
field = json.load(open('results/cost_field_twelve_turns.json'))
best = min(field, key=lambda s: s['cost'])
print(len(field), 'places; cheapest', best['cost'], 'at', best['x'], best['y'], 'turned', best['rot'])
```

## Read it carefully

- An illustration of the method. The lot is real and has a house on it now. The four-bedroom house is a sample, not a proposal for this property.
- Indicative only. These figures come from typical published prices and estimates for the area, not from quotes: real costs depend on the site, access, the products chosen and the market at the time. Get written quotes from licensed trades before relying on any figure. Prices exclude GST, preliminaries and margin.
- The foundation rule is a simple one: a slab on a cut and filled platform where the natural fall across the footprint is up to 1.5 m, stepped footings up to 3 m, bored piers beyond. Ground conditions, a geotechnical report and an engineer's design decide the real foundations, retaining walls and batter slopes.
- Levels come from open terrain data about 5 m apart. Where a design or contract needs surveyed levels, a surveyor's levels are what count.

## Sources and licences

- Lot boundary: Vicmap Property, State of Victoria (Department of Transport and Planning), CC BY 4.0.
- Ground: © Commonwealth of Australia (Geoscience Australia) 5 m LiDAR DEM, CC BY 4.0, via Mapterhorn (https://mapterhorn.com/attribution).
- The results, sections and figures were made with Plotlay and are shared under CC BY 4.0.

# Bonnie's house flip: road to 100 Mil 💖

A light-hearted, kitsch edition of the renovation analysis in `../04_eda.ipynb`.
Same data, same calculations, same results; only the wording, chart style
(hand-drawn xkcd look, pink/turquoise palette) and chart titles differ.

- `road_to_100_mil.ipynb`: the analysis. Reads `../data/eda_sales_id.csv`
  (exported by `../03_fetching_the_data_eda.ipynb`) and
  `../data/king_county_zcta_2020.geojson` (Census ZIP shapes, downloaded if missing).
- `images/`: charts saved by the notebook.
- Slide deck (10 slides, a separate Claude artifact, private to its owner until shared):
  https://claude.ai/artifact/Krsv44NBJYvqV3rY54P9Eb

Differences from `04_eda.ipynb`:
- No interactive Plotly map (the static "money map" covers it).
- Extra section 5, "the road to 100 Mil": how many flips $100 million takes
  at the measured median gains (before costs).

Run from this folder (the map needs internet access for its background tiles):

    uv run --with nbconvert jupyter nbconvert --to notebook --execute --inplace road_to_100_mil.ipynb

# cs2-analytics

Extracts structured data from Counter-Strike 2 demos.

Current stage: CS2-001, one demo, from data exploration to Parquet.

## Running the notebook

You need [uv](https://docs.astral.sh/uv/). It installs Python and the dependencies for you.

1. Extract the Ancient demo to `data/raw/fut-vs-natus-vincere-m1-ancient.dem`, or set its path in `CS2_DEMO`. Git ignores `.dem` files.
2. Run:

```
uv sync
uv run jupyter lab notebooks/001-demo-exploration.ipynb
```

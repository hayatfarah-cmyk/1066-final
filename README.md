# Lightcurve

My project Lightcurve pulls recent transient alerts from the [ALeRCE](https://alerce.science/) broker and plots their light curves so you can spot objects whose brightness is behaving oddly. It also includes a small Python CLI for summarizing and ranking light-curve CSVs offline.

I chose this topic because I took a GENED here called Finding Our Way. This course covered a variety of ways to navigate without standard technology at our disposal. We had an astronomy unit where we studied navigating with the stars, and it was from there that I found a newfound interest in astronomy.

## Repo structure

| Path | What it is |
|---|---|
| `web/` | Browser dashboard. `index.html`, `app.js` (UI), `alerce.mjs` (ALeRCE API client), `dashboard-cache.mjs` (preload/caching) |
| `prototype/` | `lightcurve_summary.py` — Python CLI for summarizing, ranking, and evaluating light curves |
| `tests/` | `test_lightcurve_summary.py` (Python), `test_alerce.mjs` (JavaScript) |
| `data/` | `ZTF18abbuksn.csv` — real ZTF light curve used during development |
| `demo/` | Small example CSVs for the CLI (valid, invalid, supernova-shaped, evaluation) |
| `Journal01–05.md` | Development journals |
| `conftest.py` | Makes the repo root importable during tests |

## Setup and running

**Requirements:** Python 3.9+ and Node 18+; no API key is needed. The Python code uses only the standard library. The live web dashboard needs an internet connection to reach the ALeRCE public API.

### Web dashboard

ES module imports are blocked over `file://`, so serve the folder:

```bash
cd web
python3 -m http.server 8000
```

Then open <http://localhost:8000>.

### Python CLI

```bash
# Summarize one light curve
python3 -m prototype.lightcurve_summary demo/light_curve.csv

# Rank multiple curves by the rise-and-decline shape heuristic
python3 -m prototype.lightcurve_summary --rank-supernova-shape demo/*.csv

# Compare shape vs. broker ranking on a labeled holdout
python3 -m prototype.lightcurve_summary --evaluate-rankings demo/evaluation_example.csv
```

Input CSVs need `mjd`, `band`, and `mag` columns. Output is JSON.

## Testing

The tests check that light-curve calculations and rankings behave as expected, and that invalid data is rejected instead of silently producing a wrong answer.

- **Python (11 tests)**: light-curve features, shape scoring, and ranking. Bad CSVs raise an error naming the bad row.
- **JavaScript (10 tests)**: the ALeRCE client and dashboard, using fake responses so tests need no network connection. Null magnitudes are rejected rather than read as zero.

All 21 tests pass.

```bash
python3 -m unittest tests.test_lightcurve_summary -v
node --test tests/test_alerce.mjs
```


> Use `unittest` (pytest isn't installed), and point `node --test` at the `.mjs` file, not the `tests/` directory otherwise it tries to run the Python file.


## Known limitations

- **Not a classifier.** Output flags objects that seem unusual. Calling anything a supernova needs real scientific scrutiny. The shape heuristic is explicitly unvalidated.
- **Slow data pulls.** ALeRCE queries can lag. Caching and preloading reduce but don't remove the wait.
- **Plot guard rails.** An object needs at least 5 detections and 2 points in a single band to plot, so some real events are skipped.
- **Limited anomaly types.** The selected light curves mostly expose peak-to-peak values, which makes it hard to detect anomalies beyond "it brightened and faded."


## Next steps

- Broaden anomaly detection beyond rise-and-decline (periodic variables, irregular flickering).
- Validate the shape heuristic against a labeled catalog and report real precision/recall.
- Reduce latency further with background prefetching.

## Credits

- [ALeRCE](https://alerce.science/) — ZTF alert broker; all live object and light-curve data comes from their public API.
- [ZTF (Zwicky Transient Facility)](https://www.ztf.caltech.edu/) — source survey for the alert stream.
- Built with AI assistance (GitHub Copilot / Claude) as part of CS 1066; see `Journal01–05.md` for the prompts, failures, and decisions.

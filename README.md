# Clustering wastewater treatment plants in Santiago, Dominican Republic

Unsupervised learning on public data: what **operating profiles** do the city's treatment plants have, and
which **months are unusual enough to review**? It compares **K-Means** and **DBSCAN** on 2018-2026
laboratory measurements, following CRISP-DM.

Individual *Machine Learning* coursework, ITLA (2026). Author: Cristian Carrera. The notebook's text and comments were translated to English on 2026-12-21; its printed messages, chart labels and saved figures stay in Spanish because they come from the original run, and the CORAASAN data uses Spanish names.

![Clusters found by K-Means and DBSCAN, projected with PCA](figures/clusters_pca.png)

## Results

5,006 measurements (2018-2026) from 11 plants and wetlands become 890 complete plant-month records with
four variables: flow, biochemical oxygen demand (BOD), chemical oxygen demand (COD) and suspended solids.

| | K-Means (K = 4) | DBSCAN (eps = 0.40, min_samples = 5) |
|---|---|---|
| Silhouette | **0.433** | 0.342 (noise excluded) |
| Davies-Bouldin (lower is better) | **0.757** | 0.978 |
| Records marked as noise | none | 127 (14.3 %) |
| Stability on a held-out 20 % (adjusted Rand index) | **1.000** | 0.830 |
| Agreement with the real plant, not used for training (ARI) | 0.22 | **0.39** |

- **K-Means is better for segmenting.** It separates wetlands with very low flow, mid-sized plants with a
  high organic load, and large plants with a low load.
- **DBSCAN is better for flagging months to review.** It isolates the largest plant, Rafey (about 417 L/s),
  and marks BOD/COD peaks as noise. When a typical month is given five times its organic load, DBSCAN
  flags it while K-Means assigns it to the usual group.
- **Preparation matters more than the algorithm.** Without the log transform and scaling, the K-Means
  silhouette drops from 0.433 to 0.195.

## Data-quality issues handled

One plant written in two ways, 23 repeated measurements, zeros that mean "not measured", seven volumes with
the wrong unit, and 16 suspended-solids values under 1 mg/L, all from 2018, probably recorded in another
unit. Volume was dropped because it is flow multiplied by time (correlation 1.00).

## Limitations

- The source does not say whether BOD, COD and solids are measured at the plant's inlet or outlet, so the
  groups describe operation, **not treatment quality**.
- DBSCAN is very sensitive to `eps`: at 0.45 a single group absorbs almost 80 % of the records.
- There is no ground truth. The metrics measure compactness and stability, not correctness.

## Run

```bash
pip install -r requirements.txt
jupyter notebook clustering.ipynb
```

Run all cells. The seed is fixed (42), and the results above were reproduced by re-running the notebook.

## Data, license and use of AI

Data: *Datos Laboratorio Aguas Residuales, 2018-2026*, published by CORAASAN on the
[Dominican Republic open data portal](https://datos.gob.do/dataset/datos-aguas-residuales) under the
[Open Database License (ODbL)](https://opendatacommons.org/licenses/odbl/), which also covers
`data/coraasan_wastewater.csv`. Code: MIT, see [LICENSE](LICENSE).

AI assistance (Claude) was used in this work, and it is cited in the notebook's references.

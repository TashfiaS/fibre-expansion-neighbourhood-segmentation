# Neighbourhood Segmentation for Fibre Expansion

Using 2021 Canadian census data to segment census tracts, predict median household income and prioritize a fibre network build.

## Business context

Building a fibre network is expensive and hard to reverse, so the order of the rollout matters. Predicted income indicates purchasing power and housing type affects installation cost. Combining them shows where to build first for a potentially faster return on capital.

## Approach
- Feature engineering and EDA
- K-means and BIRCH clustering with cluster profiling
- Linear regression, k-NN and CART, with and without segmentation

## Results
Mean cross-validated MAE (CAD):

| Model | Non-segmented | Segmented |
|---|---|---|
| Linear regression | 9,373 | 8,636 |
| k-NN | 8,490 | 8,498 |
| CART | 8,922 | 8,972 |

Segmented k-NN (K-means, k = 2) was chosen among the segmented models. Segmentation clearly helped linear regression, but not k-NN or CART.

The 855 test tracts are split into three build tiers. Tier 1 (263 tracts) combines high predicted income with mostly houses.

## Run it

The data is not included. Put `CensusCanada2021Training.csv` and `CensusCanada2021Test.csv` next to the notebook, then:

```bash
pip install jupyter pandas numpy scikit-learn matplotlib seaborn
jupyter notebook fibre-expansion-neighbourhood-segmentation.ipynb
```

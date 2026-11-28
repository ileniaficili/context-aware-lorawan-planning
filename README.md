# Context-aware LoRaWAN planning for morphologically complex urban areas

Algorithmic specification, configuration and benchmark results accompanying the paper:

> M. Giacobbe, I. Ficili, S. Zanafi, A. Puliafito, *Leveraging Urban Informatics for Wireless Infrastructure Planning: A Methodological Framework for Morphologically Complex Built Environments*, Urban Informatics (under review).

The framework turns open geospatial data (OpenStreetMap footprints, EUBUCCO building heights, Copernicus GLO-30 terrain) into a LoRaWAN gateway plan. It computes a GIS-aware link budget between every demand point and every candidate site, builds a coverage-plus-mesh spatial graph, and selects a low-cost set of gateways that reaches a coverage target with a connected inter-gateway mesh.

## What this repository contains

| Path | Content | Paper |
| --- | --- | --- |
| [`docs/PSEUDOCODE.md`](docs/PSEUDOCODE.md) | Pseudocode of every step of the pipeline and of the additional analyses | Sec. 3, 5 |
| [`config/parameters.yaml`](config/parameters.yaml) | All parameters used in the case study | Tables 4, 5 |
| [`data/README.md`](data/README.md) | Open data sources, retrieval instructions and licences | Sec. 4.1 |
| [`results/`](results/) | Result tables of the case study, for benchmarking | Tables 6–7, Sec. 5 |

The specification is detailed enough to re-implement the pipeline and to compare other planning methods against the reported results on the same open data.

## What it does not contain

- Source code.
- Field telemetry (RSSI/SNR logs) used for the empirical validation in Sec. 5.3, which is covered by a confidentiality agreement with the local public administration.

## Pipeline at a glance

1. **Discretization** – outdoor demand grid and rooftop candidate sites (Algorithm 1).
2. **Link budget** – baseline model (Okumura–Hata, COST-231 Hata or ITU-R P.1812) plus building NLoS penalty (minimum of multi-knife-edge diffraction and wall penetration) and optional terrain diffraction; RSSI, SNR and minimum feasible SF (Algorithms 2–4).
3. **Spatial graph** – coverage edges (demand–candidate) and mesh edges (candidate–candidate) (Algorithm 5).
4. **Optimization** – Greedy–Repair–Prune (Algorithm 6).
5. **Analyses** – SF trade-off and exact minimum (Algorithm 7), optimality benchmark (Algorithm 8), sensitivity to wall parameters (Algorithm 9), building-height uncertainty (Algorithm 10).

## Citation and licence

Please cite the paper above (see [`CITATION.cff`](CITATION.cff)). Documentation and result tables are released under CC BY 4.0. Data sources keep their own licences (see [`data/README.md`](data/README.md)).

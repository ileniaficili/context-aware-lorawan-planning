# Input data

The study area is the 1 km disc around Piazza Mercato Grazia, Caltanissetta, Italy (37°29'31.4"N, 14°03'42.4"E). All inputs of the planning pipeline are open data; no proprietary or field-measurement data are required.

| Layer | Source | How to obtain | Licence |
| --- | --- | --- | --- |
| Building footprints and street network | OpenStreetMap | Overpass API (`building` and `highway` features) | ODbL 1.0, © OpenStreetMap contributors |
| Building heights | OSM `height` and `building:levels` tags; EUBUCCO v0.1 (Milojevic-Dupont et al., *Scientific Data* 10, 147, 2023) | EUBUCCO data explorer (https://eubucco.com), NUTS-2 region ITG1 | ODbL 1.0 |
| Terrain elevation | Copernicus DEM GLO-30 | OpenTopography or Copernicus Data Space Ecosystem, 2 × 2 km tile around the centre | Copernicus DEM licence |

## Building heights (priority order)

1. OSM `height` tag;
2. OSM `building:levels` × 3 m;
3. EUBUCCO height of the footprint with maximum overlap;
4. sample median of the known heights (fallback).

The resulting layer has 330 footprints with mean height 12.3 m (median 12.1 m); see Table 3 of the paper.

## Not included

The RSSI/SNR telemetry used for the empirical validation (paper, Sec. 5.3) is subject to a confidentiality agreement with the local public administration and is not distributed.

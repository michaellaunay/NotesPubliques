---
schema_version: 1
uid: 01M02JG1VEXQW68FPF7KFQ3PXA
titre: Climate models
aliases:
- CMIP
- Modélisation du climat
- Calcul scientifique et climat
type: fiche
statut: actif
para: ressource
domaines:
- enseignement
themes:
- informatique
- calcul-scientifique
- climat
- simulation
- python
resume: 'Sheet on climate models from the computer science perspective (2026): corrected chronology of models and machines (ENIAC, Manabe, Cray-1, exascale), functioning of a climate model, intercomparison projects CMIP6 and CMIP7 (Assessment Fast Track for IPCC AR7), machine learning models (AIFS operational at ECMWF), access to CMIP data in Python with xarray and intake-esm (example executed), and references on French research.'
auteurs:
- Michaël Launay
langue: en
date_creation: 2024-01-20
date_modification: 2026-08-29
confidentialite: publique
publication:
- notes-publiques
rag: true
metadata_verifiees: false
uid_source: 01M02JG1VE294J3B6MB8G0AWKF
empreinte_source: 8320d2f2d3423681e7aacae0748a103b
---
# Climate models

> [!abstract] Objective
> Provide precise guidance on what a climate model is, how computing—supercomputers, languages, formats, machine learning—has advanced climate simulation since 1950, the organization of CMIP6 and CMIP7 intercomparison projects, and demonstrate how a computer scientist can access these models' data using Python.

> [!info] Status of the document
> Rewritten on August 29, 2026. The 2024 version contained factual errors (the Cray-1 dates from 1976, not 1972; AM4 is a GFDL model, not an NCAR model; EC-Earth is a European consortium, not an ECMWF model; MIROC is Japanese, ICRISAT is an Indian agricultural institute; Copernicus dates from 2014). The Python example in Chapter 6 was executed with xarray 2026.7.

See also: [[Python]], [[Pandas]], [[Numpy]], [[Machine Learning]].

# 1. What is a climate model

A **climate model** numerically solves the equations of fluid mechanics, thermodynamics, and radiative transfer on a grid covering the atmosphere, ocean, ice, and land surfaces. Each process too small for the grid (clouds, convection, turbulence) is represented by a **parameterization**. A **Earth System Model** (ESM) adds the carbon cycle, atmospheric chemistry, aerosols, and vegetation.

Three families:

- **General Circulation Models** (GCMs) and Earth System Models: global, resolution of 25 to 100 km, centuries simulated;
- **Regional models** (CORDEX): a few kilometers over a limited domain, forced at the boundaries by a global model;
- **Weather forecast models**: same equations, forecast horizons of a few days, observation assimilation; climate is the statistics of weather, not its forecast.

A model does not "predict" a date: it produces **projections** conditional on emission scenarios, and its credibility comes from its ability to reproduce past climate and observed large-scale structures.

# 2. Timeline: models and machines

| Year | Model or project | What computing changed in it |
|---|---|---|
| 1950 | first numerical weather prediction (Charney, Fjørtoft, von Neumann) on **ENIAC** | 24 hours of computation for 24 hours of forecast |
| 1956 | first general circulation model (Norman Phillips) | weeks of simulated climate on an IAS |
| 1967 | Manabe and Wetherald: first credible estimate of CO₂ sensitivity (Nobel Prize 2021) | one-dimensional radiative transfer model |
| 1969 | Budyko (and Sellers) energy balance model | ice-albedo feedback |
| 1975 | Manabe and Wetherald: first double CO₂ GCM | three-dimensional GCM at GFDL |
| 1976 | **Cray-1**: the vector supercomputer used by meteorological and climate centers for twenty years | 160 megaflops |
| 1979 | Charney report (climate sensitivity 1.5 to 4.5 °C); ECMWF issues its first forecasts | the range still holds |
| 1988 | Hansen before the US Senate, with GISS GCM | three scenarios, projections verified since |
| 1990–2021 | IPCC assessment reports, from the first (AR1) to the sixth (AR6) | each cycle builds on a generation of CMIP |
| 1995 | birth of **CMIP** (global climate research program) | common experiment and output protocols |
| 2005–2015 | massively parallel computing clusters; **NetCDF** format and **CF** conventions | same files for all models |
| 2014 | European **Copernicus** program; Copernicus Climate Change Service (C3S) launched in 2015, **ERA5** reanalysis | globally available open data |
| 2016–2022 | **CMIP6**: around forty centers, approximately one hundred models, 20 petabytes of output | federated archive ESGF |
| 2023–2025 | first weather forecasting models using **machine learning** (GraphCast, Pangu-Weather, FourCastNet); **AIFS** operational at ECMWF on February 25, 2025 | ten-day forecast in minutes on GPU |
| 2024–2026 | **CMIP7**; **Destination Earth** digital twin; kilometer-scale models; **JUPITER**, Europe's first exascale computer (Jülich) | 1–5 km simulations, exascale |

# 3. CMIP6 and CMIP7

The **Coupled Model Intercomparison Project** defines standard experiments that all centers run with their models, and a common output format: this is what allows comparing models, building ensembles, and feeding IPCC reports.

**CMIP6** (experiments from 2016 to 2022, basis for AR6 in 2021): baseline experiments **DECK** (pre-industrial control, historical, +1% CO₂ per year, abrupt quadrupling), **SSP** scenarios (SSP1-2.6, SSP2-4.5, SSP5-8.5…), 23 thematic intercomparison projects. Some models, with their real institutions:

| Model | Institution |
|---|---|
| **IPSL-CM6A-LR** | Institut Pierre-Simon Laplace (France) |
| **CNRM-CM6-1** and **CNRM-ESM2-1** | Météo-France and CERFACS (France) |
| **EC-Earth3** | European consortium of around thirty institutes, based on ECMWF code |
| **CESM2** | NCAR (United States) |
| **GFDL-CM4** and **GFDL-ESM4** (atmosphere AM4) | GFDL, NOAA (United States) |
| **UKESM1** | Met Office and UK universities |
| **MIROC6** | JAMSTEC, University of Tokyo, and NIES (Japan) |
| **CanESM5** | Canadian Centre for Climate Modelling and Analysis |
| **MPI-ESM1-2** | Max Planck Institute for Meteorology (Germany) |

**CMIP7** (protocol published in 2025, ongoing experiments) becomes a continuous program. The **Assessment Fast Track** is a subset of experiments to be delivered quickly for the IPCC AR7 and climate services: extended historical simulation up to 2021 (then 2025), **CO₂-driven experiments** rather than concentration-driven, new ScenarioMIP scenarios (from "very low" to "high"), updated historical forcings, and a rapid evaluation framework for simulations as soon as they are published. The first outputs arrive on the ESGF archive in 2026; multi-model syntheses, as with each generation, will take several years.

# 4. Climate Computing in 2026

- **Machines**: Climate computing centers have transitioned from Cray vectors to CPU clusters and then to GPUs; exascale (JUPITER in Europe, Frontier and El Capitan in the United States) enables global simulations at a few kilometers, where convection is no longer parameterized.
- **Codes**: Fortran remains dominant in dynamic cores (IFS, ICON, CESM, LMDZ), with GPU porting (ICON, IFS); Python dominates analysis; Julia and DSLs (GT4Py, PSyclone) are rising for new codes.
- **Data**: **NetCDF** with **CF** conventions, **Zarr** for object storage in the cloud, **intake-esm** catalogs, federated archive **ESGF**; CMIP6 outputs are also available in Zarr on Google Cloud and AWS.
- **Machine learning**: Forecast models trained on ERA5 (AIFS, GraphCast, Pangu, Aurora, NeuralGCM), emulators and learned parametrizations; in climate science, they complement physical models (ensembles, downscaling) without replacing them, as they cannot extrapolate to states never observed.
- **Digital twins**: Destination Earth (European Union, ECMWF, ESA, EUMETSAT) combines kilometer-scale simulations, observations, and machine learning for adaptation.

# 5. Research and training in France

IPSL (Paris-Saclay), CNRM (Météo-France, Toulouse), CERFACS, LSCE, and CNRS-INSU laboratories lead French models; GENCI and IDRIS provide computing resources. INSU catalogs actors and training: <https://www.insu.cnrs.fr/fr/climat>. The **ClimatHD** site (Météo-France) and the **DRIAS** portal provide access to regionalized projections for France; **Climate ADAPT** and C3S offer European data.

# 6. Accessing CMIP data in Python

The standard chain: **xarray** (labeled arrays, NetCDF and Zarr reading), **dask** (out-of-memory parallel computing), **intake-esm** (CMIP catalogs), **cartopy** and **matplotlib** (maps), **ESMValTool** or **xclim** (climate diagnostics and indices).

```bash
python -m pip install xarray netCDF4 cftime dask intake-esm gcsfs xclim cartopy
```

Example executed on a synthetic CMIP-format dataset (variable `tas`, surface air temperature, CF calendar): global weighted average by grid cell area, annual means, anomalies.

```python
"""Moyenne globale pondérée par la surface d'un champ de température, avec xarray."""
import numpy as np
import xarray as xr

temps = xr.date_range("1850-01-01", "1859-12-01", freq="MS", use_cftime=True)
lat = np.arange(-89, 90, 2.0)
lon = np.arange(1, 360, 2.0)
tendance = np.linspace(0, 0.3, temps.size)[:, None, None]                     # +0,3 K sur la période
champ = 288 - 40 * np.abs(np.sin(np.deg2rad(lat)))[None, :, None] + tendance + np.zeros((1, 1, lon.size))
ds = xr.Dataset(
    {"tas": (("time", "lat", "lon"), champ.astype("float32"), {"units": "K", "long_name": "Near-Surface Air Temperature"})},
    coords={"time": temps, "lat": lat, "lon": lon},
)

# les mailles rétrécissent vers les pôles : pondérer par cos(latitude) avant de moyenner
poids = np.cos(np.deg2rad(ds.lat))
poids.name = "weights"
moyenne_globale = ds.tas.weighted(poids).mean(("lat", "lon"))
annuelle = moyenne_globale.groupby("time.year").mean()
anomalie = annuelle - annuelle.sel(year=slice(1850, 1854)).mean()
print(anomalie.sel(year=1859).item())        # 0.212 K
ds.to_netcdf("tas_synthetique.nc")
```

With real data, only the reading changes: an intake-esm catalog of CMIP6 outputs hosted on Google Cloud selects a model, experiment, and variable, and returns the same type of object.

```python
import intake

catalogue = intake.open_esm_datastore("https://storage.googleapis.com/cmip6/pangeo-cmip6.json")
selection = catalogue.search(source_id="IPSL-CM6A-LR", experiment_id="historical",
                             variable_id="tas", table_id="Amon", member_id="r1i1p1f1")
jeux = selection.to_dataset_dict(xarray_open_kwargs={"consolidated": True})
ds = next(iter(jeux.values()))            # xarray.Dataset, lu à la demande depuis Zarr
```

Points to note: non-Gregorian calendars (`noleap`, `360_day`) require `cftime`; averages must be weighted by grid cell area; grids differ between models (regridding with `xesmf`); CMIP identifiers (`source_id`, `experiment_id`, `variant_label`) are normalized and documented by the project's controlled vocabulary.

# 7. Sources

- WCRP, CMIP7, and Assessment Fast Track: <https://wcrp-cmip.org/cmip-phases/cmip7/>; Dunne et al., *An evolving CMIP7 and Fast Track…*, Geoscientific Model Development, 2025: <https://gmd.copernicus.org/articles/18/6671/2025/>
- Carbon Brief, "How CMIP7 will shape the next wave of climate science" (May 2026): <https://www.carbonbrief.org/guest-post-how-cmip7-will-shape-the-next-wave-of-climate-science>
- ECMWF, AIFS operational (February 2025): <https://www.ecmwf.int/en/forecasts/documentation-and-support/aifs>
- IPCC, Sixth Assessment Report: <https://www.ipcc.ch/report/ar6/wg1/>
- Manabe and Wetherald (1967), 2021 Nobel Prize in Physics: <https://www.nobelprize.org/prizes/physics/2021/summary/>
- ESGF Archive: <https://esgf.llnl.gov/>; CMIP6 on Google Cloud (Pangeo): <https://console.cloud.google.com/marketplace/product/noaa-public/cmip6>
- xarray: <https://docs.xarray.dev/>; intake-esm: <https://intake-esm.readthedocs.io/>; xclim: <https://xclim.readthedocs.io/>
- CNRS-INSU, Climate: <https://www.insu.cnrs.fr/fr/climat>; DRIAS: <https://www.drias-climat.fr/>; CMIP6 FAQ (Donnéesclimatiques.ca): <https://donneesclimatiques.ca/ressource/faq-sur-le-cmip6/>

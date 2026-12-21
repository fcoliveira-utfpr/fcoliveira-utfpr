### Fabrício de Oliveira

Professor and researcher in Agrometeorology and Environmental Data Science at UTFPR (Federal University of Technology – Paraná), Santa Helena campus.
I work on climate, evapotranspiration, crop modeling and emulation, soils and remote sensing, mostly with Python and Google Earth Engine.

[![ORCID](https://img.shields.io/badge/ORCID-0000--0002--7373--0667-A6CE39?logo=orcid&logoColor=white)](https://orcid.org/0000-0002-7373-0667)
[![Lattes](https://img.shields.io/badge/Lattes-CNPq-1E5EAB?logo=readme&logoColor=white)](http://lattes.cnpq.br/9528194038713972)
[![Scopus](https://img.shields.io/badge/Scopus-Author%20Profile-E9711C?logo=elsevier&logoColor=white)](https://www.scopus.com/authid/detail.uri?authorId=57217154417)
[![Email](https://img.shields.io/badge/Email-fcoliveira%40utfpr.edu.br-D14836?logo=gmail&logoColor=white)](mailto:fcoliveira@utfpr.edu.br)

---

#### Tools

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Colab](https://img.shields.io/badge/Google%20Colab-F9AB00?logo=googlecolab&logoColor=white)
![Google Earth Engine](https://img.shields.io/badge/Google%20Earth%20Engine-2E7D32?logo=googleearth&logoColor=white)
![DSSAT](https://img.shields.io/badge/DSSAT-CROPGRO-2f6b3c)
![AquaCrop](https://img.shields.io/badge/FAO-AquaCrop-0e75b6)
![CHELSA](https://img.shields.io/badge/data-CHELSA%20V2.1-D52B1E)
![BR-DWGD](https://img.shields.io/badge/library-BR--DWGD-4C9BE8)
![agrometeorologiapy](https://img.shields.io/badge/agrometeorologiapy-2e7d32?logo=python&logoColor=white)

---

#### Python packages

| | |
|---|---|
| [**agrometeorologiapy**](https://github.com/fcoliveira-utfpr/agrometeorologiapy) [![PyPI](https://img.shields.io/pypi/v/agrometeorologiapy?label=PyPI)](https://pypi.org/project/agrometeorologiapy/) | Agrometeorology library: solar radiation, temperature, humidity, energy balance, evapotranspiration, degree-days, water balance and the FAO Agro-Ecological Zone crop model. |
| [**cropemu**](https://github.com/fcoliveira-utfpr/emulator_crop) [![PyPI](https://img.shields.io/pypi/v/cropemu?label=PyPI)](https://pypi.org/project/cropemu/) | Neural-network emulators of DSSAT CROPGRO-Soybean and FAO AquaCrop, trained on ~118,000 simulated seasons worldwide. They predict phenology, yield, biomass and water balance in under a millisecond, with NASA POWER weather and SoilGrids soil. Includes the [CropEmu web app](https://fcoliveira-utfpr.github.io/emulator_crop/) for in-season crop monitoring. |
| [**brdwgd**](https://github.com/fcoliveira-utfpr/dados_met) [![PyPI](https://img.shields.io/pypi/v/brdwgd?label=PyPI)](https://pypi.org/project/brdwgd/) | Daily weather for Brazil from the BR-DWGD gridded dataset (Xavier et al., 1961–2025) without an Earth Engine account: point series, or maps and mean series for a municipality, a state or the whole country, at daily, weekly, ten-day, monthly or annual scale. Also computes normals, anomalies, trends and climate extreme indices (dry spells, heat and cold waves, ETCCDI). Data are downloaded on demand, cached locally and checked with sha256. |

---

#### Featured research

| | |
|---|---|
| [**CROPGRO_soybean_br**](https://github.com/fcoliveira-utfpr/CROPGRO_soybean_br) | Nationwide maturity-group calibration of CROPGRO-Soybean (DSSAT 4.8) for Brazil, inversion of MODIS phenology into the effective maturity group and sowing date (2000–2024), and water limitation of yield. [Interactive atlas](https://fcoliveira-utfpr.github.io/CROPGRO_soybean_br/). |
| [**Ky_br**](https://github.com/fcoliveira-utfpr/Ky_br) | Yield response factor to water deficit (*Ky*) by soybean growth phase in Brazil: 68,510 CROPGRO-Soybean simulations at 224 sites, with Brazilian cultivars and the sowing dates farmers actually use. |
| [**soybean_yield_forecasts**](https://github.com/fcoliveira-utfpr/soybean_yield_forecasts) | Soybean yield forecasts for 49 municipalities of western Paraná (2001–2025) from MODIS, ERA5-Land and CHIRPS: season-blocked validation, spatio-temporal error structure and shortfall risk. |
| [**physics_guided_soybean**](https://github.com/fcoliveira-utfpr/physics_guided_soybean) | *(in progress)* Carbon physics, water physics or both? A controlled comparison of physics-guided deep learning for municipal soybean yield in southern Brazil (Paraná, with transfer to MS, RS, GO and MT), testing accuracy, extrapolation, parameter identifiability and response to interventions, and the role of soil organic carbon under drought. |
| [**ML_maize_pr**](https://github.com/fcoliveira-utfpr/ML_maize_pr) | Hybrid FAO Agro-Ecological Zone + machine learning model for second-season maize yield in the 399 municipalities of Paraná, with economic risk analysis of the sowing date in soybean–maize double cropping. |
| [**trigo_mask**](https://github.com/fcoliveira-utfpr/trigo_mask) | Annual 10-m wheat maps for Paraná, Santa Catarina and Rio Grande do Sul (2017–2025), trained on rural credit (SICOR) field polygons and Sentinel-2/1 time series, with design-based accuracy assessment and a yearly threshold recalibrated without official statistics. |
| [**territorio_irrigacao**](https://github.com/fcoliveira-utfpr/territorio_irrigacao) | Surface-water irrigation potential of Paraná for its 13,850 ottobasins under the allocation rules in force, crop succession and ENSO variability: probabilistic design demand from BR-DWGD, network-consistent allocation, linear programming and Sobol sensitivity analysis. |
| [**aplicacao_defensivos**](https://github.com/fcoliveira-utfpr/aplicacao_defensivos) | Hour-by-hour forecast of pesticide spraying conditions (green / yellow / red) and application windows for the next 48 and 72 h, from numerical weather prediction (ECMWF IFS, GFS) and local temperature and humidity, validated in time and space at 12 grain-producing sites. |
| [**mudanca_climatica_br**](https://github.com/fcoliveira-utfpr/mudanca_climatica_br) | Brazilian biomes under global warming: 1991–2020 normals and trends of temperature, rainfall, potential evapotranspiration and water deficit (Thornthwaite-Mather water balance, Xavier BR-DWGD) for all 5,570 municipalities, aggregated by biome, state and country. |
| [**eto_cfa_nasapower**](https://github.com/fcoliveira-utfpr/eto_cfa_nasapower) | Daily reference evapotranspiration from NASA/POWER in Brazil's humid subtropical (Cfa) climate: Penman-Monteith, empirical equations and machine learning, validated at 90 INMET stations. |
| [**IDFTec**](https://github.com/fcoliveira-utfpr/IDFTec) | Intensity-Duration-Frequency (IDF) curves for 5,569 Brazilian municipalities from annual maximum daily rainfall (1961–2025, Xavier BR-DWGD). |
| [**change_climate**](https://github.com/fcoliveira-utfpr/change_climate) | Is the climate close to changing class? Köppen and Thornthwaite with moving 30-year reference windows (1990–2025) for Brazilian state capitals, measuring the margin of each criterion to its threshold. |
| [**climate_for_soil**](https://github.com/fcoliveira-utfpr/climate_for_soil) | CHELSA climate covariates for the MapBiomas Soil models: reproduction, comparison of climate classifications and homogeneous zones. |
| [**climate_parana**](https://github.com/fcoliveira-utfpr/climate_parana) · [**climas_brasil**](https://github.com/fcoliveira-utfpr/climas_brasil) | Hydroclimatic and thermal characterization of agroclimatic zones in Paraná at the municipal scale, and Köppen-Geiger, Thornthwaite and Camargo climate classifications for Brazil by administrative unit. |
| [**ETo_oeste_pr**](https://github.com/fcoliveira-utfpr/ETo_oeste_pr) · [**nasapower_validation**](https://github.com/fcoliveira-utfpr/nasapower_validation) · [**chuva_probabilidade_sh**](https://github.com/fcoliveira-utfpr/chuva_probabilidade_sh) | Alternative ETo methods with NASA/POWER data in western Paraná, accuracy of NASA/POWER for ETo in western and central-western Paraná and southern Mato Grosso do Sul, and probabilistic rainfall modeling for Santa Helena ([RBGF, 2025](https://doi.org/10.26848/rbgf.v18.2.p1527-1542)). |

---

#### ClimaTec: climate atlases of South America

Köppen-Geiger, Thornthwaite and Holdridge life zones at ~1 km (CHELSA V2.1, 1991–2020 normals), mapped pixel by pixel and summarized by administrative unit, with interactive web atlases in Spanish, Portuguese and English.

| | |
|---|---|
| [**ClimaTec PY**](https://fcoliveira-utfpr.github.io/climate_paraguay/) · [repo](https://github.com/fcoliveira-utfpr/climate_paraguay) | Paraguay. |
| [**ClimaTec AR**](https://fcoliveira-utfpr.github.io/climate_argentina/) · [repo](https://github.com/fcoliveira-utfpr/climate_argentina) | Argentina, pixel by pixel and by department. |
| [**ClimaTec CL**](https://fcoliveira-utfpr.github.io/climate_chile/) · [repo](https://github.com/fcoliveira-utfpr/climate_chile) | Continental Chile, by its 343 communes and 16 regions. |
| [**ClimaTec Holdridge LatAm**](https://fcoliveira-utfpr.github.io/holdridge_latam/) · [map](https://fcoliveira-utfpr.github.io/holdridge_latam/mapa.html) · [repo](https://github.com/fcoliveira-utfpr/holdridge_latam) | Continental Latin America (21 countries, 370 units): full Holdridge classification (life zone × latitudinal region × altitudinal belt), 1961–1990 and 1991–2020, validated against national life-zone maps, with the observed change split into its thermal and hydric parts. [Data release](https://github.com/fcoliveira-utfpr/holdridge_latam/releases/tag/dados-v0.1). |

---

#### Teaching

| | |
|---|---|
| [**agrometeorologia**](https://github.com/fcoliveira-utfpr/agrometeorologia) [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.19342886.svg)](https://doi.org/10.5281/zenodo.19342886) | Applied Agrometeorology with Python: Colab notebooks with real Brazilian data for the Agronomy undergraduate course. |
| [**crop_model_book**](https://github.com/fcoliveira-utfpr/crop_model_book) [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/fcoliveira-utfpr/crop_model_book/tree/main/notebooks) | Companion notebooks, data and figures for the book *Modelagem de Culturas Agrícolas em Python* (Crop Modeling in Python). |
| [**relacoes_fisicas_ambiente**](https://github.com/fcoliveira-utfpr/relacoes_fisicas_ambiente) | Graduate course *Physical Relations of the Agricultural Environment* (PPGTCA/UTFPR): lesson guides, Colab notebooks and Earth Engine scripts. |
| [**curso_irrigacao**](https://github.com/fcoliveira-utfpr/curso_irrigacao) | IrrigaTec Escola: a teaching catalog of irrigation components. |
| [**milho_oeste**](https://github.com/fcoliveira-utfpr/milho_oeste) · [**spi_oni_pr**](https://github.com/fcoliveira-utfpr/spi_oni_pr) | Supervised undergraduate theses: yield-gap partition of second-season maize with calibrated *ky*, and SPI × ENSO in 370 rain gauges of Paraná (1981–2020). |

---

#### In progress

Multi-criteria soybean sowing framework · climatological water balance with soil water holding capacity from MapBiomas Soil · climatic and textural controls of soil fertility in southern Brazil · climate and soil organic carbon in Brazil.

---

<p align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=fcoliveira-utfpr&show_icons=true&theme=default&hide_border=true&count_private=true" />
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=fcoliveira-utfpr&layout=compact&hide_border=true" />
</p>

<p align="center">
  <img src="https://github-readme-streak-stats.herokuapp.com/?user=fcoliveira-utfpr&hide_border=true" />
</p>

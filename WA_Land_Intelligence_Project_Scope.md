# Project Scope: WA Land Intelligence & Predictive Growth Assessment Platform

**Project definition:** Initial feasibility study and minimum viable product (MVP)  
**Geographic scope:** Western Australia  
**Initial study region:** Wheatbelt  
**Approach:** Open-data-first, locally hosted, low-cost development

---

## 1. Project overview

### Objective

Develop a geospatial land-assessment platform that integrates publicly available soil, geological, climatic, topographical, vegetation and species datasets to assess land characteristics and predict the suitability and potential productivity of different plant species and land uses.

The initial implementation will focus on Western Australia, using publicly accessible datasets to minimise development and data-acquisition costs.

The platform will establish a reusable data and modelling framework that can eventually support agriculture, horticulture, mining rehabilitation, forestry, environmental management, construction and other land-dependent industries.

### Primary objectives

1. Aggregate publicly available environmental and geospatial datasets.
2. Develop a standardised spatial database for land and soil information.
3. Assess soil composition, land characteristics and environmental conditions.
4. Identify relationships between soil properties, climate and vegetation performance.
5. Develop predictive models for species suitability and growth.
6. Provide spatial visualisation and land-assessment reporting.
7. Establish a foundation for industry-specific assessment modules.

## 2. Initial project boundaries

| Area | Initial scope |
|---|---|
| Geography | Western Australia |
| Initial test region | Wheatbelt |
| Data acquisition | Publicly available datasets |
| Spatial analysis | GIS and raster/vector processing |
| Soil analysis | Physical and chemical characteristics |
| Environmental analysis | Climate, rainfall and terrain |
| Vegetation analysis | Historical and current vegetation |
| Predictive modelling | Species suitability and productivity |
| Interface | Initial GIS dashboard |
| Infrastructure | Open-source, locally hosted |
| Commercial integration | Excluded from initial MVP |

The first objective is to establish whether the available datasets support reliable predictive analysis. The MVP should not promise laboratory-grade soil assessments or validated crop-yield forecasts without appropriate measurements and validation.

---

## 3. Recommended initial datasets

The following 15 datasets form the proposed initial acquisition register. Availability, download formats, access conditions and licensing should be checked when acquiring each dataset.

### A. Soil composition and classification

#### 1. DPIRD-027 — Soil Landscape Mapping: Best Available

- **Provider:** WA Department of Primary Industries and Regional Development (DPIRD).
- **Link:** [DPIRD-027 — Soil Landscape Mapping: Best Available](https://catalogue.data.wa.gov.au/dataset/soil-landscape-mapping-best-available)
- **Purpose:** Establish the primary soil and landscape classification layer.
- **Data:** Soil-landscape units, land qualities and land capability information.
- **Use:** Classify land parcels and associate them with known soil-landscape characteristics.
- **Priority:** Critical.

This should be the primary spatial reference for the initial soil assessment. Mapping resolution varies substantially across WA, so retain the survey scale and source information for each feature.

#### 2. DPIRD-071 — Soil Landscape Mapping: Soil Sites

- **Provider:** DPIRD.
- **Link:** [WA Data Catalogue — Soil Landscape Mapping datasets](https://catalogue.data.wa.gov.au/dataset/?tags=soil+landscape+mapping)
- **Purpose:** Obtain actual soil-profile observations and sampling locations.
- **Data:** Field observations, soil profiles and sample-site information, subject to the fields available in the published dataset.
- **Use:** Investigate measured soil characteristics and compare them against mapped soil classifications.
- **Priority:** Critical.

This dataset is important for distinguishing measured soil characteristics from inferred spatial characteristics. Inspect its metadata and available attributes before assuming laboratory measurements are included.

#### 3. DPIRD-076 — WA Soil Groups

- **Provider:** DPIRD.
- **Link:** [WA Data Catalogue — Soil Landscape Mapping datasets](https://catalogue.data.wa.gov.au/dataset/?tags=soil+landscape+mapping)
- **Purpose:** Identify soil-group distributions.
- **Data:** Soil-group information associated with mapped landscape units.
- **Use:** Classify soil types and investigate relationships between soil groups and vegetation suitability.
- **Priority:** High.

Check the dataset metadata for the exact classification scheme, spatial unit and meaning of any proportions or attributed values.

#### 4. Soil and Landscape Grid of Australia

- **Provider:** CSIRO and collaborating research organisations.
- **Link:** [Soil and Landscape Grid of Australia](https://www.clw.csiro.au/aclep/soilandlandscapegrid/)
- **Purpose:** Obtain nationally consistent soil-attribute estimates.
- **Data:** Soil pH, organic carbon, clay, sand, silt, bulk density, available water capacity and other soil attributes, depending on product.
- **Use:** Create spatially continuous soil-property layers and compare them against DPIRD observations.
- **Priority:** Critical.

Investigate the available depth intervals because soil characteristics can vary considerably between surface and subsurface layers. Treat gridded values as modelled estimates, not direct measurements at every location.

#### 5. Australian National Soil Information System (ANSIS)

- **Provider:** Australian Government and participating agencies.
- **Link:** [ANSIS](https://ansis.net/)
- **Purpose:** Access national soil-profile and observation information.
- **Data:** Soil profiles, observations and associated laboratory information where available.
- **Use:** Supplement WA soil observations and investigate measured chemical and physical properties.
- **Priority:** High.

Check access requirements, available WA coverage, analytical methods and the completeness of individual records.

### B. Climate and environmental conditions

#### 6. SILO Historical Climate Database

- **Provider:** Queensland Government.
- **Link:** [SILO](https://www.longpaddock.qld.gov.au/silo/)
- **Purpose:** Obtain historical climate data for predictive modelling.
- **Data:** Daily rainfall, maximum and minimum temperatures, radiation, evaporation and other meteorological variables.
- **Use:** Build historical climate features and investigate seasonal growth patterns.
- **Priority:** Critical.

SILO provides long historical climate time series and gridded products. Confirm the selected product's spatial resolution, variables, temporal coverage and usage conditions.

#### 7. Sentinel-2 Satellite Imagery

- **Provider:** European Space Agency / Copernicus.
- **Link:** [Copernicus Data Space Ecosystem](https://dataspace.copernicus.eu/)
- **Purpose:** Assess vegetation condition and land-surface changes.
- **Data:** Multispectral satellite imagery.
- **Derived variables:**
  - NDVI — vegetation greenness.
  - NDRE — red-edge vegetation response.
  - NDWI — water-related spectral indicators (the exact formulation must be documented).
  - Vegetation coverage and change.
- **Use:** Establish historical vegetation response and spatial patterns.
- **Priority:** Critical.

This is a key dataset for investigating whether soil and climate characteristics can explain observed vegetation performance. Account for clouds, atmospheric effects, seasonal timing, mixed pixels and land-management differences.

#### 8. Landsat Historical Imagery

- **Provider:** USGS / NASA.
- **Link:** [USGS EarthExplorer](https://earthexplorer.usgs.gov/)
- **Purpose:** Provide longer-term historical satellite observations.
- **Data:** Multispectral imagery and land-surface observations.
- **Use:** Analyse historical vegetation changes, land degradation and rehabilitation progress.
- **Priority:** High.

Landsat provides a longer historical observation period than Sentinel-2, making it useful for long-term comparisons. Apply appropriate atmospheric correction and sensor harmonisation when combining observations from different missions.

### C. Terrain and geological characteristics

#### 9. ELVIS — Elevation Information System

- **Provider:** Geoscience Australia.
- **Link:** [ELVIS — Elevation Information System](https://www.ga.gov.au/scientific-topics/national-location-information/elvis-elevation-information-system)
- **Purpose:** Obtain elevation and terrain information.
- **Data:** Digital elevation models, LiDAR-derived products and point clouds where available.
- **Derived variables:**
  - Elevation.
  - Slope.
  - Aspect.
  - Terrain position.
  - Drainage characteristics.
  - Catchment flow direction.
- **Use:** Assess topographical influences on land suitability, erosion and water movement.
- **Priority:** Critical.

ELVIS provides access to elevation products with differing resolutions and coverage. Record the source, resolution, acquisition date and vertical datum for each product.

#### 10. WA Surface Geology

- **Provider:** WA Department of Mines, Petroleum and Exploration (DMPE).
- **Link:** [DMPE Data and Software Centre](https://dasc.dmirs.wa.gov.au/)
- **Purpose:** Identify underlying geological characteristics.
- **Data:** Geological units, lithology and interpreted bedrock geology.
- **Use:** Investigate geological relationships with soil formation, land characteristics and resource suitability.
- **Priority:** High.

Search the catalogue for the relevant statewide and regional surface-geology products. Check scale and mapping confidence before using geology as a parcel-level predictor.

#### 11. WA Regolith Geology

- **Provider:** DMPE.
- **Link:** [DMPE Data and Software Centre](https://dasc.dmirs.wa.gov.au/)
- **Purpose:** Characterise weathered geological materials.
- **Data:** Regolith, weathered materials and regolith landform geology.
- **Use:** Support soil-formation analysis, mineral-exploration context and mine-rehabilitation assessments.
- **Priority:** High.

The DMPE centre provides access to spatial datasets and associated metadata. Confirm the available product coverage and licence before incorporating it into the platform.

### D. Vegetation and species characteristics

#### 12. WA Native Vegetation Extent (DPIRD-005)

- **Provider:** DPIRD.
- **Link:** [WA Data Catalogue — Native Vegetation Extent](https://catalogue.data.wa.gov.au/en/dataset/native-vegetation-extent)
- **Purpose:** Identify existing and remnant vegetation.
- **Data:** Vegetation-extent mapping.
- **Use:** Compare existing vegetation coverage with soil characteristics and environmental conditions.
- **Priority:** High.

Check the dataset's coverage, update history and intended use, particularly where newer agency mapping may supplement or supersede older regional products.

#### 13. Dandjoo Biodiversity Data

- **Provider:** WA Biodiversity Information Office.
- **Link:** [Dandjoo Download Centre](https://bio.wa.gov.au/download-centre)
- **Purpose:** Obtain species-occurrence and systematic-survey records.
- **Data:**
  - Species-occurrence records.
  - Systematic-survey records.
  - Vegetation-association layers.
  - Taxonomic information.
- **Use:** Identify species distributions and investigate relationships between species presence and environmental conditions.
- **Priority:** Critical.

Occurrence records show where a species has been observed; they do not, by themselves, establish abundance, growth rate or successful establishment. Review survey effort, coordinate uncertainty, record dates, taxonomic status and access conditions.

#### 14. AusTraits — Plant Functional Traits Database

- **Provider:** Australian plant-science research community.
- **Link:** [AusTraits](https://austraits.org/)
- **Purpose:** Obtain species-specific biological characteristics.
- **Data:** Plant functional traits, including leaf, structural, physiological and ecological characteristics.
- **Use:** Build a species-characteristics database and develop environmental-suitability models.
- **Priority:** Critical.

AusTraits is useful for connecting species characteristics to environmental variables. It should be supplemented with actual growth measurements when developing growth-rate predictions. Review trait definitions, measurement methods, taxonomic names and licensing.

### E. Land and property geometry

#### 15. WA Cadastral Boundaries (LGATE-001)

- **Provider:** Landgate / WA Government.
- **Link:** [WA Data Catalogue](https://catalogue.data.wa.gov.au/)
- **Purpose:** Establish property and parcel geometry.
- **Data:** Cadastral boundaries and associated spatial identifiers, subject to the available product.
- **Use:**
  - Identify land parcels.
  - Calculate parcel area.
  - Overlay soil and environmental information.
  - Generate property-specific reports.
- **Priority:** High.

Search the catalogue for the exact LGATE-001 product and confirm its current access, licensing, attribution and permitted-use conditions. Do not assume all cadastral attributes are freely available.

---

## 4. Data processing and analytical requirements

The application should transform the acquired datasets into a common analytical structure.

| Processing stage | Required operation | Output |
|---|---|---|
| Acquisition | Download/API integration | Raw datasets |
| Validation | Check geometry, values and metadata | Validated datasets |
| Standardisation | Coordinate systems and units | Standardised data |
| Spatial processing | Raster and vector overlays | Spatial features |
| Temporal processing | Align observations by date | Historical time series |
| Feature engineering | Derive soil, terrain and climate indicators | Model features |
| Modelling | Statistical and machine-learning analysis | Predictions |
| Validation | Compare against independent observations | Model performance |
| Visualisation | Maps, tables and charts | User-facing assessments |

### Proposed data standards

- **Coordinate reference system:** GDA2020, using an appropriate projected CRS for area and distance calculations.
- **Spatial database:** PostgreSQL + PostGIS.
- **Raster storage:** GeoTIFF and Cloud Optimized GeoTIFF where appropriate.
- **Tabular data:** CSV and Parquet.
- **API interchange:** GeoJSON where suitable.
- **Data lineage:** Record original source, version, date, licence and processing history.
- **Units:** Standardise soil and environmental measurements before modelling.

Preserve original source data. Store processed data separately so that every derived feature can be traced back to its source.

## 5. Predictive modelling scope

The first modelling phase should focus on determining whether meaningful predictive relationships exist.

| Model | Inputs | Outputs |
|---|---|---|
| Soil classification | Soil observations, soil attributes | Soil classification |
| Land suitability | Soil, terrain, climate | Suitability score |
| Species suitability | Species traits, soil, climate | Species suitability |
| Vegetation response | Sentinel-2, rainfall, temperature | Vegetation indices and trends |
| Growth prediction | Species, soil, climate, historical observations | Predicted growth or biomass |
| Scenario modelling | Baseline conditions and changed variables | Comparative outcomes |

### Recommended initial algorithms

- Linear and regularised regression.
- Random Forest.
- Gradient Boosting / XGBoost.
- Generalised additive models.
- Species distribution modelling.

### Growth-model validation requirements

Do not confuse NDVI or vegetation greenness with measured biomass or yield. These can be useful proxy variables, but actual productivity estimates require ground-truth measurements.

The modelling process should:

1. Define the prediction target (for example, biomass in tonnes per hectare, annual growth or establishment probability).
2. Identify observations with a known species, location, measurement date and measurement method.
3. Match observations to soil, climate and remote-sensing features.
4. Account for seasonal and management effects where data is available.
5. Split training and test data spatially and/or temporally to reduce leakage.
6. Compare predictions against independent observations.
7. Report uncertainty, applicable geographic coverage and limitations.

A species-suitability model and a species-growth model are different products. Suitability can often be investigated using occurrence and trait data; growth-rate prediction requires appropriate measured growth or productivity outcomes.

## 6. Recommended technical implementation

| Component | Technology | Purpose |
|---|---|---|
| Spatial database | PostgreSQL + PostGIS | Spatial data storage |
| Backend | Python + FastAPI | Data and assessment APIs |
| Data processing | Pandas, GeoPandas | Data preparation |
| Raster processing | GDAL, Rasterio | Satellite and terrain data |
| GIS | QGIS | Data inspection and spatial analysis |
| Modelling | Scikit-learn, XGBoost | Predictive analytics |
| Frontend | React | GIS dashboard |
| Mapping | MapLibre | Interactive spatial maps |
| Storage | Local filesystem initially | Raster and source files |
| Deployment | Docker | Reproducible environment |

The initial system should run locally. Cloud infrastructure can be introduced when there is a demonstrated need for larger-scale processing or multiple users.

## 7. Project deliverables

| Deliverable | Description |
|---|---|
| D1 — Dataset register | Documented list of data sources, licences and schemas |
| D2 — Data acquisition pipeline | Repeatable data-collection process |
| D3 — Spatial database | Integrated PostGIS database |
| D4 — Land assessment engine | Spatial soil, terrain and climate analysis |
| D5 — Species database | Structured plant characteristics and occurrence records |
| D6 — Predictive models | Initial suitability and vegetation-response models |
| D7 — Validation report | Accuracy, limitations and data coverage |
| D8 — GIS dashboard | Interactive land-assessment interface |
| D9 — Assessment report | Exportable land-assessment results |

## 8. Suggested implementation phases

| Phase | Work | Completion criteria |
|---|---|---|
| 1. Data discovery | Acquire and inspect 15 datasets | Dataset inventory and metadata |
| 2. Data engineering | Standardise and integrate data | Queryable spatial database |
| 3. Spatial analysis | Build land-assessment layers | Working GIS analysis |
| 4. Species analysis | Link species and environmental data | Initial species-suitability analysis |
| 5. Predictive modelling | Develop and validate models | Reproducible model results |
| 6. MVP interface | Develop dashboard and reports | Working land-assessment prototype |

## 9. Cost constraints

The initial feasibility project should aim for:

- No commercial satellite imagery.
- No paid GIS software.
- No paid soil datasets unless a critical gap is identified.
- No cloud-hosted database initially.
- No expensive AI infrastructure.
- No custom field sampling until the initial data audit identifies where it is necessary.

Use existing hardware, QGIS, Python and PostgreSQL.

Budget for potential costs associated with data storage, internet access, field validation and any licensing restrictions discovered during acquisition.

## 10. Initial success criteria

The feasibility project should be considered successful when it can:

1. Load and spatially query the initial datasets.
2. Select a land parcel or arbitrary polygon.
3. Retrieve associated soil, terrain and climate characteristics.
4. Display historical vegetation information.
5. Identify suitable species using documented environmental characteristics.
6. Produce an initial predictive model using available observations.
7. Evaluate predictions against independent data.
8. Generate a reproducible land-assessment report.

---

## 11. Explicit exclusions from the initial MVP

To keep the project achievable, exclude the following initially:

- Automated soil laboratory testing.
- Real-time IoT sensor integration.
- Commercial agricultural management systems.
- Automated fertiliser prescriptions.
- Certified engineering or geotechnical assessments.
- Production-grade yield guarantees.
- Automated environmental-compliance certification.
- Statewide high-resolution predictive modelling.

These can be considered after the initial data and modelling feasibility work.

## 12. Immediate next steps

Execute the project in this order:

1. Establish a local repository and QGIS environment.
2. Create a data catalogue containing the 15 sources.
3. Download the DPIRD soil datasets first.
4. Acquire SILO climate data for a defined Wheatbelt study area.
5. Acquire Sentinel-2 imagery for the same region.
6. Obtain elevation and species datasets.
7. Load the data into PostGIS.
8. Perform an initial coverage and quality assessment.
9. Determine how many measured soil sites can be matched to vegetation observations.
10. Establish whether the data supports a defensible predictive-modelling experiment.

### First milestone

The first milestone is not building the application. It is proving that publicly available WA data can be integrated and used to predict something meaningful.

Once that is established, the application becomes a much more straightforward software-engineering exercise.

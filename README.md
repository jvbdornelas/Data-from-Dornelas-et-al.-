# Morphometric data of *Trischidium limae* (Leguminosae)

This repository contains the morphometric matrix and the analysis outputs of a morphometric study comparing *Trischidium limae* with the population from Una, southern Bahia, in the Brazilian Atlantic Forest.

The matrix was compiled and all analyses were run in R with the [moRphoTaxa](https://dboslab.github.io/moRphoTaxa-website/) package (Dornelas et al. 2026).

## Contents

```
.
├── morph_data.xlsx
├── Figs.boxplot/16dez2026/
├── Figs.PCA/16dez2026/
├── Figs_PERMANOVA/14dez2026/
└── Figs.bioclimaps/15dez2026/
```

Each results folder holds a subfolder named after the date of the analysis. Figures are in JPEG format and tables in Excel format (.xlsx).

### Abbreviations used in file names

| Abbreviation | Meaning |
|---|---|
| veg | Vegetative characters (13 characters, from petiole to inflorescence) |
| fru | Fruit characters (4 characters, from fruit stipe to valve thickness) |
| vegfru | Vegetative and fruit characters combined |
| limae | *Trischidium limae* |
| una | Population from Una, southern Bahia |

## Workflow

1. **Get herbarium data.** Specimen and occurrence records were retrieved from JABOT, GBIF, speciesLink and the Herbário Virtual Reflora with the jabotR (Cardoso et al. 2026), plantR (Lima et al. 2023) and refloraR (Calderón del Cid et al. 2026) packages, integrated into the moRphoTaxa pipeline.
2. **Clean occurrence data.** Occurrence fields and collector names were standardized with the barRoso package (Cardoso 2025), duplicate specimens were identified and removed, and potential misidentifications were flagged.
3. **Add morphological traits.** Fields for general and Papilionoideae-specific quantitative characters were added with the `morph_add_traits` function, and the specimens were then measured.
4. **Analyses.** Boxplots (`morph_boxplots`), principal component analysis (`morph_pca`), PERMANOVA and PERMDISP (`morph_permanova`) and bioclimatic maps were produced with the analytical functions of moRphoTaxa.

## morph_data.xlsx

Morphometric matrix of 17 herbarium specimens (12 of *T. limae* and 5 of the Una population). Each row is one specimen. The first 29 columns are specimen and occurrence fields following Darwin Core terms, and the other 17 columns are quantitative morphological characters named as full name/abbreviation. All measurements are in millimetres (mm). Missing values are left as blank cells.

### Specimen and occurrence fields

| Variable | Description | Unit |
|---|---|---|
| occurrenceID | Unique identifier of the occurrence record in its source database | – |
| collectionCode | Code of the herbarium holding the specimen | – |
| catalogNumber | Catalogue (accession) number of the specimen | – |
| scientificName | Name under which the specimen is filed in the source database | – |
| acceptedScientificName | Currently accepted name for scientificName | – |
| recordedByOriginal | Collector name(s) as given in the source database | – |
| recordNumberOriginal | Collector number as given in the source database | – |
| recordedBy | Main collector name, standardized with barRoso | – |
| addCollector | Additional collectors, standardized | – |
| recordNumber | Collector number, standardized | – |
| year | Year of collection | – |
| month | Month of collection | – |
| day | Day of collection | – |
| habitat | Habitat as described on the label | – |
| occurrenceRemarks | Other label notes (plant habit, phenology, etc.) | – |
| country | Country of collection | – |
| countryCode | Two-letter ISO country code | – |
| stateProvince | State of collection | – |
| county | Municipality of collection | – |
| locality | Locality description | – |
| minimumElevationInMeters | Minimum elevation of the collection site | m |
| maximumElevationInMeters | Maximum elevation of the collection site | m |
| elevation | Elevation of the collection site | m |
| decimalLatitude | Latitude of the collection site (WGS84) | decimal degrees |
| decimalLongitude | Longitude of the collection site (WGS84) | decimal degrees |
| identifiedBy | Person who identified the specimen | – |
| dateIdentified | Date of identification | – |
| gbifID | GBIF record identifier | – |
| taxon | Group assigned to the specimen in this study (limae or una) | – |

### Morphological characters

| Variable | Description | Block | Unit |
|---|---|---|---|
| petiole_length/PETIlng | Petiole length | veg | mm |
| petiole_width/PETIwid | Petiole width | veg | mm |
| pulvinule_length/PLVLlng | Pulvinule length | veg | mm |
| pulvinule_width/PLVLwid | Pulvinule width | veg | mm |
| rachis_length/RACHlng | Leaf rachis length | veg | mm |
| distance_between_leaflets/LFLTdst | Distance between leaflets along the rachis | veg | mm |
| basal_leaflet_length/LFLTlngbas | Basal leaflet length | veg | mm |
| basal_leaflet_maximum_width/LFLTwidbas | Basal leaflet maximum width | veg | mm |
| middle_leaflet_length/LFLTlngmid | Middle leaflet length | veg | mm |
| middle_leaflet_maximum_width/LFLTwidmid | Middle leaflet maximum width | veg | mm |
| apex_leaflet_length/LFLTlngapx | Apical leaflet length | veg | mm |
| apex_leaflet_maximum_width/LFLTwidapx | Apical leaflet maximum width | veg | mm |
| inflorescence_length/INFLlng | Inflorescence length | veg | mm |
| fruit_stipe_length/FRSTlng | Fruit stipe length | fru | mm |
| fruit_length/FRUTlng | Fruit length | fru | mm |
| fruit_width/FRUTwid | Fruit width | fru | mm |
| valve_thickness/VALVtck | Fruit valve thickness | fru | mm |

## Figs.boxplot

Boxplots comparing *T. limae* and the Una population for each of the 17 morphological characters, generated with `morph_boxplots`. Files are named `boxplot_[character abbreviation].jpeg` (e.g. `boxplot_PETIlng.jpeg`).

## Figs.PCA

Principal component analyses of each character block, generated with `morph_pca`.

| File | Content |
|---|---|
| `PCA_[block].jpeg` | Ordination of specimens on the first two principal components |
| `PCA_panels_[block].jpeg` | Complementary PCA panels |
| `Dim1_contrib_variables_[block].jpeg` | Contribution of each character to the first principal component |
| `Dim2_contrib_variables_[block].jpeg` | Contribution of each character to the second principal component |

## Figs_PERMANOVA

PERMANOVA and PERMDISP tests of each character block, generated with `morph_permanova`.

| File | Content |
|---|---|
| `PERMANOVA_summary.xlsx` | Summary of all blocks (sample size, number of groups, PERMANOVA F, R² and p-value, PERMDISP F and p-value) |
| `PERMANOVA_[block].xlsx` | PERMANOVA results of each block (F, R² and p-value) |
| `PERMANOVA_ordination_[block].jpeg` | Ordination of specimens used in the test |
| `PERMDISP_boxplot_[block].jpeg` | Distances of specimens to their group centroid |

## Figs.bioclimaps

Climatic context of the specimens, based on WorldClim 2.1 variables.

| File | Content |
|---|---|
| `MAP_RASTER_PLOT.jpg` | (a) Map of the specimens over precipitation seasonality (BIO15, coefficient of variation), and (b) scatter plot of annual mean temperature (BIO1) against annual precipitation (BIO12) for each specimen |
| `PLOT_RASTER.jpg` | Scatter plot of BIO1 against BIO12 for each specimen (panel b of the previous figure) |

## Software

The matrix was compiled and all analyses were run in R version 4.6.1 (R Core Team 2026) with moRphoTaxa version 1.0.0.9000. The package, its dependencies and the full documentation of the pipeline are available at https://dboslab.github.io/moRphoTaxa-website/.

The files can be opened with free software. Spreadsheets (.xlsx) open in LibreOffice Calc and figures (.jpeg, .jpg) open in any image viewer.

## Data sources

- Specimen and occurrence records were retrieved from [JABOT](https://jabot.jbrj.gov.br/), [GBIF](https://www.gbif.org/), [speciesLink](https://specieslink.net/) and the [Herbário Virtual Reflora](https://reflora.jbrj.gov.br/reflora/herbarioVirtual/). These records are made available by the holding herbaria under the licenses set by each data provider. All morphological measurements were taken by the authors.
- Climatic variables were obtained from [WorldClim version 2.1](https://www.worldclim.org/) (Fick & Hijmans 2017), which is freely available for academic and non-commercial use. The original climatic layers are not redistributed here.

## References

- Calderón del Cid et al. (2026). refloraR.
- Cardoso (2025). barRoso.
- Cardoso et al. (2026). jabotR.
- Dornelas et al. (2026). moRphoTaxa. https://dboslab.github.io/moRphoTaxa-website/
- Fick, S. E. & Hijmans, R. J. (2017). WorldClim 2. New 1-km spatial resolution climate surfaces for global land areas. *International Journal of Climatology* 37, 4302–4315.
- Lima et al. (2023). plantR.
- R Core Team (2026). R. A language and environment for statistical computing. R Foundation for Statistical Computing, Vienna, Austria.

## License

The morphometric matrix and analysis outputs are released under the Creative Commons Attribution 4.0 International (CC BY 4.0) license. Specimen and occurrence fields retrieved from online repositories remain subject to the licenses set by each data provider.

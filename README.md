# Adopting Land-use Optimisation Models to achieve Spatial Sustainability

MSc thesis in Architectural Engineering, Alexandria University, 2021 to 2024.
**Sarah Mika'il Abdelghany.** Supervisors: Prof. Hany M. Ayad and Dr. Ingy ElCherif.

This repository documents the method and the results of the thesis. **It does not contain the code**, which is not publicly released and can be shown on request.

- **Interactive explorer of the optimised plans:** https://sarahabdelghany.github.io/docs/research/thesis.html#optimised-plans-brownfield-case-study
- **Thesis page with the method flowcharts:** https://sarahabdelghany.github.io/docs/research/thesis.html

![Existing land use and one optimised plan for the brownfield case study](figures/existing-and-optimised-plan.jpg)

## Contribution

- **A comprehensive measure of spatial sustainability.** The New Urban Agenda names spatial sustainability as a fourth pillar of sustainability. The thesis defines a single measure for it that combines accessibility, urban compactness and land-use suitability, and that is computed from the existing data of a city.
- **Planning rules as model constraints.** Official planning standards, bylaws and national policy are translated into quantitative metrics and into constraints on the optimisation: which land uses may change into which, and the smallest and largest area each class may take.
- **Real maps.** The model works on the parcels of two neighbourhoods in Alexandria, one brownfield and one greenfield, and the chain from GIS layers to optimised plans runs as one automated workflow.

## The Measure Of Spatial Sustainability

Three objectives, each built from sub-objectives with their own measurement.

| Objective | Sub-objective | Measurement |
|---|---|---|
| **Accessibility** | Job accessibility | Advanced potential accessibility measure |
| | Accessibility to healthcare and educational services | Advanced potential accessibility measure |
| | Accessibility to commercial and religious services | Contour accessibility measure |
| | Accessibility to open spaces | Contour accessibility measure, walking isochrone |
| | Accessibility to transit | Distance to closest facility |
| **Urban compactness** | Population density | Residential floor area ratio |
| | Density distribution | Gini coefficient |
| | Population clustering | Global Moran's index |
| | Land-use diversity | Entropy index |
| | Vertical mix | Number of uses per land unit |
| | Jobs distribution | Gini coefficient |
| | Jobs clustering and job-housing balance | Moran's index, global and local bivariate |
| **Land-use suitability** | Land unit area | Area ranges from planning regulations |
| | Distance to infrastructure | Highways, railways and high-voltage lines |
| | Distance to pollution | Distance to pollution sources |
| | Overall | Suitability score based on planning regulations |

Accessibility and urban compactness combine their sub-objectives by mean weighting.

## How One Objective Is Computed: Urban Compactness

| Step | Content |
|---|---|
| **Inputs** | Residential land-use area and total area; population per unit zone; job opportunities per unit zone; conceptualisation of spatial relationships; categories and number of mixed uses per unit zone; area of each land-use category |
| **Measures** | Gross density; Gini coefficient for the even distribution of population and of jobs; global Moran's I for the clustering of population and of jobs; local bivariate Moran's index for job-housing balance; vertical mixed uses; entropy index for horizontal mixed uses |
| **Combination** | Each measure is normalised, then the measures are weighted |
| **Result** | One urban compactness value for a land-use plan |

The other objectives follow the same pattern and are shown as flowcharts on the thesis page.

## The Optimisation

| Item | Setting |
|---|---|
| Algorithm | NSGA-II, a multi-objective evolutionary algorithm, run with CoMOLA |
| Objectives | Accessibility, land-use suitability, urban compactness |
| Constraints | Which land uses may change into which; minimum and maximum area of each land-use class, from the planning standards |
| Population and length | 100 individuals, 600 generations |
| Land-use map | Grid of 25 m cells; 1,278 cells grouped in 404 patches; 47 land-use classes |

## Results, Brownfield Case Study

The run returns 15 plans on the Pareto front. No plan meets every area standard, so each is reported with its surplus and its deficiency: the summed percentages by which land uses exceed their maximum area or fall short of their minimum area. The thesis shortlists five plans.

| Plan | Name in the thesis | Accessibility | Suitability | Compactness | Surplus | Deficiency | Cells changed |
|---|---|---|---|---|---|---|---|
| PS3 | Least deficiency | 6.53 | 883 | 0.577 | 33.1% | 24.2% | 130 |
| PS6 | Optimum suitability | 6.25 | 917 | 0.576 | 38.8% | 71.2% | 138 |
| PS8 | Optimum compactness | 1.19 | 885 | 0.580 | 544.9% | 91.1% | 155 |
| PS12 | Least surplus | 6.64 | 913 | 0.576 | 13.0% | 86.6% | 225 |
| PS15 | Optimum accessibility | 6.48 | 881 | 0.578 | 33.1% | 29.9% | 144 |

Objective values are those returned by the run; cells changed are counted against the existing land-use map of 1,278 cells. All 15 plans can be compared in the interactive explorer.

## Outputs

- Abdelghany, S. M., Ayad, H. M., & Elcherif, I. A. (2022). Sustainable Multi-objective Optimisation in Land-use Planning based on Non-dominated Sorting Genetic Algorithm NSGA-II: A Case Study in Alexandria, Egypt. *REAL CORP 2022*, Vienna.
- Oral presentation of the MSc research, IDS3GEO, 7th International Doctoral Seminar on Geodesy, Geoinformatics and Geospace, Zagreb, June 2024.
- Applied in practice in CO-CITIES, a project of UNDP and the General Organization for Physical Planning: https://sarahabdelghany.github.io/docs/research/cocities.html

## Credits And Rights

The objective functions and constraints were implemented in Python with a software engineer. Planning standards and base data: General Organization for Physical Planning (GOPP), Egypt.

All rights reserved. The text, tables and figure in this repository may not be reused without permission.

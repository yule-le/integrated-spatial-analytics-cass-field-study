# Integrated Spatial Analytics of the Cass Field Study

This project reframes a Cass field-study report as one integrated geospatial analytics case study. It combines `10` GPS trajectories, field temperature observations, and drone imagery into three connected workflows: movement analysis, surface interpolation, and land-cover classification.

The investigation moves from route quality checks and stop detection, to soil-temperature surface modeling, to object-based image classification. The result is a compact example of how multiple spatial data types can be processed into one coherent field-site interpretation rather than presented as separate exercises.

## Why This Project Matters

Field investigations often collect multiple spatial data types that are useful on their own but more valuable when interpreted together. This project shows how trajectory data, point-based temperature measurements, and drone imagery can be processed as complementary spatial evidence to understand movement, environmental variation, and land-cover structure within the same study area.

## Project Highlights

- Integrated three spatial workflows into one field-study analysis rather than treating them as disconnected exercises
- Processed `10` GPS trajectories with different recording intervals, route lengths, and stop patterns
- Measured a maximum recorded elevation of `940.38 m` from the GPX datasets
- Detected `49` total stops across the trajectories and identified the longest stop outside Cass Station
- Evaluated temporal consistency in GPS logging through time-delta analysis and duplicate-track screening
- Compared interpolation approaches for temperature surface generation using field observations
- Built a drone-image land-cover classification workflow and compared pixel-based and object-based methods
- Selected supervised object-based classification with SVM as the preferred final mapping approach

## Analytical Workflows

### 1. GPS Trajectory Analysis

The movement-analysis workflow focused on cleaning and summarizing GPX tracks collected during the Cass field trip. From the report, this included trajectory timing, distances, stop detection, elevation summaries, time-delta variation, and checking for potentially duplicated tracks.

Key technical elements:

- GPX import and timestamp handling
- Comparison of recording resolutions across devices
- Trajectory summary statistics
- Maximum elevation extraction
- Stop detection outside Cass Station
- Time-delta variability analysis
- Duplicate-trajectory screening through temporal and spatial comparison

Representative findings:

- `10` GPS trajectories were analyzed
- `49` stops were detected across the dataset
- GPX files `A`, `C`, and `E` showed no eligible stops under the detection rules
- The longest stop outside Cass Station occurred in trajectory `J` with a duration of `2723 s`
- Trajectories `C` and `H` showed the most unstable time intervals
- Trajectories `B` and `D` were flagged as potentially duplicated due to matching temporal resolution and overlapping paths

### 2. Temperature Interpolation

The temperature-analysis workflow focused on building spatial surfaces from point observations collected during the field study. The report positions interpolation as a way to estimate environmental variation across the study area rather than only at sampled locations.

Key technical elements:

- Spatial interpolation of field temperature observations
- Comparative evaluation of interpolation algorithms
- Map-based interpretation of resulting temperature surfaces
- Error-aware discussion of interpolation choice

Portfolio framing:

This component shows practical environmental surface modeling within a field setting, where sparse observations need to be turned into continuous spatial estimates that are interpretable and mappable.

### 3. Drone Imagery Classification

The remote-sensing workflow focused on classifying drone imagery of the Cass field site into meaningful land-cover categories. The report compares supervised and unsupervised classification, pixel-based and object-based approaches, and explains why GEOBIA-style analysis is more appropriate for ultra-high-resolution drone imagery.

Key technical elements:

- High-resolution drone image interpretation
- Comparison of supervised vs unsupervised classification logic
- Comparison of pixel-based vs object-based image analysis
- SVM-based supervised classification
- Post-processing to correct obvious misclassifications

Representative findings:

- Drone imagery was treated as ultra-high-resolution spatial data suitable for object-based analysis
- Pixel-based classification produced more fragmented output and visible salt-and-pepper noise
- Object-based classification produced more spatially coherent land-cover patches
- SVM was selected because it performs well with limited training samples and high-dimensional imagery
- Post-processing improved visible misclassification issues such as confusion between houses, grassland, roads, bare land, and shadows

## Example Outputs & Insights

### GPS Trajectory Quality and Route Consistency

![GPS trajectories colored by time delta](images/gps-time-delta-trajectories.png)

### What It Shows

A figure from the report showing how time delta changes the apparent geometry of the routes. High time-delta trajectories appear more linear and fragmented, while lower-interval tracks preserve more route detail.

### Key Insight

Movement data quality varied substantially by device and logging interval, so timing diagnostics and duplicate-track screening were necessary before interpreting route behavior. The clearest issues were unstable time deltas in trajectories `C` and `H`, and near-duplicate paths in trajectories `B` and `D`.

### Soil Temperature Interpolation Comparison

![Natural Neighbor interpolation map](images/temperature-natural-neighbor.png)

![IDW interpolation map](images/temperature-idw.png)

### What It Shows

The two interpolation maps produced from field temperature observations. The report compared `Natural Neighbor` against `IDW (power = 2)` using both map interpretation and leave-one-out cross-validation.

### Key Insight

Interpolation choice materially changed the surface behavior. `IDW` outperformed `Natural Neighbor` in both `MAE` (`1.9700` vs `2.2938`) and `RMSE` (`2.7985` vs `3.3703`), while also supporting full boundary coverage beyond the convex hull of sample points.

### Drone Imagery Classification Workflow

![Cass landcover classification map](images/cass-landcover-classification.png)

### What It Shows

The final land-cover classification map derived from the Cass drone image, showing built-up areas, roads, forest, grassland, and water across the study extent.

### Key Insight

For ultra-high-resolution imagery, object-based classification produced more spatially coherent land-cover patches than pixel-based classification. The final workflow used supervised `SVM` classification because the dataset was small and spectrally rich, and then applied post-processing to correct visible spectral confusions.

## Workflow

```mermaid
flowchart LR
    A[Field Data Collection]
    B[GPS Trajectory Processing]
    C[Temperature Surface Interpolation]
    D[Drone Imagery Classification]
    E[Map Production and Validation]
    F[Integrated Spatial Interpretation]

    A --> B
    A --> C
    A --> D
    B --> E
    C --> E
    D --> E
    E --> F
```

High-level workflow:

1. Collect GPS, temperature, and drone-image data during the Cass field study
2. Process and summarize GPS trajectories, stop patterns, and timing consistency
3. Interpolate temperature observations into continuous spatial surfaces
4. Classify drone imagery into land-cover categories using supervised object-based methods
5. Validate, compare, and interpret outputs across the three workflows
6. Combine findings into one integrated spatial analysis of the field site

## Tech Stack

| Category | Tools / Methods |
| --- | --- |
| Movement Analysis | GPX processing, stop detection, time-delta analysis |
| Spatial Modeling | Interpolation methods, surface comparison |
| Remote Sensing | Supervised classification, object-based image analysis, SVM |
| Mapping | Static cartographic outputs |

## Repository Structure

```text
integrated-spatial-analytics-cass-field-study/
|-- README.md
|-- images/
|-- notebooks/
`-- requirements.txt
```

## Reproducibility

This portfolio version is intentionally framed as a single geospatial investigation rather than a sequence of separate assignments. It focuses on methods, implementation choices, visual communication, and findings extracted from the original report materials. The repository does not include the original GIS project files, but it preserves the analytical logic, key outputs, and project positioning in a recruiter-friendly format.

# Cytosplore GradientSurfer

<img width="1920" height="1121" alt="gradientSurferTitle" src="images/gradientSurferTitle.png" />


## Overview

Cytosplore GradientSurfer is a ManiVault view for comparing spatial gene-expression gradients across datasets. Its workflow centers on two point datasets and their embedding and cluster data, with linked views and data-preparation tools for exploring genes and cell groups.

<img width="1405" height="1036" alt="gradientSurferWorkflow" src="images/gradientSurferWorkflow.png" />

_Visualizing conserved spatial gene expression gradients with Gradient Surfer. The module provides a unified framework for comparing continuous spatial expression patterns across morphologically distinct species and datasets through an interactive swipe. The interface supports the simultaneous alignment and comparison of expression profiles for genes such as CNR1 (a) and TESPA1 (b) across human, macaque, and marmoset brain slices. For developmental studies, the system enables the identification of conserved patterns for genes such as Dlk1 (c) across multiple embryo datasets. Gradient Surfer facilitates dynamic interaction by allowing users to switch between genes, cell types, and species to view spatial expression gradients within a single interface._

## Repositories

GradientSurfer combines project-specific components with shared ManiVault components.

### Components developed for Cytosplore GradientSurfer

| Repository | Role | Code Contributors |
| --- | --- | :---: |
| [GradientSurferPlugin](https://github.com/ManiVaultStudio/GradientSurferPlugin) | Main view for comparing expression data from two datasets. | [![Contributors](https://contrib.rocks/image?repo=ManiVaultStudio/GradientSurferPlugin&columns=6)](https://github.com/ManiVaultStudio/GradientSurferPlugin/graphs/contributors) |
| [GradientSurferTransformationPlugin](https://github.com/ManiVaultStudio/GradientSurferTransformationPlugin) | Prepares input data with transformations such as subsampling and normalization. | [![Contributors](https://contrib.rocks/image?repo=ManiVaultStudio/GradientSurferTransformationPlugin&columns=6)](https://github.com/ManiVaultStudio/GradientSurferTransformationPlugin/graphs/contributors) |
| [LinePlotViewPlugin](https://github.com/ManiVaultStudio/LinePlotViewPlugin) | Adds the line-chart view used to inspect expression values along a selected dimension. | [![Contributors](https://contrib.rocks/image?repo=ManiVaultStudio/LinePlotViewPlugin&columns=6)](https://github.com/ManiVaultStudio/LinePlotViewPlugin/graphs/contributors) |

### Reused ManiVault components

| Repository | Role | Code Contributors |
| --- | --- | :---: |
| [ManiVault Core](https://github.com/ManiVaultStudio/core.git) | Hosts plugins and provides dataset, view, and action APIs. | [![Contributors](https://contrib.rocks/image?repo=ManiVaultStudio/core&columns=6)](https://github.com/ManiVaultStudio/core/graphs/contributors) |
| [Scatterplot Plugin](https://github.com/ManiVaultStudio/Scatterplot.git) | Provides linked scatterplot views for point datasets. | [![Contributors](https://contrib.rocks/image?repo=ManiVaultStudio/Scatterplot&columns=6)](https://github.com/ManiVaultStudio/Scatterplot/graphs/contributors) |
| [PcaPlugin](https://github.com/ManiVaultStudio/PcaPlugin) | Provides the PCA Analysis plugin that GradientSurfer requests at runtime to compute PCA outputs; install it to use the PCA-based workflow. | [![Contributors](https://contrib.rocks/image?repo=ManiVaultStudio/PcaPlugin&columns=6)](https://github.com/ManiVaultStudio/PcaPlugin/graphs/contributors) |

## Installers

Installer executable is available from the [Cytosplore Viewer website](https://viewer.cytosplore.org/#get).

## Publications

**November 2026 · Cell · Research Article**

### [Spatial transcriptomics reveals molecular organization of human and nonhuman primate basal ganglia](https://doi.org/10.1016/j.cell.2026.10.023)

---

**October 2025 · VCBM · Poster**

### [Cytosplore Gradient Surfer: Comparative Visual Analysis of Spatial Gene Expression Gradients Across Datasets](https://conferences.eg.org/vcbm2025/wp-content/uploads/sites/26/2025/09/Cytosplore-Gradient-Surfer-Comparative-Visual-Analysis-of-Spatial-Gene-Expression-Gradients-Across-Datasets.pdf)

## Development resources

These resources support the full development workflow: the tutorial walks through comparing spatial expression gradients; the plugin guides explain how the main view, data transformations, and line-plot view are built and connected to ManiVault; and the sample projects provide ready-made workspaces to inspect or run. They are useful when setting up a development environment, reproducing an example analysis, or changing how the plugins work together.

- [GradientSurfer tutorial](https://www.manivault.studio/tutorials/cytosplore-gradient-surfer/): guided walkthrough of the spatial-gradient comparison workflow.
- [ManiVault Core](https://github.com/ManiVaultStudio/core#readme): application framework and development setup.
- [GradientSurferPlugin README](https://github.com/ManiVaultStudio/GradientSurferPlugin#readme): main comparison view, its analysis workflow, dependencies, and build instructions.
- [GradientSurferTransformationPlugin README](https://github.com/ManiVaultStudio/GradientSurferTransformationPlugin#readme): data-preparation operations and their input requirements.
- [LinePlotViewPlugin README](https://github.com/ManiVaultStudio/LinePlotViewPlugin#readme): line-chart view, settings, and build requirements.
- [GradientSurfer sample projects](https://github.com/ManiVaultStudio/GradientSurferPlugin/tree/main/sample_projects): example workspaces for inspecting or running the viewer workflow.

## News coverage

- [TU Delft and LUMC contribute to the largest brain atlas ever created: first results published](https://www.tudelft.nl/en/2026/tu-delft/tu-delft-and-lumc-contribute-to-the-largest-brain-atlas-ever-created-first-results-published-1)
- [Medical Delta research helps navigate millions of brain cells](https://www.medicaldelta.nl/en/news/medical-delta-research-helps-navigate-millions-of-brain-cells)
- [Helping to build the largest brain atlas ever: reducing an ocean of search options to the size of a bath](https://www.medicaldelta.nl/en/news/helping-to-build-the-largest-brain-atlas-ever-we-re-reducing-an-ocean-of-search-options-to-the-size-of-a-bath)
- [Report Medical Delta Café](https://www.medicaldelta.nl/en/news/report-medical-delta-cafe-from-biological-profiles-to-brain-atlas-the-future-of-precision-diagnostics)
- [TU Delft and LUMC contribute to the largest brain atlas ever created](https://www.medicaldelta.nl/en/news/report-medical-delta-cafe-from-biological-profiles-to-brain-atlas-the-future-of-precision-diagnostics)
- [Search the brain better than ever thanks to software](https://www.nrc.nl/nieuws/2026/11/19/beter-dan-ooit-het-brein-doorzoeken-dankzij-software-van-delftse-onderzoekers-a4941645)

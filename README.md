# Cytosplore GradientSurfer

[![Installer: Download](https://img.shields.io/badge/Installer-Download-298646?style=flat-square)](https://viewer.cytosplore.org/#get) [![Tutorial: GradientSurfer](https://img.shields.io/badge/Tutorial-GradientSurfer-007ec6?style=flat-square)](https://www.manivault.studio/tutorials/cytosplore-gradient-surfer/) [![Paper: Cell 2026](https://img.shields.io/badge/Paper-Cell%202026-7052a3?style=flat-square)](https://doi.org/10.1016/j.cell.2026.10.023)

[![Cytosplore: Website](https://img.shields.io/badge/Cytosplore-Website-007ec6?style=flat-square)](https://viewer.cytosplore.org/) [![Powered by: ManiVault Studio](https://img.shields.io/badge/Powered%20by-ManiVault%20Studio-333333?style=flat-square)](https://www.manivault.studio/) [![ManiVault Studio: Source code](https://img.shields.io/badge/ManiVault%20Studio-Source%20code-555555?style=flat-square&logo=github&logoColor=white)](https://github.com/ManiVaultStudio/core)

<p align="center">
  <a href="#overview">Overview</a> ·
  <a href="#installers">Installers</a> ·
  <a href="#publications">Publications</a> ·
  <a href="#repositories">Repositories</a> ·
  <a href="#development-resources">Development</a> ·
  <a href="#news-coverage">News</a>
</p>

<img width="1920" height="1121" alt="gradientSurferTitle" src="images/gradientSurferTitle.png" />

## Overview

Cytosplore GradientSurfer is a ManiVault view for comparing spatial gene-expression gradients across datasets. Its workflow centers on two point datasets and their embedding and cluster data, with linked views and data-preparation tools for exploring genes and cell groups.

**Key capabilities:**

- Comparative spatial gene-expression gradients
- Interactive swipe across aligned datasets
- Linked gene and cell-type exploration

### Analysis workflow

<a href="images/gradientSurferWorkflow.png"><img width="1405" height="1036" alt="GradientSurfer scientific analysis workflow" src="images/gradientSurferWorkflow.png" /></a>

[Open full-size workflow figure](images/gradientSurferWorkflow.png)

<details open>
<summary><strong>Workflow description</strong></summary>

_Visualizing conserved spatial gene expression gradients with Gradient Surfer. The module provides a unified framework for comparing continuous spatial expression patterns across morphologically distinct species and datasets through an interactive swipe. The interface supports the simultaneous alignment and comparison of expression profiles for genes such as CNR1 (a) and TESPA1 (b) across human, macaque, and marmoset brain slices. For developmental studies, the system enables the identification of conserved patterns for genes such as Dlk1 (c) across multiple embryo datasets. Gradient Surfer facilitates dynamic interaction by allowing users to switch between genes, cell types, and species to view spatial expression gradients within a single interface._

</details>

## Installers

> [!NOTE]
> Prebuilt installers are available from the [Cytosplore Viewer website](https://viewer.cytosplore.org/#get).

**[Download the installer](https://viewer.cytosplore.org/#get)** · **[Follow the GradientSurfer tutorial](https://www.manivault.studio/tutorials/cytosplore-gradient-surfer/)**

For a development setup, see the [component repositories](#repositories) and [development resources](#development-resources).

## Publications

**November 2026 · Cell · Research Article**

### [Spatial transcriptomics reveals molecular organization of human and nonhuman primate basal ganglia](https://doi.org/10.1016/j.cell.2026.10.023)

[![DOI: 10.1016/j.cell.2026.10.023](https://img.shields.io/badge/DOI-10.1016%2Fj.cell.2026.10.023-007ec6?style=flat-square)](https://doi.org/10.1016/j.cell.2026.10.023)

---

**October 2025 · VCBM · Poster**

### [Cytosplore Gradient Surfer: Comparative Visual Analysis of Spatial Gene Expression Gradients Across Datasets](https://conferences.eg.org/vcbm2025/wp-content/uploads/sites/26/2025/09/Cytosplore-Gradient-Surfer-Comparative-Visual-Analysis-of-Spatial-Gene-Expression-Gradients-Across-Datasets.pdf)

[![Venue: VCBM](https://img.shields.io/badge/Venue-VCBM-35628c?style=flat-square)](https://conferences.eg.org/vcbm2025/wp-content/uploads/sites/26/2025/09/Cytosplore-Gradient-Surfer-Comparative-Visual-Analysis-of-Spatial-Gene-Expression-Gradients-Across-Datasets.pdf) [![Poster: PDF](https://img.shields.io/badge/Poster-PDF-007ec6?style=flat-square)](https://conferences.eg.org/vcbm2025/wp-content/uploads/sites/26/2025/09/Cytosplore-Gradient-Surfer-Comparative-Visual-Analysis-of-Spatial-Gene-Expression-Gradients-Across-Datasets.pdf)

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
| [ManiVault Studio source code](https://github.com/ManiVaultStudio/core) | Hosts plugins and provides dataset, view, and action APIs. | [![Contributors](https://contrib.rocks/image?repo=ManiVaultStudio/core&columns=6)](https://github.com/ManiVaultStudio/core/graphs/contributors) |
| [Scatterplot Plugin](https://github.com/ManiVaultStudio/Scatterplot.git) | Provides linked scatterplot views for point datasets. | [![Contributors](https://contrib.rocks/image?repo=ManiVaultStudio/Scatterplot&columns=6)](https://github.com/ManiVaultStudio/Scatterplot/graphs/contributors) |
| [PcaPlugin](https://github.com/ManiVaultStudio/PcaPlugin) | Provides the PCA Analysis plugin that GradientSurfer requests at runtime to compute PCA outputs; install it to use the PCA-based workflow. | [![Contributors](https://contrib.rocks/image?repo=ManiVaultStudio/PcaPlugin&columns=6)](https://github.com/ManiVaultStudio/PcaPlugin/graphs/contributors) |

*Select a contributor image to open the corresponding repository’s contributor history.*

## Development resources

These resources support the full development workflow: the tutorial walks through comparing spatial expression gradients; the plugin guides explain how the main view, data transformations, and line-plot view are built and connected to ManiVault; and the sample projects provide ready-made workspaces to inspect or run. They are useful when setting up a development environment, reproducing an example analysis, or changing how the plugins work together.

- [GradientSurfer tutorial](https://www.manivault.studio/tutorials/cytosplore-gradient-surfer/): guided walkthrough of the spatial-gradient comparison workflow.
- [ManiVault Studio website](https://www.manivault.studio/): framework overview, tutorials, and development resources.
- [ManiVault Studio source code](https://github.com/ManiVaultStudio/core#readme): application framework and development setup.
- [GradientSurferPlugin README](https://github.com/ManiVaultStudio/GradientSurferPlugin#readme): main comparison view, its analysis workflow, dependencies, and build instructions.
- [GradientSurferTransformationPlugin README](https://github.com/ManiVaultStudio/GradientSurferTransformationPlugin#readme): data-preparation operations and their input requirements.
- [LinePlotViewPlugin README](https://github.com/ManiVaultStudio/LinePlotViewPlugin#readme): line-chart view, settings, and build requirements.
- [GradientSurfer sample projects](https://github.com/ManiVaultStudio/GradientSurferPlugin/tree/main/sample_projects): example workspaces for inspecting or running the viewer workflow.
- [GradientSurfer blog post](https://sbvis.github.io/project_blogs/?post=gradient-surfer): system design process description.

## News coverage

- [TU Delft and LUMC contribute to the largest brain atlas ever created: first results published](https://www.tudelft.nl/en/2026/tu-delft/tu-delft-and-lumc-contribute-to-the-largest-brain-atlas-ever-created-first-results-published-1)
- [Medical Delta research helps navigate millions of brain cells](https://www.medicaldelta.nl/en/news/medical-delta-research-helps-navigate-millions-of-brain-cells)
- [Helping to build the largest brain atlas ever: reducing an ocean of search options to the size of a bath](https://www.medicaldelta.nl/en/news/helping-to-build-the-largest-brain-atlas-ever-we-re-reducing-an-ocean-of-search-options-to-the-size-of-a-bath)
- [Report Medical Delta Café](https://www.medicaldelta.nl/en/news/report-medical-delta-cafe-from-biological-profiles-to-brain-atlas-the-future-of-precision-diagnostics)
- [TU Delft and LUMC contribute to the largest brain atlas ever created](https://sciencebusiness.net/network-updates/tu-delft-and-lumc-contribute-largest-brain-atlas-ever-created)
- [Search the brain better than ever thanks to software](https://www.nrc.nl/nieuws/2026/11/19/beter-dan-ooit-het-brein-doorzoeken-dankzij-software-van-delftse-onderzoekers-a4941645)

## Cytosplore Viewer ecosystem

**Related viewers:** [EvoViewer](https://www.manivault.studio/tutorials/cytosplore-evoviewer) · [Simian Viewer](https://www.manivault.studio/tutorials/cytosplore-simianviewer) · [ATAC Viewer](https://www.manivault.studio/tutorials/cytosplore-atacviewer/)

[All Cytosplore Viewer projects](https://viewer.cytosplore.org/projects/)

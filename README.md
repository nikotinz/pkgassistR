# pkgassistR

**A Shiny/RAG framework for natural-language help for statistical R packages**

This repository contains a proposal to the R Consortium Infrastructure Steering Committee (ISC) for developing **pkgassistR**, reusable R infrastructure for building package-specific natural-language assistants.

The aim of the project is to help users move more quickly from a clinical or scientific question towards a correct first implementation in R. Many statistical packages already contain useful methods, help pages, examples, vignettes, tutorials, and websites, but users may not know the package terminology or what to search for. `pkgassistR` will provide a Shiny-based interface where users can ask questions in ordinary language and receive answers with citations to retrieved package materials.

The project is not intended to replace documentation, statistical training, or expert review. Its usefulness will depend on the quality of the materials available for each package. Better package documentation, examples, and tutorials should lead to better assistant outputs.

The first full implementation will use the `MAMS` package as the minimum milestone. The design will also be checked against `survivalMPL` and `onlineFDR` as additional motivating examples, so that the framework is not over-fitted to one package.
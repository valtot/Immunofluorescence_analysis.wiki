# Immunofluorescence analysis toolkit
This repository contains MATLAB tools for quantitative analysis of microscopy images.
Specifically, it contains functions, classes, and scripts to quantify immunofluorescence staining for specific cells and structures.
Although this code has been optimized for the needs of a Neuroscience lab, it can in principle support a larger variety of use cases.

The measurements currently under development are the following:
* Cell density/numerosity
* Single-cell intensity
* Colocalization of different staining methods on the same tissue (Up to 3)

## Requirements
The code has been written and validated in Matlab 2022b.
Some of the functions require additional Matlab packages:
* Computer Vision Toolbox
* Curve Fitting Toolbox
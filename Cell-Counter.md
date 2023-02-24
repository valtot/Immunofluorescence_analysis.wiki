Various techniques can be used for counting cells on histological preparations. For small datasets, cell counting can be done manually by locating their position in the image using suitable tools. However, for large datasets, automated cell counting strategies should be considered.

Simple computer vision techniques can address the task of cell counting for staining methods that target objects with low morphological variability. For highly heterogeneous objects, more advanced methods such as deep learning models are available. For example, consider the case of Perineuronal Nets and PV Cells, where counting can be performed using a pre-trained [deep learning model](https://github.com/ciampluca/counting_perineuronal_nets).

This repository offers a user-friendly graphical user interface (GUI) for cell counting, which provides the option to either manually count cells or improve the results of automated counting algorithms. Additionally, it includes a basic computer vision algorithm that accurately identifies regular objects and performs well for most typical use cases. 

To use this GUI run the `launchCellCounter.m` script. This will open an interactive figure and a control panel.

# The GUI
![image](https://user-images.githubusercontent.com/64209814/221218319-484c821b-b806-47f7-a61e-c9c318d3252d.png)

The main figure is represented by the GUI on which counting can be performed. In this figure, the experimental image can be loaded by using the control panel (see below). The GUI allows two modes: **explore** and **count**. In the explore modality, the user can navigate the image, zooming in areas of interest to count more easily. In the count modality, movements of the field of view are blocked and cells can be counted by left-clicking on the image (this will add a red marker) or removed by right-clicking in the proximity of a cell. Switching between the two modalities can be done by pressing the spacebar. The T keyboard shortcut allows to toggle the red markers and visually inspect the image.

# The control panel
![image](https://user-images.githubusercontent.com/64209814/221220327-be93e9f5-61ab-4f0a-95c1-df1b4664bf65.png)

The control panel contains the commands to interact with the GUI. 
## Load the image
The *Load image* allows the selection of the experimental image. Note that this code only supports counting on grayscale images, so if you choose an EGB image it will be converted to grayscale. The file formats supported are the same as MATLAB built-in `imread` function. Image brightness can be adjusted by the dedicated bottom panel.

## Managing counts
The `Cell Count` panel contains the buttons to actually manage the results of cell counts. If you have performed the count manually, you can just save the positions of your red markers in a `CSV` file by pushing the `Save Cell Count to CSV` button (a window will open to allow you to choose the saving path).

If you already have a `CSV` file containing the output of an automated counting procedure, you can load it using the  `Load from CSV` button. Note that for a proper upload, this file must contain two columns with headers X' and 'Y', respectively.

## Automatic cell count
The `Auto Count Cells` button proposes a preliminary automated count by using functions published and accurately described in [this preprint](https://www.biorxiv.org/content/10.1101/781880v1) (check out also the [source code](https://github.com/cicconet/RiffleShuffle)). This count can be refined manually.

Automated count requires setting some parameters, approximating the 'cell size', the 'brightness' and the 'roundness' of the cells. The cell size can be also estimated by pressing the `measure` button. This will open a new GUI where users can compute the cell size parameter for by drawing a rectangle around a few cells. After measuring the dimension of a few example cells, close the measurement GUI and write the estimated dimension in the dedicated field. Then press the `Auto Count Cells` button.

## Selecting a ROI
If you are interested only in a portion of the image (e.g. a specific anatomic area), you can draw a ROI on the image and compute a mask specifying which part of the image are relevant for you analysis. You can draw a rotatable and resizable rectangular ROI by pressing R, and convert it into a mask with the Enter key. 

You may also want to save the ROI to reuse the same area on multiple images and reload it on a different counting session with the `Save ROI` and `Load ROI` buttons. If you load an ROI, however, this will not be editable but can be rotated and translated. ROIs are saved as `.mat` files.

You can also upload a mask you saved in a previous session (this is the typical case of counting on multiple imaging channels) using the `Load Mask` button. Masks are saved as `PNG` images and are used for the analysis. On the other hand, saving the ROI can be useful for counting but is not relevant for the analysis.








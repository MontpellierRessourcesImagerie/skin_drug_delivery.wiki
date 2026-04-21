The tools allow to measure the penetration depth of a fluorescently stained molecule into the skin.

<img width="256" height="256" alt="image" src="https://github.com/user-attachments/assets/2277097a-3270-4a82-b281-a1696971b646" />
<img height="256" alt="image" src="https://github.com/user-attachments/assets/357e79bd-934e-4ed0-9727-3bf7e0db9f3a" />

# Getting Started

You must have [morpholibj](https://imagej.net/plugins/morpholibj#installation) installed.

Save the file [skin_drug_delivery.ijm](https://raw.githubusercontent.com/MontpellierRessourcesImagerie/skin_drug_delivery/refs/heads/main/skin_drug_delivery.ijm) into the folder ``macros/toolsets`` of your FIJI-installation. Select the toolset ``skin_drug_delivery`` from the ``>>``-button. 

<img width="294" height="33" alt="image" src="https://github.com/user-attachments/assets/1ab283bf-d805-4f5d-b7ad-9d6681beda9b" />

Press the ``Install or Update Tool``-button (a cloud with a downwards arrow). The first time you do this, the updater/installer will be downloaded. When the download is finished, restart FIJI and press the ``Install or Update Tool``-button again. A dialog showing the available versions on github will be displayed.

<img width="228" height="189" alt="image" src="https://github.com/user-attachments/assets/099794de-2df0-4fd0-b426-17eda8687cbd" />

Press ok and after the installation finished, restart FIJI.

# Overview

<img width="294" height="33" alt="image" src="https://github.com/user-attachments/assets/1ab283bf-d805-4f5d-b7ad-9d6681beda9b" />

 - the first button opens this help page
 - the `i`-button runs the analysis on the current image
 - the `b`-button runs the batch analysis on all images in a folder and its direct subfolders
 - the `c`-button allows to manually correct the the segmentation result of an analysis
 - the `u`-button updates the corrected segmentation of a layer
 - the `o`-button allows to reopen the original input image after a manual correction
 - the `r`-button re-measures and corrects the measurement tables after a manual correction
 - the downwards arrow menu button allows to download a small dataset and to open the images from the dataset
 - a right click on a button opens the options-dialog of the tool, if the tool has options

# How to cite the tool

Please use the Research Resource Identifier: Skin Drug Delivery, RRID:SCR_028308

or the DOI: [10.5281/zenodo.19661271](https://doi.org/10.5281/zenodo.19661271)

# Usage

## Step 1: Run the tool manually

The input images are supposed to be z-stacks with 3 channels: nuclei, signal of interest, brightfield. The order of the channels can be adapted in the [options](https://github.com/MontpellierRessourcesImagerie/skin_drug_delivery/wiki#analyze-image-tool).

Run the analysis manually on some images to verify that you get the expected results. If necessary, adapt the [options](https://github.com/MontpellierRessourcesImagerie/skin_drug_delivery/wiki#analyze-image-tool). Open an image and press the ``i``-button. Right-click on the ``i``-button to change the options. Check the ``remove holes``-option to remove holes in the skin from the analysis. The holes are segmented using a labkit-classifier. 

### Tip: Create your own classifier

The classifier is installed in the folder ``plugins/skin_drug_delivery`` of your FIJI installation. You can replace the classifier by another. The classifier must predict 2 classes 0 (tissue) and 1 (holes). The input is supposed to be a 2D brightfield, 32-bit image of the skin, which has been normalized by subtracting the mean and dividing by the standard deviation.

## Step 2: Apply the batch-analysis to your images

Run the batch-analysis by pressing the ``b``-button. Select the path to the root folder in the file dialog. Your images should be organized in one subfolder per condition.

<img width="160" height="141" alt="image" src="https://github.com/user-attachments/assets/f3067d63-2d8c-4403-be55-01473a35c3a4" />

You might need to change the image file extension in the [options](https://github.com/MontpellierRessourcesImagerie/skin_drug_delivery/wiki#batch-analyze-images-tool).

## Step 3: Check the results of the batch analysis

The batch processing will write one spreadsheet file ``results.xls`` with the global measurements of the skin layers into the folder of each condition. It will also write one spreadsheet file per skin layer, which contains the mean-intensity of the signal per depth. 

To allow you to control what has been measured, a subfolder images is created in the folder for each condition. It contains 3 images for each input image. 

<img width="373" height="292" alt="image" src="https://github.com/user-attachments/assets/b69ddaa3-db81-4d0b-acff-925c2597573d" />

 - The rgb-image (.png), allows to preview the results without having to open the images. 
 - The tif-image allows to check the result in more detail, when opened in FIJI. It is also the basis for correcting the segmentation manually. 
 - The plot-image, displays the mean-intensity per depth for the 3 skin-layers.

### Caveat: The combined plot is not exact

The plot combining the mean-intensity per depth of the 3 skin layers is not exact with respect to the depth, however it allows to quickly understand the penetration as a whole and can also hint to eventual segmentation problems. The problem is that since the fronts of the different skin layers are not parallel to each other, the depths into the skin is not exactly correct for the epidermis and dermis. 

You can easily create individual plots from the tables or spreadsheets of the mean-intensity per depth measurements, using either FIJI or your favourite spreadsheet software.

## Step 4: Manual Corrections

If the segmentation is not correct, you can correct it manually. Open the tif-file from the ``images``-subfolder and press the ``c``-button. This will export the ROIs of the 3 skin-layers into the ROI-manager and automatically activate the selection brush tool.

<img width="785" height="595" alt="image" src="https://github.com/user-attachments/assets/73588f73-1a69-490c-b6ee-7bf6745cffb7" />

Select the layer you want to correct in the ROI-manager and use the (already selected) brush-tool to correct the ROI. Pushing the border from the inside with the brush tool, will make the roi smaller, pushing it from the outside will make it bigger. Note that if you are correcting the border between two skin layers, you must always correct the layer for which you need to add to the ROI. Pressing the ``u``-button will then automatically modify the ROIs of both layers. After each correction of a ROI, you need to push the ``u``-button from the toolset, do not use the ``update``-button of the ROI-manager.

<img width="500" alt="image" src="https://github.com/user-attachments/assets/30382224-a5af-4657-b0f7-4a64560758b8" />

### Tip: Adding holes

You can also correct holes. If you need start a new hole, use the brush tool, while holding down the ``alt``-key.

### Tip: Changing the brush size

If you need to work finer details, you can adjust the brush size by double-clicking on the brush tool-button in the toolbar (the second from the left in the standard tools).

## Step 5 - Re-measuring

Press the ``r``-button on the toolset to re-analyze the zones based on your previous corrections. The measurements of the image in the ``results.xls`` file, the 3 spreadsheet files for the mean-intensity by depth, the control images and the plot will be re-written with the new measurements based on the corrected skin layers.

# Results

## Summary Measurements per Layer

<img width="1391" height="338" alt="image" src="https://github.com/user-attachments/assets/5a72a415-f518-40b7-9d27-012d3745224e" />

<dl>
 <dt>Area</dt>
    <dd>The area occupied by the layer of the skin. The unit is the same as the unit for the pixel size in the original image (for example µm).  
    </dd>
    <dt>Mean</dt>
    <dd>The mean intensity of the signal channel in the layer of the skin. The mean intensity is measured after a background correction is applied. The background correction subtracts the mean background intensity from the image.
    </dd>
    <dt>Depth</dt>
    <dd> The penetration depth into the skin-layer. This is measured as the depth up to which the mean intensity remains above the threshold-value. To diminish the influence of noise and other variations, a function is fit to the graph of the mean intensity per depth, before the depth is determined.
    </dd>
    <dt>%Depth</dt>
    <dd>The penetration depth expressed as a percentage of  the maximal possible penetration, i.e. the (maximum) thickness of the layer.
    </dd>
    <dt>Max. Depth</dt>
    <dd>The maximal possible penetration depth of the layer (its thickness).
   </dd>
    <dt>Threshold</dt>
    <dd>The threshold value of the mean intensity, that has been used to determine the penetration depth.
   </dd>
</dl>

 

# Options

## Analyze Image Tool 

<img width="292" height="465" alt="image" src="https://github.com/user-attachments/assets/33fb4301-378e-45ec-a8fa-2ea6b88640e4" />

<dl>
 <dt>
     nuclei channel
 </dt> 
 <dd>
     The number of the channel containing the stained nuclei (DAPI).
 </dd>
 <dt>
     signal channel
 </dt>
 <dd>
    The number of the channel containing the signal to be measured.
 </dd>
 <dt>
     brightfield channel
 </dt>
 <dd>
    The number of the brightfield channel (used to segment the stratum corneum).
 </dd>
 <dt>
     erosion radius
 </dt>
 <dd>
    The tool subtracts the mean background from the signal channel. The background is determined as the zone that is not inside of the skin. To make sure that the value is measured in the background only the inverted skin segmentation is eroded with the given radius.
 </dd>
 <dt>
     delta
 </dt>
 <dd>
    For each depth the signal is measured in a band of the width delta, i.e. the measurements are averaged over a larger area for larger deltas.
 </dd>
<dt>
     median radius skin
 </dt>
 <dd>
    For the segmentation of the whole skin, a find edges filter is applied and smoothed with a median filter with the given radius.
 </dd>
<dt>
     sigma epidermis
 </dt>
 <dd>
    The epidermis is segmented by applying a Gaussian Blur Filter with the given sigma to the nuclei channel and applying an auto-threshold to the result. 
 </dd>
<dt>
     threshold
 </dt>
 <dd>
    The threshold value for which the signal in a skin layer is still considered positive. This is used to calculate the penetration depth. Note that the measured values are from the background corrected signal channel.
 </dd>
<dt>
     function
 </dt>
 <dd>
    To avoid the noise to determine the penetration depth, the given function is fitted to the mean intensity per depth plot, before the penetration depth is determined.
 </dd>
<dt>
     normalize
 </dt>
 <dd>
    If selected the images are normalized by subtracting the mean and dividing the standard deviation.
 </dd>
<dt>
     fill holes epidermis
 </dt>
 <dd>
    If selected a fill holes operation will be applied when segmenting the epidermis. Note that this only serves to correctly segment the epidermis. It is independent from the ``remove holes`` option, that determines if holes will be removed from the segmentation results.
<dt>
     remove holes
 </dt>
 <dd>
    If selected the holes in the skin will be segmented using a labkit classifier and removed from the segmentation results of the skin layers.

 </dd>
</dl> 


## Batch Analyze Images Tool 

<img width="257" height="218" alt="image" src="https://github.com/user-attachments/assets/ee628bf2-6e6b-4fc3-92c8-6b323e44112e" />

<dl>
   
<dt>
 image file extension
</dt>
<dd>
    The file extension of the images that will be processed (for example ``czi``).
</dd>

<dl>
   
<dt>
 plot scale
</dt>
<dd>
    The plot image the batch processing will save, will be scaled up by the given factor.
</dd>
<dl>
   
<dt>
 stroke width
</dt>
<dd>
    The stroke width that will be used for the segmented skin layers in the rgb control image. A bigger stroke width might allow to directly see the results in the icon view of your file explorer.
</dd>

</dl>

## Correct Layers Tool 

<img width="189" height="157" alt="image" src="https://github.com/user-attachments/assets/1fedf0ae-6269-4858-8841-0f02935bebbc" />

<dl>
   
<dt>
 brush width
</dt>
<dd>
    The initial width of the brush, that you can use to correct the segmentation results.
</dd>

</dl>

## Open Original Image

<img width="257" height="159" alt="image" src="https://github.com/user-attachments/assets/eb89e625-c3ab-476b-98d1-7c264a085062" />

 <dl>
 <dt>image file extension
 </dt>
 <dd>The file extension of the original image on which the analysis has been run.
</dd>
 </dl>

## Download Dataset

<img width="518" height="188" alt="image" src="https://github.com/user-attachments/assets/8c09d3d5-f542-464e-a9df-de0ad28debc5" />

<dl>
<dt>
      url
</dt>
<dd>
      The url from which the example dataset will be downloaded.
</dd>
</dl>

<dt>
      data folder
</dt>
<dd>
      The local folder into which the example dataset will be saved and from which the images will be read afterwards.
</dd>
</dl>

# Methods

The 3 skin layers stratum corneum, epidermis and dermis are segmented using the brightfield and the DAPI image. To segment the 3 skin layers, the whole skin is segmented based on the fact that the background area is smoother than the skin on the brightfield image. The epidermis is segmented based on the higher density of the nuclei in this layer in the DAPI-channel. The stratum Corneum and the dermis are segmented as the 2 largest zones of the skin that are not the epidermis and the dermis is assumed to be higher in the image than the stratum corneum. Holes in the tissue are segmented on their own and removed from the segmentation of the corneum and epidermis segmentations. The mean background intensity is subtracted from the signal channel. For each skin layer the mean intensity in the signal channel is then measured per penetration depth. The penetration depth into a layer is determined by fitting a function to the mean intensity per depth measurements and finding the depth value for which the function yields a value below a threshold value. Finally the mean intensity and its standard deviation are measured for each skin layer.

## Preprocessing

A maximum intensity projection is applied to the image stack. As input for the segmentation steps a z-score normalization of the intensity values is applied to the DAPI and the brightfield channel. 

<img width="341" height="341" alt="image" src="https://github.com/user-attachments/assets/ddef3a00-f8c9-4dd8-be04-861c9451571b" />

<img width="341" height="341" alt="image" src="https://github.com/user-attachments/assets/013285e6-fff8-45b9-aa76-4089ece2ada6" />


## Segmentation of the Skin

A Sobel filter is applied to the preprocessed brightfield image. A median filter with a large radius is applied to the result and the image is binarized using the minimum auto-threshold [1]

<img width="1023" height="341" alt="image" src="https://github.com/user-attachments/assets/c4325041-c235-4262-8593-f856c07b889a" />

A post-processing is applied to the resulting mask. A fill holes operation is applied to the mask and to the background. The connected components are calculated on the mask and on the background and only the largest for the mask and the largest for the background are kept. This removes the small objects and holes that are in contact with the borders of the image and could not be removed by the fill holes operations.

## Segmentation of the Epidermis

A gaussian blur filter with a large sigma is applied to the pre-processed DAPI-image. The resulting image is binarized using an iso-data auto-threshold [2]. A post-processing is applied to the resulting mask. A fill holes operation is run, the connected components are calculated on the result and only the largest component is kept.

<img width="1023" height="341" alt="image" src="https://github.com/user-attachments/assets/6e065bab-16ed-4cd7-bc73-5cffe5175b39" />

## Segmentation of the Stratum Corneum and the Dermis

The dermis and the stratum corneum are calculated from the masks of the skin and the epidermis as the parts of the mask of the skin that are not part of the mask of the epidermis. This is achieved by an exclusive or (xor) between the two masks. The two largest connected components of the result of the xor operation are kept. The connected zone with the centroid closer to the top of the image is considered to be the dermis and the one with the centroid closer to the bottom the stratum corneum.

<img width="768" height="256" alt="image" src="https://github.com/user-attachments/assets/fcc20d08-4247-4408-a47a-75c693269cdd" />

## Segmenting the Holes and Removing them from the Stratum Corneum and the Epidermis

To segment the holes a labkit [3] classifier has been trained. 10% of the dataset (23 images) have been randomly selected as training images. A maximum intensity projection has been applied to the original images and the images have been z-score normalized. A stack of the training images has been assembled. The stack has been opened in labkit and annotations for the classes ``foreground`` and ``background`` have been made. In this case the foreground consists of the holes and the empty region in the image and the background of the region containing tissue. The scales and features used for the training are: 1.0, 2.0, 4.0 and 8.0 and image, gaussian blur, difference of Gaussian, Gaussian gradient magnitude, Laplacian of Gaussian and Hessian Eigenvalues.

The trained classifier is applied to z-score normalized maximum intensity projections of the original images. A mask of the tissue region is created from the resulting labels and the holes are removed from the epidermis and stratum corneum masks using an AND-operation between each of these masks and the tissue region mask.

<img width="768" height="256" alt="image" src="https://github.com/user-attachments/assets/93cfbfb8-dc2c-43fa-b9e3-196a21c5fd10" />


## Background Subtraction

The mask of the whole skin is inverted and eroded. The mean intensity in the resulting area is measured and subtracted from the signal-channel.

<img width="256" height="256" alt="image" src="https://github.com/user-attachments/assets/6f03cacd-c61d-4b15-8eb3-b2c0f7353a31" />
<img width="522" height="304" alt="image" src="https://github.com/user-attachments/assets/1a259550-9c0f-4fb1-91ae-0a8dc98c2856" />

## Measuring the Signal per Depth

For each skin layer an image representing the distance from the lower border is calculated.
To do this:
 - The euclidean distance transform (EDT) [4] is calculated on the skin mask. Values outside of the stratum corneum area, including the holes are set to zero in the EDT. 
 -  The stratum corneum mask is subtracted from the skin mask and the EDT is calculated on the result. Values outside of the epidermis, including the holes, are set to zero in the EDT.
 - The stratum corneum mask and the epidermis mask are subtracted from the skin mask and the EDT is calculated on the result. Values outside of the dermis are set to zero in the EDT.

For each skin layer the plot of the mean intensity per depth is calculated by measuring the mean intensity on the signal channel in the area with the distance values between t and t+1 for t from 1 to the maximal width of the layer.

<img width="1029" height="341" alt="image" src="https://github.com/user-attachments/assets/ea6bcdb0-8607-47d0-9714-f04c88138130" />

## Measuring the Signal per skin layer

The intensity measurements are made with Morpholibj [5] for each layer, using the layers's mask to define the region and the signal channel to measure the intensities. In addition a penetration depth is calculated for each layer. 

# Literature

[1] Prewitt, J.M.S., Mendelsohn, M.L., 1966. THE ANALYSIS OF CELL IMAGES*. Annals of the New York Academy of Sciences 128, 1035–1053. https://doi.org/10.1111/j.1749-6632.1965.tb11715.x

[2] Picture Thresholding Using an Iterative Selection Method, 1978. . IEEE Trans. Syst., Man, Cybern. 8, 630–632. https://doi.org/10.1109/TSMC.1978.4310039

[3]  Arzt, M., Deschamps, J., Schmied, C., Pietzsch, T., Schmidt, D., Tomancak, P., Haase, R., Jug, F., 2022. LABKIT: Labeling and Segmentation Toolkit for Big Image Data. Front. Comput. Sci. 4, 777728. https://doi.org/10.3389/fcomp.2022.777728

[4] Felzenszwalb, P.F., Huttenlocher, D.P., 2012. Distance Transforms of Sampled Functions. Theory of Comput. 8, 415–428. https://doi.org/10.4086/toc.2012.v008a019

[5] Legland, D., Arganda-Carreras, I., Andrey, P., 2016. MorphoLibJ: integrated library and plugins for mathematical morphology with ImageJ. Bioinformatics 32, 3532–3534. https://doi.org/10.1093/bioinformatics/btw413
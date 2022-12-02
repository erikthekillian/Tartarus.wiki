# Introduction

To perform each function in our pipeline, we will be using the Processing Toolbox. If this pane is not visible go to the “Processing” tab -> “Toolbox.” These tools are the bulk of how we manipulate layers in QGIS. In the following instructions, any bolded words represent a tool from the Toolbox or a model  I created that we will run from the Toolbox. To follow this protocol simply search the tool name within the Toolbox search window and run the corresponding tool.


### 1. Import Models

In the Processing Toolbox tab click on the triple gear icon in the top left. Select “Add Model to Toolbox” and select model files.

### 2.	Import Heading_6_23.tif into QGIS

Drag and drop the stitched image into the center of the screen


### 3. Clip Raster by Extent

Using this tool, we will crop out any extra imagery so only the field of interest is included. Below is an example of the dialog options. 

![image](https://user-images.githubusercontent.com/13274399/205352656-54bc59a0-cf61-4ceb-b096-5e779d8bbc0b.png)

### 4. NExG Histogram

The output shows the greenness values of pixels across the whole image. We only want the greenest pixels part of the second group. Using the cropped image from step 3. 

Picture of histogram

Select a threshold value. Values above the threshold will be labeled plants while below will be considered shadows and soil. The strictness of this threshold will define what are plants. The default threshold is 40.
 
1. Low threshold -> some shadows or soil will be called “plants.”
2. High threshold -> some plants will be removed as “soil or shadow.”





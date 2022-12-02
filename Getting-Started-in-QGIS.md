First, you will need to download QGIS from [https://www.qgis.org/en/site/](https://www.qgis.org/en/site/).

Follow the prompts for your operating system. 


QGIS  loads image files as “layers ” and stores them under the Layers tab. This list of files in the Layers tab will grow as we add and manipulate our starting imagery and create new layers. In this workflow, we will build layers to define plants versus soil and to segment our field into plots. Be aware that we can turn layers on and off by clicking the check box, and the view of layers will be ordered as they are ordered in the Layers tab. For example, you might not see the layer you wish to if another layer is on top of it. 
	The data gathered from this workflow comes from a raster index. Indices are pixel-level calculations that provide information about that pixel. The most common plant index is the Normalized Deviation Vegetation Index which compares the red and infrared light bands. This index is commonly used to measure plant productivity in ecological and agricultural systems (X). In this workflow, we will use the Excess Greenness Index to isolate plants in the image. Then using the Raster Calculator tool we can perform any index calculation desired on just the plants. 

# How to Use QGIS Tool Dialog Boxes

All tools in QGIS use similar dialog options boxes for the user to define how a tool will run. Understanding how to manipulate these options is critical for working with QGIS. Below is an example of a simple dialog box from step 1, demonstrating the most important aspects we will use commonly throughout the workflow. 

![image](https://user-images.githubusercontent.com/13274399/205348213-a29f1911-7341-4701-b860-e03e184ca944.png)














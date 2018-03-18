When `calibrate_cell_counts` is run you will see a dialogue box with the options to sets:

[[/Parameters/media/options_1.png|Settings for the cell counter]]

Explanation of of options:

**1. Series** : The image to view in the file (typically 16 or 25 images in a single nd2 file)

**2. Number of cells** : after running the script the number of cells is found is here

**3. Process channel** 
The channel of the image to use. A color image has three channels Red, Green, Blue.  For photosynthetic organisms the blue channel (3) is usually the best as chlorophyll absorbs strongly and the sensor noise is lower.

For fluorescent images the channels will depend on your setup. 

**4.  Threshold**
This is the most important parameter.  This determines how dark a pixel must be count as a cell.  The threshold value is determined by the background peak in the intensity.

The value in the box is the number of Full-Width-Half-Maximum's below the background peak.

[[/parameters/media/threshold.png|Definition of threshold]]

**5. Watershed**
This option runs the watershed binary operatoration which can help separate cells that are touching.  It is will behave poorly on large aggregates of cells.

[[/parameters/media/watershed.png|Watershed]]



# Partial Sun a.k.a imagePlot

Partial Sun does not work the same way as Full Sun. Whereas Full Sun pulls directly from the XRT archives, Partial Sun does not. This is because SDO AIA data was desired and because the images needed to be cropped before they are inputted into the program. This is so that they can focus on the proper features. The images inputted should be in .png format. With the Partial Sun, you can create a .stl file and plot the image 2 Dimensionally (essentially just displays the image). It is a good idea to choose images that are intensity data (typically .jp2) and then crop and convert to .png.

XRT DATA: http://solar.physics.montana.edu/HINODE/XRT/SCIA/synop_official/

SDO AIA DATA: https://sdo.gsfc.nasa.gov/assets/img/browse/

## Functions

### imagePlot.stl_file_maker

This command will input the image that you have chosen and will turn it into a .stl file.

#### Inputs

- file : str, is the name of the .png file to be converted to .stl

- interval : float, the rate at which points are taken from the array. Essentially can be used to scale down the resolution so that the .stl is not too large and does not take too long for the program to make

- threshold : float, a number on a 0-1 scale that signifies the minimum brightness a pixel needs to surpass in order to be plotted, all below this point are set to 0. This is important in removing "noise" in the image so that the main feature is focused on

- fname : str, the name of the .stl that is created

- gaussian : int, the number of times the data is sent through the gaussian smoothing curve in order to limit jaggedness in the print.

### imagePlot.TwoDPlot

This command will input the image that you want and plot it in matplotlib with the heat colormap.

#### Inputs

- file : str, is the name of the .png file to be converted to .stl

- save : bool, whether or not to save the plot as '2d.png'

## Examples  
  
  These require a .png file as the "file" input. 
  - An image should be chosen 
  - Cropped to the proper size
  - Exported as a .png
  - file is then set to the image name
  
  2D Partial Sun .stl File:
  ```
  file = '2012_04_16__17_38_56_12__SDO_AIA_AIA_304' #.png
  sunimage2stl.ImagePlot.stl_file_maker(file, interval=2, threshold=0.35, fname='test.stl', gaussian=1)
  ```
  
  2D Partial Sun Plot:
  ```
  file = '2012_04_16__17_38_56_12__SDO_AIA_AIA_304' #.png
  sunimage2stl.ImagePlot.TwoDPlot(file, save=False)
  ```
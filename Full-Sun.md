# Full Sun a.k.a threeDplot

The full sun aspects of this package are currently only supporting HINODE XRT data. The steps to create a (x, y, z) Full Sun plot all start with a date. This date is then used to find the image closest to the given date.

Note: If you do not plan on making a 3D hemispherical plot, movie or mesh, then threeDplot.retrieve_image() should be used. Otherwise, threeDplot.image_to_xyz_mesh() does this automatically.

Both of these have a date (str), local (bool), and index (int)

date is the date of the image 'YYYY/MM/DD'

local is a boolean that indicates whether or not the user is located at the CFA and whether or not they have access to the /archive/hinode/xrt/level2/synoptics folder on their computer. This is a local XRT data archive. If this is true then it is used. Otherwise the online archive is used.

index refers to the number order of the image (start with 0). If a specific image for a date is desired for a particular reason (ex. less obstruction, better exposure, etc.) then it can be specified.

On rare occasions, the local index is not consistent and sunpy will throw an error saying the filetype is not supported. When this happens, change the inputted index value.

Online XRT DATA: http://solar.physics.montana.edu/HINODE/XRT/SCIA/synop_official/

## Functions

### image_to_xyz_mesh

This function takes in a date and creates a three bumpy arrays that are x, y, and z. They can be used for plotting, movies or creating a .stl file. This returns the original image numpy array, the .jp2 header, and the x, y, z numpy arrays

#### Parameters

- date : str, 'YYYY/MM/DD', date of the image
		
- r : float, radius of the sun in px, determines size of hemisphere for 1024x1024 r around 460, for 2048x2048 r around 925, no need to scale based on interval value		
		
- base_len : float, determines the length of the stl file base in mm
		
- offset_x : int, can be used to offset center of hemisphere to match a not centered sun
		
- offset_y : int, same as x, except in y dimension
		
- scale_factor_percent : float, the percent of the solar radius that the prominences can stick out
		
- minimum_intensity_threshold : float (0-1), the percent intensity that the point has to surpass in order to show up as a prominence and not be set to zero
		
- buffer_zone : int, the amount in pixels that within the hemisphere around the outer edge that is set to intensity/1.1 to scale down and act as a buffer to prevent a potentially misshapen or warped hemisphere. Generally it is not needed and causes a strange line 
		
- buffer_val : float, the amount that the values of the points in the buffer are divided by
		
- buffer : boolean, determines whether or not the buffer_zone will exist
		
- exp : float, the exponent that all of the intensities are taken to the power of for exponential scaling
		
- scale_bool : boolean, if true, the scaling is exponential (based on exp), if false, the scaling is logarithmic, scaling is used to eliminate minor regions and highlight the significant ones
		
- earth : bool, draw earth to scale in the corner, small circle that is raised up

- border_width : int, width of border around the earth to scale, the small edge around the earth to scale
		
- interval : float, interval at which points are taken from the image. Can be used to scale down resolution of the plot. This means it is created faster and manipulated easier.
		
- local : boolean, if you're in the CFA system and/or have access to /archive/hinode/xrt/level2/synoptics folder. If true then it will use the faster more complete local archive. if not, then it will use the online archive
		
- index : int, index of the .jp2 image if a specific image is desired, otherwise the first is taken. This is useful if one particular image is desired (ex. better exposure, fewer obstructions, etc.). 
		
- flat_base : boolean, whether or not the base should have prominences or just be flat. This is useful because sometimes the bright features along the edge will cause the base to be too high and therefore make the .stl open and unprintable

### retrieve_image

This function returns a normalized 0-1 numpy array of the XRT .jp2 image from the date specified. This can be used for 2D plotting.

#### Parameters

- date : str, 'YYYY/MM/DD', date of the image

- local : boolean, if you're in the CFA system and/or have access to /archive/hinode/xrt/level2/synoptics folder. If true then it will use the faster more complete local archive. if not, then it will use the online archive

- index : int, index of the .jp2 image if a specific image is desired, otherwise the first is taken. This is useful if one particular image is desired (ex. better exposure, fewer obstructions, etc.). 

### stl_mesh_maker

This function creates the hemispherical .stl file of the specified name and returns nothing



#### Parameters

- x : x points array created by image_to_xyz_mesh
	
- y : y points array created by image_to_xyz_mesh
	
- z : z points array created by image_to_xyz_mesh
	
- interval: int, the rate at which values are parsed from the x, y, z, arrays in the creation of the stl file, lower -> higher resolution
		
- fname: str, name of the .stl file created

### stl_flat_maker

This function creates the flat, purely intensity based .stl file and returns nothing.

#### Parameters

- data : a numpy array that represents some sort of image to be made into a stl file. This is where the image should be inputted
	
- scale : float, the percent ratio of the actual height vs the original height. A scale of 150 turns a height into 1.5 times more when compared to width than originally. 100 is a normal amount and will match all inputted height, width and depth inputs
	 
- width : float, max width of the file in mm
	 
- depth : float, max depth of the file in mm
	 
- height : float, max height of the in mm

### TwoDPlot

This function simply takes the image and displays it using matplotlib. The heat colormap is overlaid.

#### Parameters

- image : numpy array, this is the area of normalized data that represents the image. It is returned by both the retrieve_image and image_to_xyz_mesh functions.

- figx : float, inches of the x dimension of the matplotlib plot that appears

- figy : float, inches of the y dimension of the matplotlib plot that appears

- save : boolean, whether or not the save the created plot as a .png file using the matplotlib save function.

- file : str, the name of the .png file that is potentially saved

### TwoDin3DPlot

This takes the 2D image and diplays it in a 3D plane. It does not in any way alter the image from the TwoDPlot like the ThreeDPlot does. The image simply appears at an angle.

#### Parameters 

- image : numpy array, this is the area of normalized data that represents the image. It is returned by both the retrieve_image and image_to_xyz_mesh functions. The heat colormap is overlaid

- figx : float, inches of the x dimension of the matplotlib plot that appears

- figy : float, inches of the y dimension of the matplotlib plot that appears

- save : boolean, whether or not the save the created plot as a .png file using the matplotlib save function.

- file : str, the name of the .png file that is potentially saved

### ThreeDPlot

This function takes in the xyz mesh data and plots it in a 3D matplotlib plot. It is essentially the same as the .stl that could be created from the data. except that it is not a closed off figure. The heat colormap is overlaid.

#### Parameters

- x : x points array created by image_to_xyz_mesh, used to make the shape
	
- y : y points array created by image_to_xyz_mesh, used to make the shape
	
- z : z points array created by image_to_xyz_mesh, used to make the shape

- image : numpy array, this is the area of normalized data that represents the image. It is returned by both the retrieve_image and image_to_xyz_mesh functions. This is used to give the shape color using the colormap based on the intensity data

- stride : the interval at which points in the array are taken and plotted. A stride of 10 means every 10th point from the arrays is plotted. This is used to decrease the time it takes to plot and increase the maneuverability of the plot.
	
- figx : float, inches of the x dimension of the matplotlib plot that appears

- figy : float, inches of the y dimension of the matplotlib plot that appears
	
- save : boolean, whether or not the save the created matplotlib plot as a .png file
	
- file : str, the name of the .png file that is potentially saved

### make_movie

This function creates a .gif file by taking still matplotlib images of the model at set points rotating around in different directions at a set interval

#### Parameters

- x : x points array created by image_to_xyz_mesh, used to make the shape
	
- y : y points array created by image_to_xyz_mesh, used to make the shape
	
- z : z points array created by image_to_xyz_mesh, used to make the shape

- image : numpy array, this is the area of normalized data that represents the image. It is returned by both the retrieve_image and image_to_xyz_mesh functions. This is used to give the shape color using the colormap based on the intensity data

- file : file : str, the file name of the movie created

- fps : int, frames per second of the movie

The start angle and end angle cause rotation along the outside essentially rotating left and right

- st_ang : float, initial viewing angle (azim)
	
- en_ang : float end viewing angle (azim)
	
The start elev and end elev angles cause rotation along the elevation angle, essentially rotating forward or backward

- st_elev_ang : initial elevation angle, straight down is 90, directly at the side is 0
	
- en_elev_ang : end elevation angle

- time : duration of the film in seconds, combined with the fps, determines the number of photos taken

## Examples

All Full Sun Commands Start With:
```
  date = '2014/05/16'
  r = 460. #px

  image, header, x, y, z = sunimage2stl.3DPlot.image_to_xyz_mesh(date, r=r, base_len=228.6, offset_x=0., offset_y=0., 
  scale_factor_percent=0.25, minimum_intensity_threshold=0.45, buffer_zone=0., buffer_val=1.1,
  buffer=True, exp=2.0, scale_bool=True, earth=True, interval=2., local=True, index=2, flat_base=False)
```
To Do any of the Following just add these lines:

  3D Full Sun .stl File:
  ```
  sunimage2stl.3DPlot.stl_mesh_maker(x, y, z, interval=1, fname='test1.stl')
  ```
  
  3D Full Sun Movie:
  ```
  sunimage2stl.3DPlot.make_movie(x, y, z, image, file='movie.gif', fps=30, st_ang=0, en_ang=360, 
  st_elev_ang=90, en_elev_ang=0, time=10)
  ```
  
  3D Full Sun 3D Plot:
  ```
  sunimage2stl.3DPlot.ThreeDPlot(x, y, z, image, stride=10, figx=10., figy=10., save=False, file='3d.png')
  ```
  
  2D Full Sun .stl File:
  ```
  sunimage2stl.3DPlot.image_to_flat_stl(date, scale=100., width=100., depth=100., height=20.)
  ```
# Full Sun a.k.a threeDplot

The full sun aspects of this package are currently only supporting HINODE XRT data. The steps to create a (x, y, z) Full Sun plot all start with a date. This date is then used to find the image closest to the given date.

Note: If you do not plan on making a 3D hemispherical plot, movie or mesh, then threeDplot.retrieve_image() should be used. Otherwise, threeDplot.image_to_xyz_mesh() does this automatically.

Both of these have a date (str), local (bool), and index (int)

date is the date of the image 'YYYY/MM/DD'

local is a boolean that indicates whether or not the user is located at the CFA and whether or not they have access to the /archive/hinode/xrt/level2/synoptics folder on their computer. This is a local XRT data archive. If this is true then it is used. Otherwise the online archive is used.

index refers to the number order of the image (start with 0). If a specific image for a date is desired for a particular reason (ex. less obstruction, better exposure, etc.) then it can be specified.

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
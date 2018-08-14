# Full Sun

The full sun aspects of this package are currently only supporting HINODE XRT data. The steps to create a (x, y, z) Full Sun plot all start with a date. This date is then used to find the image closest to the given date.

Note: If you do not plan on making a 3D hemispherical plot, movie or mesh, then threeDplot.retrieve_image() should be used. Otherwise, threeDplot.image_to_xyz_mesh() does this automatically.

Both of these have a date (str), local (bool), and index (int)

date is the date of the image 'YYYY/MM/DD'

local is a boolean that indicates whether or not the user is located at the CFA and whether or not they have access to the /archive/hinode/xrt/level2/synoptics folder on their computer. This is a local XRT data archive. If this is true then it is used. Otherwise the online archive is used.

index refers to the number order of the image (start with 0). If a specific image for a date is desired for a particular reason (ex. less obstruction, better exposure, etc.) then it can be specified.


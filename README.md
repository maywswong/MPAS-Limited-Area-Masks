# MPAS-Limited-Area-Masks

M. Wong, March 10, 2026
Last updated: July 10, 2026

MPAS Limited-Area-Masks is a python tool that creates regional masked subsets on global MPAS grid files or MPAS
static files. This `create_mask` tool is based on the MPAS-Limited-Area tool 
(for more information on the MPAS-Limited-Area python tool, see https://github.com/MPAS-Dev/MPAS-Limited-Area.git).
Like regional domains created using MPAS-Limted-Area, boundaries of the masked regions can be specified in a number of ways.

# Running

## Run the `create_mask` command-line script:
```Bash
$ # Running the script with no arguments will produce a usage output
Usage: create_mask [-h] [-v VERBOSE] [-p] points grid
```
Where `points` is a points specification file, and `grid` is a global
MPAS NetCDF grid or static file. You'll find an example points file called sample_points.txt in this repository.
For more examples on how to specify shapes for the regional masks, see description below.

## Output
Running the python tool generates a file called [Name].mask.nc (where `Name` is defined in the points.txt file). The netCDF mask file contains the following output variables:

```Bash
variables:
	float nudgeMaskCell(nCells) ;
	float nudgeMaskEdge(nEdges) ;
	float nudgeMaskVertex(nVertices) ;
```

# Setting up the masked region
## Configuring points.txt<a name="Points">

The following description for configuring points.txt is from MPAS-Limited-Area with a number of added features specific to this masking tool. A number of example points files from MPAS-Limited-Area are available in `docs/points-examples` and in sample_points.txt for the masking tool.

The points syntax is a simple file format that can be used to specify a region.
There are a number of different methods for defining or generating a region.
Currently these include: `Polygon/Custom`, `Ellipse`, `Circle`, and `Channel`.

Each method will differ slightly in the syntax used to describe a region, but a
number of keywords will be required by each method.

Each pts file will need to specify the following keywords followed by an
appropriate value:

 1. `Name:` - The desired name of your region. The specified keyword will be used as the name of the mask file, [name].mask.nc.
 2. `Type:` - The method for generating the region [custom/circle/ellipse]
 3. `Point: `- A latitude, longitude coordinate separated by a comma of a point
               that is inside the desired region. **Note**: For the circle
               method and ellipse method, this point will be used as the center
               of the circle and ellipse. `Point` is not used with the channel
               method.
 4. `Radius: `- Depends on the specified region.

 In MPAS-Limited-Area-Masks, there are several added features that users can specify in the points.txt file:

 5. `Invert_mask: `- True/False. If mask is inverted (set to `True`), the specified limited-area region will have values of zero, and gradually increasing to `num_boundary_points` over the rest of the global domain. If `False`, the specified limited-area region will have values equal to `num_boundary_points` and decreasing linearly to zero away from the specified limited domain.
 6. `Num_boundary_points: `- Number of boundary points over which to apply tapering of the weights ranging between (`0, 1`)
 7. `Boundary_type: `- weighting function along the boundary (options: `linear` or `tanh`)
 8. 'tanh_coeff: `- scaling factor if `Boundary_type : tanh` (default: 2.0)

## Polygon<a name="polygon">

A polygon points file would look like the following:
```
Name: Desired_name_of_region 
Type: custom
Point: lat, lon     # Point that inside the region
lat1, lon1          # List of points specifying the region
lat2, lon2
lat3, lon3
...
latN, LonN
```

For the polygon method, the value of `Type:` must be specified as `custom`.
The value of `Point:` must be a latitude, longitude point that lies within the
desired region in degrees.

After the `Point` specification, any number of coordinate points (in degrees)
that define the desired boundary can be listed. Points should be listed in
counter-clockwise order.

An example polygon method for defining CONUS region (`conus.custom.pts`):
```
Name: conus
Type: custom
Point: 40.0, -100.0
50.0, -129.0
50.0, -65.0
20.0, -65.0
20.0, -129.0
```

## Circle<a name="circle">

The circle method produces a regional circle subset of a global grid given a
center point (`Point`) and a radius from that point (`Radius`).

An example circle points specification would look like the following:
```
Name: my_circle
Type: circle
Point: 53.5, -4.5
Radius: 655000.0 # Meters
```

Here `Point` is used to specify the center of the circle and `Radius` is used
to specify the radius of the circle (in meters). **NOTE**: The radius must
be larger then at least the smallest grid cell, else unexpected behavior will
occur.

An example circle method for defining a circle around Colorado, USA is:
```
Name: colorado
Type: circle
Point: 40.0, -105.0
radius: 400000.0
```

## Ellipse<a name='ellipse'>

The ellipse method produces an ellipse shape region and is specified by a
semi-major and semi-minor axis length, as well as an orientation:

```
Name: my_ellipse
Type: ellipse
Point: 55.0, 93.0        # Latitude, Longitude (degrees)
Semi-major-axis: 6500000 # Meters
Semi-minor-axis: 3000000 # Meters
Orientation-angle: 15.0     # Clockwise rotation from due north (degrees)
```

## Equatorial Channel

The equatorial channel method can be used to specify a channel parallel to the
equator, across longitudes and between two latitude points.

For instance, one can specify a region between the tropics as:

```
Name: tropics
Type: channel
Upper-lat: 23.43676
lower-lat: -23.43676
```

### **Caution on creating channels of `grid.nc` files**

Depending on the location of a specified channel, erroneous results can be
caused during some interpolation static fields by the init_atmosphere core.
This will cause erroneous results within result `static.nc` files and will
cause resulting files to be unusable.

Thus, it is **highly** recommended to only use the channel method upon
`static.nc` files. Doing so will avoid this problem and will also save time
interpolating the static fields on different regions.

# Reporting Bugs<a name="bugs">

If you encounter a bug and wish to report it, please do so on this Github
repository's Issues page.

# Release Notes <a name="release">

## 0.0

* Initial test release (3/10/2026, MW)

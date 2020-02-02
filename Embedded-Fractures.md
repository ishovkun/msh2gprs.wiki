#
Embedded fractures, of course, are optional.
There is an optional entry "method", that can be either "simple" (Li and Lee, 2008) or "projection" (Tene, 2017).
All other entries are "fracture" with sub-values.

refs:
Li and Lee, Efficient Field-Scale Simulation of Black Oil
in a Naturally Fractured Reservoir Through Discrete Fracture Networks and Homogenized Media, 2008
Ţene et al., Projection-based Embedded Discrete Fracture Model, 2017

# Simple config
We support regular EDFM, pEDFM, and cEDFM for flow and Strong Discontinuity (SDA) for geomechanics.
The "type" entry can currently only be equal to "Rectangle".
The "center" entry describes the coordinates of the fracture center.
"length" and "width" describe the two geometrical scales for the rectangle.
Dip is the angle (in degrees) between the coordinate in "length" direction and z axis. default is 0, which is 
a horizontal fracture.
Strike is the angle (degrees) between the coordinate in "length" direction and x axis. default is 0.
Aperture and conductivity are used to compute flow properties.
If they are not specified then the fracture is impermeable. Impermeable fractures
can only be properly modeled with "projection" method.
The config below describes an entry for a single embedded fracture.
```yaml
Embedded Fractures :
  method: compartmental
  fracture:
    type: Rectangle   # only rectangle fracs are supported
    center: [0, 0, 0] # x,y,z [m]
    length: 160       # [m]
    width: 10         # [m]
    dip: 90           # [degree]
    strike: 140       # [degree]
    aperture: 5e-3    # [m]
    conductivity: 500 # [md-m]
```

# Additional entries
Three additional entries can be specified for geomechanics.
```yaml
            cohesion: 0           # atmospheres
            friction angle: 30    # degrees
            dilation angle: 1e-6  # degrees
```

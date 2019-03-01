This section describes the format for the "Domain Flow Properties" section of the preprocessor.
Each entry in the section is a single keyword "domain" that has sub-values that designate properties.
Each domain entry lists the properties of a Physical Volume in gmsh. A good use for having separate domains
would be assigning various properties for the reservoir and the caprock.
msh2gprs is written in such a way that the user can set any arbitrary keywords in each "domain" entry. 
At the same time, there are several mandatory keys that this entry should contain:
label, PORO, and PERM, which designate the gmsh Physical volume, rock porosity in the volume, and reservoir permeability, respectively.

# Basic configuration
The most basic configuration looks like this:
```yaml
Domain Flow Properties:
  domain:
    label: 9999992
    PORO: 0.2
    PERM: 10 # it is in milidarcies
```
In this example the preprocessor with uniformly distribute porosity and permeability in the domain.
Keep in mind that if there is no Physical label 9999992 in the .msh file, the program will throw an error.

# Adding arbitrary keyswords
The user is welcome to assign any arbitrary keywords he needs. Those will be treated as cell properties (as opposed to face properties computed from the geometry and permeability).
An example extended config follows:
```yaml
Domain Flow Properties:
  domain:
    label: 9999992
    PORO: 0.2
    PERM: 10
    SWAT: 0.0 # water saturation
    ANY_PROPERTY_YOU_WANT: 30.0
```
# Formulas
The beauty of the preprocessor is the the user can assign the properties as functions of other properties.
This is possible through the muparser library (put a ref). For example, one can assign porosity as a funciton of 
depth and the bulk density as a function of porosity (note that the keys "X", "Y", and "Z" are computed internally): 
```yaml
PORO: 0.1 - 1e-4*Z
DENSITY: 2.71*(1-PORO) + 1*PORO
```
It is very important that if you define a property through another one, you list the in the order of evaluation!!!!!
!!!!!!
!!!! yeah !!!!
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
    PERM: 10
```
In this example the preprocessor with uniformly distribute porosity and permeability in the domain.
Keep in mind that if there is no Physical label 9999992 in the .msh file, the program will throw an error.

# Adding arbitrary keyswords

# Formulas
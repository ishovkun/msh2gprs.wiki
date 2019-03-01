# Intro
Discrete fractures reside on the faces between reservoir cells.
In gmsh the should be defined as Physical Surfaces.

# Example
A discrete fracture is assigned with a "fracture" entry for the section.
Each entry has three sub-entries: conductivity, aperture, and label (Physcal Surface label in gmsh).
The default for aperture and conductivity is 0.
Mechanical properties in ADGPRS are defined on a per-fracture basis and are not handled by the preprocessor.
```yaml
Discrete Fractures :
  fracture:
    conductivity : 1
    aperture : 0.01
    label: 1
  fracture:
    conductivity : 1
    label: 2
```
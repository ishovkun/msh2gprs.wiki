Welcome to the msh2gprs wiki!
I will try to keep this wiki up to date with the user documentation but all the capabilities
should be always exemplified with the data in examples/ directory.  

## What you need get started
msh2gprs currently supports only grid files in .msh format that is produced by GMsh software available at http://gmsh.info/.
After generating your .msh and compiling msh2gprs you should be good to go to do your preprocessing.
The main file that msh2gprs takes is the configuration file in .yaml or .json formats.
Keep in mind that json files already do not support most of the capabilities and is soon to be deprecated.
The output of the program is described here.

## Configuration file format
Since json configs are destined to be gone this wiki contains the documentation for yaml files.
The configuration file for msh2gprs consists of the following sections:
- Mesh file
- Domain Flow Properties
- Domain Mechanical Properties (optional)
- Embedded fractures (optional)
- Boundary Conditions (optional)
- Multiscale (optional, requires METIS installed, optionally CGAL installed)

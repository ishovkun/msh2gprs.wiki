# Description
Multiscale section is used to pass data for multiscale methods. Currently, domain partitioning is done with METIS library so make sure it is installed if you want to use that option. 

# Example
Multiscale section has separate methods for flow and geomechanics. Fractures are yet not supported. The available methods for flow partitioning are msrsb (slow) and mrst (faster but requires cgal to be installed). There is a single method `srfem` for geomechanics. There is currently a single entry `blocks` that describes the number of coarse blocks in partitioning.

An example entry that describes flow partitioning with 10 blocks is as follows:
```yaml
Multiscale:
  blocks : 10
  flow: msrsb
```
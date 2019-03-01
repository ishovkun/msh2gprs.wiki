This section specifies mechanical boundary conditions for the problem.
We support Dirichlet and Neumann BC's on faces and also can impose Dirichlet in nodes, specified by the coordinate.
The section consists of "Faces" and "Dirichlet nodes" entries.
## Faces 
Each "face" entry must contain "label" (Physical Surface in gmsh), type (1-dirichlet, 2-neumann), and "value".
"value" entries are specified as a triplet of values.
To constrain only one component displacement (dirichlet), one must set the others to nan.

## Dirichlet Nodes
Each entry has a "search tolerance" value, that is used to find the nodes.
All other entries are "node" with sub-values:
coord (triplet of values), and value (triplet of values). To constrain a single component, set the others to "nan".

## Example config
```yaml
Boundary Conditions:        
  Faces:
    face:
      label: 1111111
      type: 2                     # neumann
      value: [-100, 0, 0]         # force in x direction
    face:
      # bottom
      label: 3333331
      type: 1                     # dirichlet
      value: [nan, nan, 0]        # constrain only z-displacement

  Dirichlet nodes:
    search tolerance: 1e-4
    # node ids are not used (can be anything)
    node:
      coord: [-30, 0, 0]
      value: [nan, 0, nan]
    node:
      coord: [+30, 0, 0]
      value: [0, nan, nan]
```
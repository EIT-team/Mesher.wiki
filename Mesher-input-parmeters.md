_pixel_scale_mm_ - Each voxel in the input .inr file corresponds to a certain unit of distance. For convenience, input parameters are specified in millimeters, in order to correctly interpret these distance, the program scales everything down by a factor, set by pixel_scale_mm.

Example: if the voxel distance is 0.1mm, then pixel_scale_mm = 1/0.1 = 10.

### CGAL Meshing parameters

_facet_angle_deg_ - Lower bound for the facet angle in degrees (typical value = 30)

_facet_distance_mm_ - Upper bound on the distance between the centre of the facet and the edge.

_cell_fine_size_mm_ - Size of the smallest facets

_cell_coarse_size_mm_ - Size of the largest facets (This is the default size if no refinement is carried out)

### Electrode refinement
_refine_electrodes_ - turn on (1)/off (0) additional mesh refinement around the electrodes

_electrode_radius_mm_ - defines the radius of the electrode area to _refine_

_cell_size_electrodes_mm_ - the mesh cell size for the electrode area

### Planar refinement
Planar refinement transitions from the fine cell size, to the coarse cell size, along a gradient in a particular direction.

_planar_refinement_ - Turn on/off

_planar_xyz_ - axis to refine along (0 = x, 1 = y, 2 = z)

_elements_with_fine_sizing_field_percentage_  - the first _x%_ of elements will be given the fine refinement. e.g. if this is set to 10, then the first 10% of elements will have the fine cell size.

_height_ - The distance over which the gradient acts, after the edge of the _elements_with_fine_sizing_field_percentage_ region. If height is set to 5, then there will be a area of 5mm over which the cell size will linearly increase from the fine cell size, to the coarse.

### Spherical refinement

_sphere_refinement_ - Turns on/off spherical refinement

_sphere_radius_mm_ - radius of the sphere

_sphere_centre_x_mm_ - x location of the sphere centre

_sphere_centre_y_mm_ - y location of the sphere centre

_sphere_centre_z_mm_ - z location of the sphere centre

_sphere_cell_size_mm_ - cell size within the sphere

### Mesh optimisation

After performing the initial meshing, CGAL can optionally perform addtional mesh optimisation steps, which can be turned on/off.

_lloyd_opt_

_odt_opt_

_exude_opt_

_perturb_opt_

_time_limit_sec_ - The optimisation process can take a long time (or run indefinitely). This imposes a maximum time that can be spent at each optimization step. 

### Optional outputs

_save_vtk_ - Save a VTU file for Paraview

_save_cell_centres_ - Save the centre x,y,z coordinates of each cell

_save_nodes_tetra_ - Output nodes and tertras information as CSVs (can be imported into MATLAB)

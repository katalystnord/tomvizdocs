# Catalog

## Invert Data

`Data Transforms` -> `Math Operations` -> `Invert Data` inverts the scalar
values so that the maximum becomes the minimum and vice versa, for data whose
foreground/background intensity convention is reversed.

### Parameters
- None

### Output
- The volume with inverted scalar values. Supports cancellation.


## Tortuosity

The `Tortuosity` transform (`Data Transforms` -> `Material Analysis`)
calculates the quantities described by
[Chen-Wiegart et al.](https://doi.org/10.1016/j.jpowsour.2013.10.026)

### Parameters
- `phase (int)`: the scalar value in the dataset that is considered a pore
- `distance_method (enum)`: the distance method to calculate distance between
  pore nodes. Options are: Euclidean, CityBlock, Chessboard.
- `propagation_direction (enum)`: the face of the volume from which distances
  are calculated. Options are X+, X-, Y+, Y-, Z+, Z-.
- `save_to_file (bool)`: if True, also propagate along all six directions and
  save the detailed results to files. Only one direction is shown in the
  application.
- `output_folder (str)`: the folder for the optional output files

### Output
- Volumetric data: the distance from each pore voxel to the starting
  propagation face.
- Path length table: the average path length for a face vs the linear length
- Tortuosity table: four tortuosity values calculated from the path length
  table.
- Tortuosity distribution table: the distribution of tortuosities for voxels in
  the last slice of the propagation
- If `save_to_file` is True, the following files are created for all propagation
  directions:
    - `distance_map_*.npy`
    - `path_length_*.csv`
    - `tortuosity_*.csv`
    - `tortuosity_distribution*.csv`


## Pore Size Distribution

The `Pore Size Distribution` transform (`Data Transforms` ->
`Material Analysis`) calculates the continuous pore size distribution
described by
[Münch and Holzer](https://doi.org/10.1111/j.1551-2916.2008.02736.x).

### Parameters
- `threshold (int)`: scalars greater than `threshold` are considered matter;
  scalars less than `threshold` are considered pore.
- `radius_spacing (int)`: the pore size distribution is computed for all radii
  from 1 to `r_max`. Increase `radius_spacing` to reduce the number of radii
  tested.
- `save_to_file (bool)`: save the detailed output to files.
- `output_folder (str)`: the path to the folder where output files are written.

### Output
- Volumetric data: for each pore voxel, the distance from the closest matter
  voxel.
- Pore size distribution table: the fraction of total volume that can be filled
  by spheres of each radius.
- If `save_to_file` is True: `pore_size_distribution.csv`


## Cylindrical Crop

`Data Transforms` -> `Data Management` -> `Cylindrical Crop` crops a volume to a
cylinder with any axis orientation, placed and sized with a 3D widget.

<div style="text-align: center;">
  <iframe src="https://drive.google.com/file/d/1GKXI173fJYuabPbwkItOwclbPU0Fprmz/preview" width="760" height="480" allow="autoplay"></iframe>
</div>

The volume before cropping:

![Volume before cylindrical crop](img/cylindrical_crop1.png)

When the transform is added, the cylinder widget appears on the volume, and
the dialog shows instructions and fields for the center, axis, radius, and
fill value. Left-click the cylinder and drag to
translate. Left-click the arrow and drag to adjust the orientation. Right-click
the cylinder and drag to adjust the radius.

![Placing the cylindrical crop widget](img/cylindrical_crop2.png)

After applying, voxels outside the cylinder are replaced with the fill value
and the cropped volume is displayed:

![Volume after cylindrical crop](img/cylindrical_crop3.png)

### Parameters
- `center_x, center_y, center_z (double)`: Center of the cylinder in voxel
  coordinates. Default -1.0 (auto-center).
- `axis_x, axis_y, axis_z (double)`: Direction of the cylinder axis
  (normalized). Default: along Z axis.
- `radius (double)`: Radius of the cylinder in voxels. Default -1.0
  (auto-compute as half the smallest perpendicular dimension).
- `fill_value (double)`: Value assigned to voxels outside the cylinder.
  Default: 0.0.

### Output
- The input volume with voxels outside the cylinder replaced by `fill_value`.


## Deconvolution Denoise

The `Deconvolution Denoise` transform (`Data Transforms` ->
`Metrics & Spectral`) denoises data by deconvolution with a ptychographic
probe and a choice of regularization. See the
[analysis page](analysis.md#deconvolution-denoise) for an overview.

![Deconvolution Denoise](img/operator_deconvolution_denoise.png)

### Methods

- **APG_BM3D** - Most accurate but slowest; requires `bm3d` package.
- **APG_TV** - Total Variation regularization; no extra dependencies.
- **ADMM_TV** - Fast ADMM with TV; no upscaling support; no extra dependencies.

### Parameters
- `Scalars (select_scalars)`: which scalar arrays to process.
- `Method (enum)`: APG_BM3D, APG_TV, or ADMM_TV.
- `Axis (enum)`: X, Y, or Z.
- `Probe`: the probe dataset for the PSF. Link the probe source node to this
  input port in the pipeline.
- `Fast Axis Scanning (enum)`: dilation or average.
- `Slow Axis Scanning (enum)`: dilation or average.
- `Probe Kernel (int)`: size of probe kernel. Default: 11.
- `Scale X (int)`: X scale for super-resolution (APG methods only). Default: 1.
- `Scale Y (int)`: Y scale for super-resolution (APG methods only). Default: 1.
- `Max Iterations (int)`: maximum iterations. Default: 8.
- `Mu (double)`: regularization parameter. Default: 0.01.

### Output
- Denoised volumetric dataset with selected scalars processed.


## Similarity Metrics

The `Similarity Metrics` transform (`Data Transforms` -> `Metrics & Spectral`)
computes per-slice MSE and SSIM between the dataset and a reference. See the
[analysis page](analysis.md#similarity-metrics) for an overview.

![Similarity Metrics](img/operator_similarity_metrics.png)

### Parameters
- `Scalars (select_scalars)`: which scalar arrays to compute metrics for.
- `Axis (enum)`: X, Y, or Z.
- Reference dataset: the dataset to compare against, linked to the
  transform's second input port in the pipeline.

### Output
- Similarity table with columns for slice index, MSE, and SSIM per scalar.


## Remove Ring Artifacts

`Tomography` -> `Pre-processing` -> `Remove Ring Artifacts` removes the
stripes that detector pixels with a slightly different response leave in the
projections, which would reconstruct as rings around the rotation axis. It
uses the filtering method of
[Vo, Atwood and Drakopoulos](https://doi.org/10.1364/OE.26.028396), and
interpolates pixels that do not respond at all from their neighbours. Apply it
to line integrals, after flat/dark correction and -log, with the tilt axis
along x. It works for parallel-beam and cone-beam data.

### Parameters
- `Filter Width (pixels) (int)`: median width across the tilt axis; 0 for the
  default (1 % of the detector width, at least 5 pixels). Wider removes wider
  stripes but starts to alter real structure.
- `Smoothing Over Angle (double)`: width of the low-pass over angle that
  separates stripes from the object, in frequency samples; 3 to 10 is typical.
  Default: 3.
- `Repair Dead Pixels (bool)`: interpolate across runs of up to 4 adjacent
  pixels that do not respond. Default: on.
- `Maximum Threads (int)`: CPU threads to use at most. Default: 8.

### Output
- The projections with the stripes removed. Supports cancellation.


## Local Thickness

`Data Transforms` -> `Material Analysis` -> `Local Thickness` gives every voxel
of a structure the diameter of the largest ball that contains it and fits
inside the structure
([Hildebrand and Rüegsegger](https://doi.org/10.1046/j.1365-2818.1997.1340694.x)),
in the units of the voxel size. Run it on a label map, or on a volume with a
threshold; measure pores with `Phase` set to below the threshold. The voxels
must be cubic. Crop the volume to the sample first, so that the air around it
is not measured as pores. The edges of the volume do not count as surfaces,
and NaN counts as outside the structure. Thicknesses follow the voxel grid: a
plate 9 or 10 voxels thick measures 10.

### Parameters
- `Threshold (double)`: voxels at or above this value form the structure.
  Default: 0.5, for a label map of 0 and 1.
- `Phase (enum)`: at or above the threshold, or below it (pores).

### Output
- Thickness Map: a volume with the local thickness of each voxel of the
  structure.
- Thickness table: the mean thickness, its standard deviation and the
  maximum thickness.


## Adaptive Threshold

`Segmentation` -> `Thresholding` -> `Adaptive Threshold` marks the voxels that
stand out from their local background, instead of using one threshold for the
whole volume. It is meant for lab CT, where the same material reads darker in
the middle of a sample than at its edge (cupping). With `Air` set to
Automatic, the air around the sample is found (Otsu's method) and left out.

### Parameters
- `Method (enum)`: Contrast (stand out from the background by a fraction of
  its height above the air) or Niblack (by a number of local standard
  deviations). Niblack also marks noise where there are no objects; Contrast
  does not.
- `Objects (enum)`: brighter or darker (pores) than their surroundings.
- `Contrast (double)`: for the Contrast method, how much brighter or darker
  than the background, as a fraction of its height above the air. About half
  the objects' own contrast works well. Default: 0.25.
- `Standard Deviations (double)`: for the Niblack method. Default: 1.5.
- `Background Radius (voxels) (double)`: width of the Gaussian that measures
  the background: a few times the size of the objects, and smaller than the
  scale of the cupping. Default: 10.
- `Air (enum)`: Automatic (the volume holds air around the sample) or None
  (the volume lies wholly inside the sample).
- `Air Level (double)`: the value air would have: 0 for attenuation, -1000
  for Hounsfield units.

### Output
- Label Map: 1 for the objects, 0 elsewhere.


## Beam Hardening Correction

`Tomography` -> `Pre-processing` -> `Beam Hardening Correction` corrects
beam hardening in cone-beam projections before reconstruction: a uniform
material that reconstructs darker in the middle than at its edges (cupping),
with dark streaks between dense parts. It maps each line integral p to
p + c2 p^2 + c3 p^3. The input must be line integrals, -ln(I/I0).

With `Coefficients` set to Fit to This Scan, the coefficients are found as in
the empirical cupping correction of
[Kachelriess, Sourbelle and Kalender](https://doi.org/10.1118/1.2188076): a
thin slab through the middle of the volume is reconstructed, and the
coefficients are those that make the main material there most uniform. This
suits samples made mostly of one material. Manual applies coefficients you
type in, for example those fitted on a uniform phantom scanned with the same
source settings.

### Parameters
- `Coefficients (enum)`: Fit to This Scan or Manual.
- `Polynomial Degree (enum)`: 2 or 3. Degree 3 corrects one material more
  exactly; degree 2 is steadier when other materials are present.
- `Coefficient of p^2`, `Coefficient of p^3 (double)`: for Manual.
- The geometry, as for Cone-Beam FDK: circular orbit (distances, detector
  pixel size and offsets, rotation direction) or vectors from a file.
- `Maximum Threads (int)`: CPU threads to use at most. Default: 8.
- `Compute On (enum)`: Automatic, CPU or GPU (through WebGPU; needs the
  optional wgpu package).

### Output
- The corrected projections.
- A table of the coefficients and of the material's spread in the slab before
  and after.


## Label Object Shape

`Segmentation` -> `Label Analysis` -> `Label Object Shape` measures the size
and shape of every labelled object, for example the output of Connected
Components, in the units of the voxel size. Surface area is estimated with
Crofton's formula over 13 directions, as in MorphoLibJ: on cubic voxels, balls
come out within 0.5 % from a radius of 10 voxels, and flat faces along the
axes come out 10 to 15 % low. Voxels need not be cubic. Labels must be below
2^24.

### Parameters
- `Maximum Threads (int)`: CPU threads to use at most. Default: 8.

### Output
- Object Shapes table, one row per label: volume, surface area, equivalent
  diameter, sphericity (1 for a ball), the full axis lengths of the ellipsoid
  with the same second moments, the centroid, and whether the object touches
  the border of the volume.


## Fill Holes

`Segmentation` -> `Morphology` -> `Fill Holes` fills the holes in the objects
of a label map or mask: background voxels that an object encloses take its
label. A hole is a connected part of the background (through faces) that
cannot reach the border of the volume without crossing an object it touches.
Another object inside a hole keeps its label; with objects inside each other,
a hole takes the label of the innermost one around it. A pocket that two
objects close off together belongs to neither, and a cavity open to the border
is not a hole.

### Parameters
- `Objects (enum)`: All, or One Label.
- `Object Label (int)`: with One Label, fill only the holes whose innermost
  object has this label. Default: 1.
- `Background Label (int)`: Default: 0.

### Output
- The label map with its holes filled.


## Fiber Orientation

`Data Transforms` -> `Material Analysis` -> `Fiber Orientation` measures the
local direction of fibers, or of any elongated structure, with the structure
tensor, as in
[Jeppesen et al.](https://doi.org/10.1016/j.compositesa.2021.106541). The
voxels must be cubic. Choose a noise scale a little below the fiber radius and
an integration scale of about the fiber diameter or more; memory and time grow
with the integration scale.

### Parameters
- `Noise Scale (voxels) (double)`: standard deviation of the Gaussian
  derivatives. Default: 1.
- `Integration Scale (voxels) (double)`: standard deviation of the
  neighbourhood the directions are averaged over. Default: 4.
- `Reference Axis (enum)`: X, Y or Z; the angle is measured to it.
- `Voxels in the Table (enum)`: all, or those above or below `Threshold`,
  such as the fibers alone.
- `Threshold (double)`.
- `Minimum Anisotropy (double)`: leave voxels with no clear direction out of
  the table.
- `Maximum Threads (int)`: CPU threads to use at most. Default: 8.

### Output
- Orientation: per voxel, the angle to the reference axis, the direction as
  three components, and the anisotropy (near 1 where there is one clear
  direction, near 0 where there is none).
- Orientation Tensor table: the orientation tensor of the measured voxels,
  its main direction and the mean angle to the axis.


## Open and Closed Porosity

`Data Transforms` -> `Material Analysis` -> `Open and Closed Porosity` splits
the pore space into open pores, which reach the chosen faces of the volume,
and closed pores, which do not. Pores connect through voxel faces. NaN voxels
are outside the sample; air around the sample counts as pores, so crop it
away or set it to NaN first. As in Bruker's CT-Analyser, total and open
porosity are shares of the whole volume, and closed porosity is the share of
closed pores in the solid and closed pores together.

### Parameters
- `Threshold (double)`.
- `Pores (enum)`: below the threshold, or at or above it.
- `Open To (enum)`: any face (NaN voxels count as outside too), or the X, Y
  or Z faces.
- `Profile Along (enum)`: X, Y or Z.

### Output
- Pores: a label map of 0 for solid, 1 for open pores, 2 for closed pores and
  3 for outside.
- Porosity table: total, open and closed porosity, the number of closed
  pores, and whether the pore space percolates along x, y and z.
- Porosity Profile table along the chosen axis.


## Tortuosity Factor (Diffusion)

`Data Transforms` -> `Material Analysis` -> `Tortuosity Factor (Diffusion)`
simulates steady-state diffusion through one phase, from one face of the
volume to the opposite one, and gives the tortuosity factor
tau = epsilon D / D_eff and the relative effective diffusivity, with the
scheme of TauFactor ([Cooper et al.](https://doi.org/10.1016/j.softx.2016.09.002)).
Unlike the geometric `Tortuosity`, this is the tortuosity factor that battery,
fuel cell and membrane models take. Only the part of the phase that connects
the two faces carries flux. The voxels must be cubic.

The time grows quickly with the size of the volume: on 8 CPU threads a 256^3
volume takes about 2 minutes and 512^3 nearly an hour. On a GPU the solve is
about 100 times faster.

### Parameters
- `Threshold (double)`.
- `Phase (enum)`: the phase the diffusion goes through, below the threshold
  (for example the pores) or at or above it.
- `Direction (enum)`: X, Y or Z.
- `Maximum Threads (int)`: CPU threads to use at most. Default: 8.
- `Compute On (enum)`: Automatic, CPU or GPU (through WebGPU; needs the
  optional wgpu package). The GPU gives the same accuracy.

### Output
- Concentration: the steady-state concentration field.
- Tortuosity Factor table: the tortuosity factor, the relative effective
  diffusivity, the volume fraction, the percolating volume fraction, the
  iterations and the flux mismatch between the two faces.


## Hysteresis Threshold

`Segmentation` -> `Thresholding` -> `Hysteresis Threshold` thresholds with two
values. Voxels past the strong threshold are object for certain; voxels past
only the weak threshold are object when they connect, through other such
voxels, to a strong one. This keeps the faint parts of objects without the
noise that a single low threshold lets in. Both thresholds are inclusive, and
NaN is background.

### Parameters
- `Objects (enum)`: brighter or darker than the background. For darker
  objects the strong threshold is the lower value.
- `Weak Threshold (double)`.
- `Strong Threshold (double)`.
- `Connected Through (enum)`: faces (6 neighbours), faces and edges (18) or
  faces, edges and corners (26).

### Output
- Label Map: 1 for the objects, 0 for the background.


## Random Walker Segmentation

`Segmentation` -> `Segmentation Workflows` -> `Random Walker Segmentation`
segments noisy data whose object and background values overlap. Voxels past
the object threshold seed the objects, and voxels past the background
threshold (and NaN voxels) seed the background. Each voxel in between takes
the label whose seeds a random walker starting there most probably reaches
first, where a step between neighbours is less likely the more their values
differ ([Grady](https://doi.org/10.1109/TPAMI.2006.233)). The data are clipped
to the thresholds and scaled between them, so `Beta` means the same in any
units. Memory is about 70 bytes per voxel; a 256^3 volume takes about 4 to
10 s on 8 threads.

### Parameters
- `Objects (enum)`: brighter or darker than the background. For darker
  objects the object threshold is the lower value.
- `Background Threshold (double)`.
- `Object Threshold (double)`.
- `Beta (double)`: how strongly a difference in value holds a walker back;
  larger values follow edges more closely. Default: 30.
- `Maximum Threads (int)`. Default: 8.

### Output
- Label Map: 1 for the objects, 0 for the background.


## Structure Morphometry

`Data Transforms` -> `Material Analysis` -> `Structure Morphometry` measures
the volume fraction, surface and connectivity of one phase, as reported for
bone, foams, lattices and scaffolds, in the units of the voxel size. The
connectivity follows BoneJ's Connectivity
([Odgaard and Gundersen](https://doi.org/10.1016/8756-3282(93)90245-6)), and
assumes one connected piece of the phase and of its background: remove small
pieces and fill holes first. Crop the volume to the region of interest; NaN
voxels are in neither phase but count in the total volume. On voxels, the
marching cubes surface overestimates a smooth surface by about 9 % on average
with cubic voxels.

### Parameters
- `Threshold (double)`.
- `Phase (enum)`: at or above the threshold, or below it.

### Output
- Morphometry table: total volume, the phase's volume and volume fraction
  (BV/TV), its surface and surface to volume ratio (BS/BV), the Euler
  characteristic, its contribution to the Euler characteristic of what the
  volume was cut from, the connectivity and the connectivity density (Conn.D).


## Degree of Anisotropy

`Data Transforms` -> `Material Analysis` -> `Degree of Anisotropy` measures
how strongly a structure is oriented by the mean intercept length (MIL), as
BoneJ's Anisotropy does: an ellipsoid is fitted to the MIL in 2000 directions,
and DA = 1 - (shortest radius / longest radius)^2, 0 for an isotropic
structure and towards 1 for a strongly oriented one. The MIL is computed
exactly from the marching cubes surface rather than by sampling lines, so it
has no sampling noise; BoneJ reports a few hundredths less on strongly
oriented structures. Cells with a NaN voxel are left out, so NaN can mark the
outside of the region of interest. A small sample of an isotropic structure is
a little anisotropic by chance: compare with a reference volume of similar
size.

### Parameters
- `Threshold (double)`: the surface measured lies between the voxels at or
  above it and those below.

### Output
- Anisotropy table: DA, the ellipsoid's radii (the MIL along its axes), and
  the directions of the longest and the shortest. For plates the shortest is
  their normal; for rods the longest is their axis.


## Non-Local Means

`Data Transforms` -> `Filters & Smoothing` -> `Non-Local Means` removes
Gaussian noise while keeping edges and fine structure: each voxel becomes a
mean of the voxels around it, weighted by how alike the patches around them
are ([Buades, Coll and Morel](https://doi.org/10.1109/CVPR.2005.38);
scikit-image's fast mode). On test volumes the defaults left 25 to 35 % less
error than the best Gaussian blur at light to moderate noise, and about the
same or slightly worse at heavy noise. The noise level is estimated from the
volume unless given; regions of exactly one value, such as a mask outside the
sample, are left out of the estimate. The volume must not contain NaN or
infinite values. It is slow: with the defaults, a 256^3 volume takes about a
minute on 8 threads, and the time grows with the search window.

### Parameters
- `Noise Level (double)`: the standard deviation of the noise, in the units of
  the data; 0 estimates it. Default: 0.
- `Strength (double)`: the filter strength as a multiple of the noise level.
  Higher smooths more and keeps less detail. Default: 0.5.
- `Patch Size (int)`: voxels along each side of the patches compared; an even
  size acts as the next odd one. Default: 5.
- `Search Radius (int)`: how far away, in voxels, to look for similar patches.
  Default: 5.
- `Maximum Threads (int)`: CPU threads to use at most; each needs up to about
  225 MB with the defaults. Default: 8.

### Output
- The denoised volume, in single precision. Supports cancellation.


## Bilateral Filter

`Data Transforms` -> `Filters & Smoothing` -> `Bilateral Filter` smooths noise
while keeping edges: each voxel becomes a mean of its neighbours weighted by a
Gaussian of their distance and a Gaussian of their difference in value
([Tomasi and Manduchi](https://doi.org/10.1109/ICCV.1998.710815)), so
neighbours across an edge much stronger than the noise barely count.
Neighbours outside the volume do not count. On test volumes the defaults left
10 to 20 % less error than the best Gaussian blur at light noise, and about
the same once the noise approached the edge contrast. `Non-Local Means`
removes more noise but is much slower; this filter takes about 2 s on a
256^3 volume with the default smoothing on 8 threads, and the time grows with
the cube of the smoothing. The volume must not contain NaN or infinite values.

### Parameters
- `Smoothing (voxels) (double)`: the standard deviation of the spatial
  Gaussian; neighbours up to twice as far count. At least 0.5. Default: 1.
- `Edge Contrast (double)`: the standard deviation of the Gaussian of
  differences in value, in the units of the data; differences much larger are
  kept as edges. 0 uses 4 times the noise level estimated from the volume.
  Default: 0.
- `Maximum Threads (int)`: CPU threads to use at most; each needs about 60 MB.
  Default: 8.

### Output
- The filtered volume, in single precision. Supports cancellation.

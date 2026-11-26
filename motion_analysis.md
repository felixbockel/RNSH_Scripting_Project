# Motion analysis

## Reference frame

The first successfully segmented frame is treated as the zero-displacement reference. The position of each subsequent frame is compared with this reference, and the mean position for each frame is used to form a displacement vector.

## Chestwall and breast-tissue priority

Chestwall is the primary segmentation target. If it becomes obscured and breast tissue remains detectable, breast-tissue segmentation can provide a secondary motion trace.

## EPID-to-isocentre correction

The report gives the following relationship:

`Motion at isocentre = segmented motion vector × (RadiationMachineSAD / RTImageSID)`

Pixel displacement is then converted to millimetres using the pixel spacing:

`Motion [mm] = pixel spacing × motion at isocentre`

The exact DICOM attribute handling and unit conventions should be checked against the MATLAB implementation before reusing these equations.

## Time series and output

The report describes interpolation of the motion vector for plotting and export of an interpolated displacement vector to a text file. Fraction-level plotting combines individual fraction plots for an overview of whole-breast and SCF motion.

## Important timing caveat

Noisy frames were removed in an earlier processing stage, but their original positions were not stored. This can cause the calculated beam-on time to differ from the actual delivery time. The report explicitly identifies restoration or tracking of missing-frame positions as a future software improvement.

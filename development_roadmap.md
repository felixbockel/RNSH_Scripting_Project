# Development roadmap

This roadmap separates improvements explicitly discussed in the commissioning report from recommended software-engineering work.

## Items identified in the report

- Preserve the original positions of noisy frames so the time axis remains aligned with acquisition.
- Consider combining the early HND preparation stage with the main image-processing workflow.
- Improve automatic reference-field selection for IMRT.
- Investigate segmentation performance for low-MU fields where the chestwall peak is weak or absent.

## Recommended engineering work

1. Map all script entry points, function calls and external dependencies.
2. Replace hard-coded paths with a documented configuration mechanism.
3. Add input validation for folder structures, image dimensions and required metadata.
4. Add logging for frames accepted, rejected and unsuccessfully segmented.
5. Preserve frame indices and acquisition timestamps through every processing stage.
6. Create synthetic test cases for static, known-amplitude and mixed-direction motion.
7. Add regression tests for EPID-to-isocentre and pixel-to-millimetre conversions.
8. Document failure conditions and quantify segmentation success rates on approved, anonymised datasets.
9. Add a reproducible example that contains no patient data.
10. Review MATLAB compatibility and dependency licensing.

## Release criteria

A future release should not be described as clinically validated unless an appropriate validation programme has been completed, documented and authorised.

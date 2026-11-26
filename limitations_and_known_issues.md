# Limitations and known issues

The following limitations are described in the original commissioning report or follow directly from the workflow it documents.

1. **Removed-frame timing:** Very noisy frames are deleted, but their original positions are not retained. This can cause disagreement between calculated and actual beam-on time.
2. **Reproducibility not assessed:** The report explicitly states that reproducibility measurements on different dates were not performed.
3. **Low-MU fields:** The chestwall may not produce a distinct intensity-profile peak, making segmentation unreliable.
4. **Dynamic-field artefacts:** MLC motion, EDW/Yaw effects, bolus and other noise sources can obscure the chestwall or reduce contrast.
5. **IMRT reference field:** The report describes user selection of a reference field for IMRT; automation was discussed as a possible improvement, not a completed feature.
6. **Historical dependencies:** MATLAB R2017a and external HND-reading software are mentioned. Compatibility with current software has not been established.
7. **Clinical data dependency:** The historical workflow uses DICOM geometry information. Public use must not include identifiable clinical data.
8. **Limited verification scope:** Phantom measurements are described, but the report does not establish comprehensive independent validation or clinical deployment readiness.

## Recommended handling

Keep these limitations in the README and commissioning summary. Do not convert reported phantom observations into broad accuracy guarantees. Any future improvement should be tested and documented with versioned test data and explicit acceptance criteria.

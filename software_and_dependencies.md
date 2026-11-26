# Software and dependencies

## Reported environment

- MATLAB R2017a.
- EPID MV cine images stored as `.hnd`.
- iTools is identified as the acquisition/export software in the report; its version field is blank in the source report.
- IALMLToolbox is identified as an external tool used to load and open `.hnd` files.
- DICOM image information is used in the historical workflow for EPID geometry parameters.

## Repository organisation

The public repository separates MATLAB functions into directories whose names begin with `matlab_func`, alongside directories for preprocessing, main workflow orchestration and plotting.

## Dependency audit required

Before documenting a reproducible installation procedure, inspect the source code to establish:
- Exact MATLAB toolboxes and functions used.
- Exact IALMLToolbox version and licensing/availability.
- The actual entry-point script and required MATLAB search paths.
- Expected input file types, DICOM attributes and directory layout.
- Whether the code relies on local paths, machine-specific configuration or clinical-system exports.

No dependency versions beyond those explicitly reported should be assumed.

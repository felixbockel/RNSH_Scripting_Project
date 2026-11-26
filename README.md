# Automated MV Cine Image Processing and Motion Analysis for DIBH Breast Radiotherapy

## Project overview

This repository contains MATLAB scripts developed for a commissioning project investigating automated chestwall and breast-tissue segmentation in megavoltage (MV) cine images acquired during deep inspiration breath-hold (DIBH) breast radiotherapy.

The project explored whether EPID-based cine imaging could be used to assess intrabeam motion during whole-breast and supraclavicular fossa (SCF) treatments. The workflow includes image preparation, enhancement, segmentation, motion calculation and visualisation across treatment fractions.

**Project type:** Research software and radiotherapy commissioning case study  
**Primary language:** MATLAB  
**Original development environment:** MATLAB R2017a (as stated in the commissioning report)

> **Important:** This is a historical research/commissioning project. The repository does not establish clinical validation, current clinical suitability, or readiness for clinical deployment.

## Research and technical scope

- Processing EPID MV cine image data stored in `.hnd` format.
- Image enhancement to reduce background signal, field-edge artefacts and MLC leakage patterns.
- Automated segmentation of chestwall and breast tissue.
- Analysis of frame-to-frame motion during beam delivery.
- Conversion of EPID-projected displacement to isocentre coordinates.
- Aggregation and visualisation of motion across treatment fractions.
- Phantom-based commissioning measurements of segmentation, amplitude and timing.

## Workflow at a glance

1. **Data preparation:** Convert and organise MV cine image data for processing.
2. **Image enhancement:** Reduce unwanted background and image artefacts while retaining useful contrast.
3. **Segmentation:** Identify chestwall and, where required, breast-tissue boundaries.
4. **Motion analysis:** Calculate displacement relative to the first successfully segmented frame.
5. **Fraction-level review:** Combine and plot results from individual fractions.

See [Project overview](docs/project_overview.md), [Workflow](docs/image_processing_workflow.md), and the [workflow diagram](diagrams/processing_workflow.mmd).

## Repository structure

The published repository contains MATLAB script groups organised by processing role:

| Directory | Role indicated by repository naming |
|---|---|
| `matlab_itools_analysis` | iTools-related data handling |
| `matlab_transform_hnd_to_image` | HND image transformation/preparation |
| `matlab_run_all_patients_start_main_script` | Batch initiation across patient/fraction folders |
| `matlab_main_script_image_processing_workflow_V4_auto` | Main image-processing workflow |
| `matlab_func_*` directories | Functions used by the processing workflow |
| `matlab_plot_all_data` | Plotting of processed data |

The exact function-call graph and all runtime dependencies have not been independently audited. Directory names are therefore descriptive indicators, not a substitute for inspecting each MATLAB file.

## Commissioning report

The original repository README contains the detailed commissioning report and its 17 figures. **Retain that report and its original image assets when integrating this documentation.** A recommended arrangement is:

- Move the existing report into `docs/commissioning_report.md` only after checking and updating every relative image link; or
- Keep the existing report as a separate `docs/commissioning_report/` document with its figure assets alongside it.

Do not delete the existing report or its images as part of replacing the repository landing page. This documentation supplement does not contain the original figure binaries.

## Key reported commissioning observations

The original report describes phantom measurements using a CIRS abdominal phantom and HexaMotion platform. Reported observations include:

- Two static phantom measurements with a reported segmentation error of 0.1 mm in each measurement.
- A lateral phantom motion of ±5 mm (10 mm total) with a measured amplitude of approximately 10 mm.
- A timing comparison of 436 MV images acquired at 9.5 frames per second (approximately 45.89 seconds) against a stated machine beam-on time of 45.6 seconds.
- Under the described 340° gantry test conditions, reported EPID-projected amplitudes were approximately 10 mm for combined lateral and anterior/posterior motion, 9 mm for lateral motion, and 4 mm for anterior/posterior motion.

These are values reported in the historical commissioning document; they should not be interpreted as independent validation or a general performance specification.

## Important limitations

- The original workflow removes noisy frames without retaining their original frame positions. This can affect the relationship between plotted time and actual beam-on time.
- Reproducibility measurements across different measurement dates were explicitly reported as not performed.
- Segmentation can be difficult in low-MU fields where the chestwall does not produce a distinct intensity-profile peak.
- Dynamic delivery, MLC motion, EDW/Yaw effects, bolus and image noise can reduce segmentation reliability.
- IMRT reference-field selection was described as requiring user input.
- The original software and dependencies are historical; current MATLAB compatibility has not been established.

See [Limitations and known issues](docs/limitations_and_known_issues.md).

## Data privacy and safe use

Do not commit patient-identifiable information, clinical DICOM files, raw `.hnd` data, treatment exports, identifiable screenshots, patient names, local clinical paths, credentials or other confidential information. Use synthetic or appropriately anonymised example data only, and confirm institutional approval before publishing any clinical-derived material.

The historical report describes a folder naming convention that could include patient identifiers. This documentation intentionally replaces that instruction with anonymised identifiers. Review the complete Git history as well as the current working tree before public release.

## Getting started

The exact installation and execution procedure depends on the MATLAB files and external tools available in the original development environment. Before attempting to run the workflow:

1. Inspect the MATLAB scripts and establish the actual entry point and function dependencies.
2. Confirm the MATLAB release and required toolboxes.
3. Confirm availability and licensing of any external HND-reading tools.
4. Prepare only approved, anonymised test data using the folder structure expected by the scripts.
5. Test each processing stage on non-clinical data before considering any broader use.

This repository documentation does not provide a validated clinical operating procedure.

## Documentation

- [Project overview](docs/project_overview.md)
- [Image-processing workflow](docs/image_processing_workflow.md)
- [Segmentation methodology](docs/segmentation_methodology.md)
- [Motion analysis](docs/motion_analysis.md)
- [Commissioning and verification](docs/commissioning_and_verification.md)
- [Limitations and known issues](docs/limitations_and_known_issues.md)
- [Software and dependencies](docs/software_and_dependencies.md)
- [Development roadmap](docs/development_roadmap.md)
- [Public repository review](PUBLIC_REPOSITORY_REVIEW.md)
- [Licence considerations](LICENSE_CHOICE.md)

## Citation and acknowledgement

If this repository is used or discussed, cite the repository and the original commissioning report. The references listed in the original report should be retained with that report. No claim of authorship, institutional endorsement or clinical approval is implied by this documentation.

## Status

Historical research and commissioning software. Documentation has been added to clarify the reported workflow and its limitations; the MATLAB source code has not been modified or independently validated as part of this documentation package.

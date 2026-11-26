# Public repository review

## High-priority privacy and confidentiality checks

The historical README describes a folder naming convention that may contain patient IDs or names. Do not retain that instruction in public-facing documentation. Use neutral identifiers such as `subject_001` and `fraction_001`.

Before public release, inspect:
- Current tracked files and untracked files.
- Every commit in Git history, including deleted files.
- MATLAB scripts for patient names, local paths, usernames, network shares and credentials.
- DICOM files, `.hnd` files, treatment exports and image screenshots.
- Plots and text outputs for patient identifiers or dates that could identify an individual.
- References to internal clinical systems, workflows and institution-specific details.

The published report mentions clinical DICOM data and ARIA as part of the historical workflow. Do not publish clinical exports or patient data. Confirm that institutional policy permits publication of any clinical-system names, machine details, images and commissioning information.

The published README also names a colleague in the description of a helper script. Personal names should be removed unless the person has explicitly agreed to public attribution.

## Technical quality checks

- Verify every MATLAB script and function dependency.
- Check for absolute paths and machine-specific assumptions.
- Confirm external software versions and licensing.
- Ensure the figure links in the commissioning report remain valid after any file move.
- Preserve the statement that reproducibility testing was not performed.
- Preserve the missing-frame timing limitation.
- Do not describe the project as clinically validated or production-ready.

## Recommended repository metadata

Suggested description:

`MATLAB research software for processing MV cine images and analysing chestwall motion during DIBH breast radiotherapy.`

Suggested topics:
`matlab`, `radiotherapy`, `medical-physics`, `image-processing`, `EPID`, `DIBH`, `motion-analysis`, `commissioning`

These metadata suggestions should be checked against institutional publication requirements.

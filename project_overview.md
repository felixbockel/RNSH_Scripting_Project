# Project overview

## Purpose

The project investigated automated segmentation of chestwall and breast tissue in MV cine images acquired during DIBH breast radiotherapy. The intended analysis was to estimate intrabeam motion during whole-breast and supraclavicular fossa (SCF) treatment fields.

The commissioning report describes the use of EPID-based MV cine imaging as an internal imaging surrogate for chestwall motion. It also discusses the potential value of breast-tissue segmentation when the chestwall is obscured during beam delivery.

## Clinical and technical context

DIBH is used in left-sided breast radiotherapy to increase separation between the target and organs at risk, including the heart and ipsilateral lung. The report considers the limitations of external surrogates for representing chestwall motion, particularly when comparing whole-breast and more superior SCF treatment regions.

The project aimed to examine whether cine images acquired during beam-on could support retrospective assessment of chestwall motion and breath-hold maintenance.

## Development and dataset context

The report states that MATLAB R2017a was used and that seven left-sided breast cancer patients treated on a Varian Trilogy under DIBH guidance were used to guide optimisation of the in-house segmentation approach.

This historical description is not permission to publish patient-level information. Any public examples must be synthetic or appropriately anonymised and approved for release.

## Intended outputs

The described workflow generates segmentation data for individual image frames, motion vectors relative to the first segmented frame, plots of displacement over beam-on time, and summary plots across fractions.

## Scope boundaries

The project is presented as a research software and commissioning case study. The reported tests do not establish a complete clinical validation, reproducibility across dates, or suitability for automated clinical decision-making.

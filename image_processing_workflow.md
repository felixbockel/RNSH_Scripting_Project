# Image-processing workflow

## Overview

The commissioning report describes a multi-stage process that begins with EPID MV cine data and ends with motion plots and exported displacement data.

## 1. Data preparation

The original workflow uses `.hnd` files and an external HND-reading tool identified in the report as IALMLToolbox. The report describes conversion of image data and removal of very noisy frames before segmentation.

A key limitation is that the positions of removed frames were not retained. Consequently, the time axis calculated downstream may not exactly represent the original beam-on timeline.

## 2. Input organisation

The historical instructions describe a hierarchy of patient, fraction and field folders, with an `Analysis` folder used for derived data. For any public or shared example, replace patient identifiers with neutral identifiers such as `subject_001` and `fraction_001`.

The original report also describes DICOM image information being used to obtain EPID panel SID and SSD-related geometry for isocentre correction. Clinical DICOM files and exports must not be placed in a public repository.

## 3. Image enhancement

The reported enhancement sequence includes:
- Grey-value thresholding to reduce background signal.
- Fourier transformation and low-pass filtering to suppress high-intensity field-edge artefacts.
- Median filtering to reduce stripe-like artefacts associated with MLC leakage.
- Contrast enhancement intended to retain a useful intensity profile for segmentation.

## 4. Segmentation

The workflow identifies chestwall and breast-tissue boundaries. Chestwall segmentation is based on intensity-profile maxima, with an alternative peak considered when bolus produces a stronger signal. Breast-tissue segmentation uses a field-edge technique after a grey-value threshold approach proved unstable across images.

SCF images are rotated by 90 degrees to align the chestwall orientation with the segmentation approach described for whole-breast images.

## 5. Analysis and outputs

The report describes segmentation matrices in which columns represent image frames and rows represent segmentation positions. Failed segmentation entries are represented by NaN values. The downstream analysis calculates displacement and exports an interpolated motion vector in a text file.

## Script mapping caution

The published repository folder names do not exactly match all historical script filenames mentioned in the report. Before changing entry points, moving files or renaming directories, inspect the MATLAB source and map the actual function calls.

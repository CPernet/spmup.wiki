# Quality Assurance for your Anatomical Data

[spmup_anatQA.m](https://github.com/CPernet/spmup/blob/master/QA/spmup_anatQA.m) implements some of the anatomical QA measures from the [Preprocessed Connectome Project Quality Assurance Protocol (QAP)](http://preprocessed-connectomes-project.org/quality-assessment-protocol/):
- Signal-to-Noise Ratio (SNR), i.e. the mean intensity within grey and white matter divided by the standard deviation of the values outside the brain
- Contrast to Noise Ratio (CNR), i.e. the mean of the white matter intensity values minus the mean of the grey matter intensity values divided by the standard deviation of the values outside the brain
- Foreground to Background Energy Ratio (FBER), i.e. the variance of voxels in grey and white matter divided by the variance of voxels outside the brain (if the background is 0 like in a FLAIR image, the standard deviation of white matter is used instead);
- Entropy Focus Criterion, (EFC), i.e. the entropy of voxel intensities proportional to the maximum possible entropy for a similarly sized image

# Inputs

```matlab
anatQA = spmup_anatQA(anatomical image,gray matter tissue,white matter tissue,'figure','save')
```

- the anatomical image is the full name (i.e. with path) of the nifti file to analyze
- gray matter tissue and white matter tissue are images of tissue in the same space as the anatomical image 
- 'figure' can be turned 'on' or 'off' or 'save' in which case a spmup_QC.ps is save on the drive

# Outputs

anatQA is a structure with the following fields: SNR, CNR, FBER, EFC.

# Unit test

[ut_anatQA.m](https://github.com/CPernet/spmup/blob/master/unit_test/ut_anatQA.m) simulates random values in gray/white/background and pass those images to spmup_anatQA.m and it compares results and expected values (internal computations from generated values)
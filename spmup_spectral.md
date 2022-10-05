# Checking image spectrum 

[spmup_spectral.m](https://github.com/CPernet/spmup/blob/master/QA/spmup_spectral.m) computes the spatial power spectrum (i.e. abs(fft)^2) per slice and average power values of all the same frequencies

## Usage

```matlab
[f,outliers] = spmup_spectral
[f,outliers] = spmup_spectral(P)
[f,outliers] = spmup_spectral(P,M)
[f,outliers] = spmup_spectral(P,M,'figure','on/save/off')
```
If called with no input, the user is prompted. `P` is the 3D volumes / 4D volume name.

## Options

It is possible to mask a binary mask `M`, overwise one is computed using [spmup_auto_mask](https://github.com/CPernet/spmup/blob/master/utilities/spmup_auto_mask.m). Finally, a `figure` can be generated.

## Outputs

`f` is the average frequency power for each image and slice
`outliers` is a binary flagging outliers per volume and slice over the averaged frequencies



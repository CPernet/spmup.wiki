# Checking image spectrum 

[spmup_spectral.m](https://github.com/CPernet/spmup/blob/master/QA/spmup_spectral.m) computes the spatial power spectrum (i.e. abs(fft)^2) per slice and average power values of all the same frequencies

```matlab
[f,outliers] = spmup_spectral
[f,outliers] = spmup_spectral(P)
[f,outliers] = spmup_spectral(P,M)
[f,outliers] = spmup_spectral(P,M,'figure','on/save/off')
```
Usage


Options


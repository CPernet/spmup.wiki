# Despiking with SPMUP

As part of a pre-processing pipeline one may want to 'despike' data, i.e. remove artefactual high/low amplitude signals. This can be performed by called [spmup_despike.m](https://github.com/CPernet/spmup/blob/master/utilities/spmup_despike.m).  

## Usage
```matlab
[despiked,filtered,spmup_despike_log] = spmup_despike;  
[despiked,filtered,spmup_despike_log] = spmup_despike(P);  
[despiked,filtered,spmup_despike_log] = spmup_despike(P,M);  
[despiked,filtered,spmup_despike_log] = spmup_despike(P,[],flags);   
[despiked,filtered,spmup_despike_log] = spmup_despike(P,M,flags);  
```

If called with no input, the user is prompted. Possible inputs are P the names of the fMRI images (time-series) or the 4D matrix of data, and M the name of the mask or the 3D binary (see spm_select.m for format). 'Flags' is a structure flagging which options use.
    
## Options  

```matlab
flags = struct('auto_mask','on','method','median','savelog','on');
```

- flags.auto_mask,'off' or 'on'. If M is empty [], auto_mask is 'on' but if auto_mask is set to 'off' the user is                      prompted to select a mask.  
- flags.method is 'median' or any of the option of the [smooth](https://uk.mathworks.com/help/curvefit/smooth.html) Matlab function. In any case, the span is a function of the [autocorrelation](https://github.com/CPernet/spmup/blob/master/utilities/spmup_autocorrelation.m) unless the window is specified.  
- flags.window defines the number of consecutive images to use to despike the data; for instance flags.method = 'median'                           and flags.window = 3 means that each data point is 1st substituted by a moving 3 points median and the resulting                         fit is used to determine outliers (see below)  
- flags.skip defines the number of initial images to skip. Often despiking is the 1st step in preprocessing and                     therefore some initial scans needs to be discarded because the series hasn't reach stady-state (unless prescan                           normalizalise or images have been discarded already)  
- flags.savelog is 'on' or 'off' to save QC information as `spmup_despike_log.mat`

## Outputs

- despiked is either the list of despiked images saved onto disk or the despiked data matrix, matching the input P.  
- filtered corresponds to the data after median smoother (despiked images comes from the difference to these filtered mages), again as images saved onto disk or as a data matrix, matching the input P.  
- data are written with the prefix despiked i.e. `despiked_*.nii`. 
- spmup_despike_log reports on the flags used, as well as summary statistics of the window sizes if autocorrelation was used (min. [model](https://en.wikipedia.org/wiki/Mode_(statistics)) max.), and of the root mean square difference between the observed and despiked data (min. [model](https://en.wikipedia.org/wiki/Mode_(statistics)) max.). The coordinate of the maximum and time courses of observed and computed data are also returned for a quick plot.

The percentage of time points changed and the RMS are also saved as volumes (`*rec-despikedPercentChange.nii` & `rec-despikedRMS.nii`) allowing to easily QC the despiking process. 

## Method

The algorithm proceeds as follow: (1) unless specified, get the autocorrelation value at each voxel (see [spmup_autocorrelation.m](https://github.com/CPernet/spmup/blob/master/utilities/spmup_autocorrelation.m)); (2) smooth the data, by default using a median filter; (3) compute the robust standardized difference (Difference/tandardized median absolute deviation) and find outliers ( values below c1=2.5 and above c2=4) ; (4) substitute outlying values by their closest value on a curve (c1+(c2-c1)*tanh((s-c1)/(c2-c1)) + smoothed value). Although the smoothing method is different, the detection of spikes and interpolation follows AFNI [3dDespike](http://afni.nimh.nih.gov/pub/dist/doc/program_help/3dDespike.html).  

## Unit test

The function is tested against [ut_despike.m](https://github.com/CPernet/spmup/blob/master/unit_test/ut_despike.m) comparing some random sin functions to the median filter provided by Matlab.
 


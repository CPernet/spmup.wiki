# Despiking with SPMUP

As part of a pre-processing pipeline one may want to 'despike' data, i.e. remove artefactual high/low amplitude signals. This can be performed by called [spmup_despike.m](https://github.com/CPernet/spmup/blob/master/spmup_despike.m).  

## Usage
[despiked,filtered] = spmup_despike  --> the user is prompted  
[despiked,filtered] = spmup_despike(P) --> P the names of the fMRI images (time-series) or the 4D matrix of data  
[despiked,filtered] = spmup_despike(P,M) --> M the name of the mask or the 3D binary  
[despiked,filtered] = spmup_despike(P,[],flags)  
[despiked,filtered] = spmup_despike(P,M,flags) --> flags defines options to be used
    
## Options  
- flags.auto_mask,'off' or 'on'. If M is empty [], auto_mask is 'on' but if auto_mask is set to 'off' the user is                      prompted to select a mask.  
- flags.method is 'median' or any of the option of the [smooth](https://uk.mathworks.com/help/curvefit/smooth.html) Matlab function. In all cases the span is function of the [autocorrelation](https://github.com/CPernet/spmup/blob/master/spmup_autocorrelation.m) unless window is specified.  
- flags.window defines the number of consecutive images to use to despike the data; for instance flags.method = 'median'                           and flags.window = 3 means that each data point is 1st substituted by a moving 3 points median and the resulting                         fit is used to determine outliers (see below)  
- flags.skip defines the number of initial images to skip. Often despiking is the 1st step in preprocessing and                     therefore some initial scans needs to be discarded because the series hasn't reach staty-state (unless prescan                           normalizalise)  

## Outputs

- despiked is either the list of despiked images save onto disk or the despiked data, matching the input P  
- filtered corresponds to the data after median smoother (despiked images comes from the difference to these filtered mages)  
- data are written with the prefix despiked_  
- a log file a written with the data and the window and the root mean square difference can be visualized using [spmup_review_despike_log.m](https://github.com/CPernet/spmup/blob/master/spmup_review_despike_log.m)
![Example of despiking (left window, right RMS)](https://github.com/CPernet/spmup/blob/figures/despiked.jpg)

## Method used

Spikes are detected as being outliers in the residuals data, which are then filtered, and the data are recreated from the smoothed residuals. Although the smoothing method is different, the detection of spikes and interpolation follows AFNI [3dDespike](http://afni.nimh.nih.gov/pub/dist/doc/program_help/3dDespike.html).  

## Unit test

The function is tested against [ut_despike.m](https://github.com/CPernet/spmup/blob/master/unit_test/ut_despike.m) comparing some random sin functions to the median filter provided by matlab.
 


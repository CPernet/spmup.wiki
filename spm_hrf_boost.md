If the hrf doesn't fit properly the data, the magnitude of the beta value is biased. Some information can be recovered using the 1st and 2nd derivatives. This function takes a SPM.mat and related files to create boosted beta parameters and con images. Those new images can then be entered into the 2nd level analysis. This usually improves your results by having more signal.

FORMAT
spm_hrf_boost
spm_hrf_boost(SPM_location,shift)

if no input, the user is prompted to select a SPM.mat and enter the time delay allowed around the hrf peak.

INPUT
SPM_location is the full name of the SPM.mat (like cyril/home/docs/matlab/my_super_expe/SPM.mat)
shift is time shift allowed around the hrf peak - default is 2.5 sec

OUTPUT created in /hrf_boost
beta_XXXX.hrd and .img corresponding to the boosted hrf
con_XXXX.hrd and .img that combined hrf regressors

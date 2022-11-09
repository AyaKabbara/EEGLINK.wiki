# Connectivity methods in EEGLINK:
* the phase locking value (PLV)
* the phase lag index (PLI)
* the weighted phase lag index (wPLI)
* the amplitude envelope correlation (AEC)
 
# Frequency bands:
* Delta (0.1-3 Hz)
* Theta (3-7 Hz)
* Alpha (7-13 Hz)
* Beta (13-25 Hz)
* Gamma (25-45 Hz)
* Broadband (0.1-45 Hz)
* Custom band where the minimum and the maximum frequency are defined by the user

# Approaches:
* Static: One connectivity matrix is computed for the signal/epoch
* Dynamic: Using a sliding window, consecutive connectivity matrices are computed. The sliding window length used in the dynamic connectivity assessment is automatically calculated in a way to guarantee a minimal sufficient number of cycles. Users have the possibility to choose an overlap percentage of the sliding window. After this step, all the generated connectivity matrices can be accessed in the database panel  and illustrated in the visualization panel. 

# How to run?
## For a single signal:
Right click on a source reconstructed signal, then run the connectivity analysis after customizing the parameters. 

## For many epochs:
We also offered the possibility to run the connectivity analysis on many reconstructed epochs with a single click. To do that, right click on a subject then click on Connectivity, select epochs and run.

## For many subjects:
Right click on Subjects, then click on Connectivity, select subject epochs and run.
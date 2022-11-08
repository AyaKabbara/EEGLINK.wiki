# Aim:

This module aims at reconstructing the cortical signals from scalp EEG data, i.e. determining the position, orientation, and magnitude of dipolar sources S. 

# Supported algorithms:
* weighted minimum norm estimate (wMNE)
* exact low-resolution brain electromagnetic tomography (eLORETA)
* Standardized LOw Resolution brain Electromagnetic TomogrAphy approach (sLORETA)
* linearly constrained minimum variance (LCMV)
* dynamical Statistical Parametric Mapping (dSPM) 

# Available atlases:

* The Desikan-killiany atlas - 68 ROIs
* The Destrieux atlas - 148 ROIs 
* The Brainnetome atlas - 210 ROIs

# Functions for regional time series computation:

* Mean: Average the signals of all the vertices inside the ROI.
* PCA: Take the first mode of the PCA decomposition of all the ROI signals.
* Fast PCA: Same as PCA function, but computes the first PCA decomposition based only on a subset of the most powerful ROI signals.
* Mean(norm): Average the absolute values of all the ROI signals: mean(abs(signal))
* Max: For each time point, get the maximum across all the ROI vertices.
* Signed maximum: m = max(abs(signal)), scout = sign(signal(m)) * m
* Power: Average the square of all the signals: mean(signal^2).
* Project directly on ROIs: take the activity of the centroid.

# Head model computation
Before solving the inverse solution, EEGLink finds the forward model using the boundary element method (BEM). It uses three realistic layers (scalp, inner skull, outer skull) that are defined based on the chosen anatomy. The user can choose to use the default anatomy (ICBM152), or import a freesurfer anatomy. Moreover, the computation of the headmodel will take into account the conductivity parameters defined by the user. 
 
# Noise covariance computation

It is important to mention also that the default noise covariance used in the inverse solution is the identity matrix. However, it is more recommended to compute the noise covariance matrix using one of the recordings (Right click on an epoch - Compute the noise covariance matrix). 

# How to run?
### For a single epoch/signal: 
right click on the desired signal then reconstruct sources
### For many epochs: 
right click on a subject, select reconstruct sources, choose epochs and run
### For many subjects: 
right click on Subjects, select reconstruct sources, choose subjects' epochs and run
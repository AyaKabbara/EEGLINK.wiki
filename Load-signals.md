# Supported formats

EEGLink supports some of the most commonly used EEG formats: raw (EGI), mat (Matlab array), set (EEGLAB set), mat (EEGLAB), gdf, bdf, cnt.  
![](https://github.com/AyaKabbara/EEGLINK/figures/wiki2.jpeg)

# Load single subject

To load a single subject, one should simply select the extension of the data format and identify its location. Depending on the selected extension, the toolbox may ask the user to specify the location of the channel location file (Figure 3). Supported channel location files are xyz, sph, txt, elp, eps, loc. 

# Load a set of subjects

Users can also directly import a dataset of several subjects structured in one of the following formats:
### EEGlink set: 
It consists of a Matlab cell array where each cell contains a Matlab structure with the following fields: 
* sname, the subject name
* data, a Matlab matrix of dimension: number of channels x number of samples
* srate, the sampling rate
* channelfile, the channel location file

### BIDS set: 
The Brain Imaging Data structure (BIDS) standard for neuroimaging data organization was first established for MRI and fMRI. It is based on simple file formats and folder structures that were recently extended to MEG/EEG. EEGLink provides the opportunity to import the BIDS database easily when clicking on the corresponding menu item. 

### EEGLink database: 
EEGLink allows users to save all the software workspace before quitting,  and reload it at another time. 
Examples of each data format are located in '/data' directory.
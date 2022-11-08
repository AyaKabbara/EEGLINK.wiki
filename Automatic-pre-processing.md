# Introduction
EEGLink integrates a fully automatic algorithm for preprocessing EEG signals. The algorithm, inspired from the Automagic algorithm, mainly combines linear filtering, amplitude-based adaptive thresholding, Blind Source Separation (BSS) and channel interpolation/rejection. The main objective of this module is to provide a “push button” algorithm that can automatically de-noise EEG signals recorded during resting-state or during cognitive tasks. 

# How to run?
## For a single signal:
Right click on a scalp signal or epoch, then run the automatic pre-processing after customizing the parameters. To better know how to precise these parameters, users may refer to [Automagic wiki page](https://github.com/methlabUZH/automagic/wiki)

## For many epochs:
We also offered the possibility to run the pre-processing algorithm on many epochs with a single click. To do that, right click on a subject then click on Preprocess, select epochs and run.

## For many subjects:
Right click on Subjects, then click on Preprocess, select subject epochs and run.

Ultimately, the pre-processed signal/epoch will be automatically added to the tree database.
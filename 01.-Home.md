# Welcome to EEGLINK wiki!

## Software overview

EEGLink is an open-source software written using Matlab R2019a. Its graphical interface is written in Java/Swing embedded in Matlab scripts. Through the graphical user interface, users could access all the software functions without any direct interaction with the Matlab environment. Thus, no programming skills are needed. 

## Run EEGLINK

1. Download a copy of all the files in this repository by cloning the
[git](https://git-scm.com/) repository:
 git clone https://github.com/AyaKabbara/EEGLINK.git
 or [download a zip archive](https://github.com/AyaKabbara/EEGLINK.zip).

2. Start Matlab and change your working directory to the root folder EEGLINK.

3. Type EEGLink in Matlab command window.

## EEGLINK Graphical User interface

The graphical interface is composed of three main panels: 
- The Database panel: It includes a tree listing all the imported subjects along with the derived raw and preprocessed signals/epochs, reconstructed signals/epochs, and the identified static and dynamic networks. 
- The Visualization panel: Once the user clicks on one of the signals/networks of the database tree, the visualization panel will automatically illustrate the corresponding data in the visualization panel. In addition, users could select a specific time window, and the illustrated figure will change in an interactive way.  
- The features panel: By clicking on one of the signals/networks of the database tree, the information panel automatically reports the corresponding details including the subject name, the number of channels and samples, and the type of the selected data (i.e static/dynamic connectivity matrix, scalp/source signal). 

![](https://github.com/AyaKabbara/EEGLINK/figures/wiki1.jpeg)

One can notice that the items integrated at the top-level software menubar were chosen in a way to let the users navigate in a way to successfully figure out where to click to get where they need to go with little trial and error. Particularly, a right click on each signal/network will pop up a specific contextual menu that guides the user to the next expected processing functions. This helps the user to access the multiple software features only when needed, and avoids the presence of a long software menubar. All the signals, networks, statistical results could be saved in Matlab structures .mat. 

## Workflow

A typical workflow in EEGLINK is to start by loading signals, dividing them into epochs, and preprocessing them. This will be followed by reconstructing the source signals and the underlying cortical brain networks. 
After that, one can decide to conduct one of the study analysis: group analysis or dynamic analysis. 
All these substeps will be detailed. 

# Aim:

Many motor, sensory and cognitive functions rely on dynamic reshaping of functional brain connectivity. Tracking these rapid changes is crucial to understand the information processing of the brain during rest and task, health and disease. One of the proposed methods used to explore the brain dynamics is to decipher the brain activity into repetitive “brain network states (BNS)” where each state presents a unique spatial organization. This is generally done using several dimensionality reduction or clustering approaches. In EEGLink, we relied on a  previously validated “Microstate-EEGLAB toolbox (MST)”, which provides the ability to run microstate analysis on both ERP and spontaneous (e.g. resting state) EEG.

# Clustering algorithms:

* K-means
* Modified K-means
* Atomize and Agglomerate Hierarchical Clustering (AAHC)
* Topographic Atomize and Agglomerate Hierarchical Clustering (TAAHC)
* Variational Microstates

# How to run?
* Subject-level: The subject-level analysis consists of identifying the brain network states of the epochs selected by the user. This can be accessed by clicking on the top-level menu item “Study” then selecting dynamic analysis then selecting the subject-level case. The selected epochs can be concatenated, or averaged based on the user choice. 
* Group-level: EEGLink offers the possibility to extract the network states over two groups. This is done by temporally concatenating the connectivity matrices, and doing a single segmentation to allow correspondence of states between groups. In this case, all the selected epochs  are concatenated.
# Aim:
Investigating the network difference between two groups (patients vs healthy controls for instance) is a topic of great interest. This investigation can be performed to extract the connections (i.e edges) or the regions (i.e nodes) that are significantly different between the two groups.

# Edge-wise exploration: 
One of the robust tools to conduct the node-wise difference analysis is the network-based statistics toolbox (NBS). By incorporating NBS, EEGLink controls the family-wise error rate (in the weak sense) when mass-univariate testing is performed at every connection comprising the graph. To potentially offer a substantial gain in power, the NBS exploits the extent to which the connections comprising the contrast or effect of interest are interconnected. 
Via EEGLink, users can test the edge-wise group difference with the ability to select between using NBS or the false-discovery rate (FDR) approach, and manipulate some important statistical parameters such as the significance level,  the t-test threshold and the number of permutations. 
 
# Node-wise exploration: 
In terms of the most commonly used graph measures, EEGLink identifies the significant nodes showing statistical difference between the two groups using Wilcoxon ranksum test with a significance level selected by the user. To deal with the multiple comparison problem, Bonferroni correction and FDR are used, and the results of the two correction approaches are generated. 

# How to run?
In practice, the group-level analysis can be run by clicking on the top-level menu item named ‘Study’, choosing the ‘group-level analysis’, selecting the subjects of each group, and choosing whether to conduct edge or node-wise comparison. All group epochs within the same frequency band will be concatenated and compared to the epochs of the second group.
Once the analysis is performed, the user can visualize the significant connections/regions on the cortical surface obtained in each frequency band by clicking on the corresponding button. Here, EEGLink offers a direct link to BrainNetViewer and the user can change the visualization settings to generate a final desired figure. 

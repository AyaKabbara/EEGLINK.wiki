Users could divide their signals into epochs of specific lengths in both rest and task-directed paradigms.

# Resting-state paradigm: 

Users should specify the epoch length and the overlapping length (0 signifies that epochs are non-overlapping)

# Task-related paradigm:
Here, epochs are extracted time-locked to events of interest. The user should import the event file structured in a Matlab structure with the following fields:
* 	time, the latency of the event (in seconds)
* 	name, the name of the event
The resultant epochs will be added automatically to the database tree so that users could access and plot easily. 

# How to run?
Right click on a scalp signal, then press 'divide signal into epochs' option from the contextual menu. 

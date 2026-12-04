# Importing EEG data

EEGLINK supports **continuous** and **epoched** recordings, at the subject and study level, so resting-state and task data can be analysed in the same project.

## Supported formats

- EEGLAB `.set` files
- MATLAB arrays
- EDF / BDF
- GDF
- CNT

(where the corresponding readers are available in the MATLAB/EEGLAB environment)

## Importing several subjects

- **EEG-BIDS datasets:** multi-subject datasets organized according to the EEG-BIDS standard can be imported directly.
- **EEGLINK study structures:** a study/database structure lets you import and reload many subjects at once while keeping the project organization.

> [Describe here the expected folder structure and file naming for a multi-subject import.]

## Importing MATLAB arrays

> [Describe the expected variables: data matrix (channels × time points), sampling frequency, channel names and positions.]

## Channel positions

Channel locations are needed for source reconstruction. Check that your electrode positions are correctly assigned after import.

Next step: [[05. Epoching]].

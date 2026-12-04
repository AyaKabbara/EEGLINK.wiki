# Projects and the database

EEGLINK organizes all your work in a **project**, displayed as a tree in the left panel.

## Structure

```
Project
└── Study (e.g. Patients, Controls, Condition A)
    └── Subject
        ├── Raw EEG
        ├── Epochs
        ├── Preprocessed EEG
        ├── Source signals
        ├── Connectivity (static or dynamic)
        ├── Graph measures
        ├── Microstates
        └── Brain Network States
```

## Key principles

- **Nothing is overwritten.** Each processing step creates a **new object**, linked to the object it was computed from. You can always go back to an earlier stage.
- **Alternative analyses can coexist.** For example, you can reconstruct the same recording with two inverse methods, or compute two connectivity measures, and compare the results.
- **Traceability.** Because every object is linked to its parent, you can see how a result was obtained.
- **Right-click to continue.** Right-click any object to see the analyses available at that stage.
- **Saving.** Signals, networks and statistical results can be saved as MATLAB `.mat` files.

Next step: [[04. Importing EEG data]].

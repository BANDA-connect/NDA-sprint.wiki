Experiment XML Schema Definitions (XSDs)
========================================

XSD Organization
----------------

There are 6 schema files:

* [NDA.experiment](https://github.com/BANDA-connect/NDA-sprint/blob/master/NDAExperimentXSDs/NDA.experiment.xsd)
* [NDA.common](https://github.com/BANDA-connect/NDA-sprint/blob/master/NDAExperimentXSDs/NDA.common.xsd)
* [NDA.eeg_experiment](https://github.com/BANDA-connect/NDA-sprint/blob/master/NDAExperimentXSDs/NDA.eeg_experiment.xsd)
* [NDA.eye_experiment](https://github.com/BANDA-connect/NDA-sprint/blob/master/NDAExperimentXSDs/NDA.eye_experiment.xsd)
* [NDA.fmri_experiment](https://github.com/BANDA-connect/NDA-sprint/blob/master/NDAExperimentXSDs/NDA.fmri_experiment.xsd)
* [NDA.egg_experiment](https://github.com/BANDA-connect/NDA-sprint/blob/master/NDAExperimentXSDs/NDA.egg_experiment.xsd)

### [NDA.experiment](https://github.com/BANDA-connect/NDA-sprint/blob/master/NDAExperimentXSDs/NDA.experiment.xsd)

This is the top level schema, which imports all the other schemas and contains the root element, EXPERIMENT with a choice of experiment type.  To add new experiments one simply needs t import the experiment-specific schema and add this as a choice.

### [NDA.common](https://github.com/BANDA-connect/NDA-sprint/blob/master/NDAExperimentXSDs/NDA.common.xsd)

This contains type definitions that are common across experiment types.  This includes type definitions for the individual experiment elements. Experiment elmements are shared across experiment types, so if one wants to add an element, extend/modify a type definition they only need to so in this file.

### [NDA.eeg_experiment](https://github.com/BANDA-connect/NDA-sprint/blob/master/NDAExperimentXSDs/NDA.eeg_experiment.xsd)

Contains the structure for EEG experiments, including which elements are available and which are required.  Imports NDA.common for type definitions.

### [NDA.eye_experiment](https://github.com/BANDA-connect/NDA-sprint/blob/master/NDAExperimentXSDs/NDA.eye_experiment.xsd)

Contains the structure for Eye Tracking experiments, including which elements are available and which are required. Imports NDA.common for type definitions.

### [NDA.fmri_experiment](https://github.com/BANDA-connect/NDA-sprint/blob/master/NDAExperimentXSDs/NDA.fmri_experiment.xsd)

Contains the structure for EEG (Electroencephalogram) experiments, including which elements are available and which are required. Imports NDA.common for type definitions.

### [NDA.egg_experiment](https://github.com/BANDA-connect/NDA-sprint/blob/master/NDAExperimentXSDs/NDA.egg_experiment.xsd)

Contains the structure for EGG (Electroglottography), including which elements are available and which are required. Imports NDA.common for type definitions.
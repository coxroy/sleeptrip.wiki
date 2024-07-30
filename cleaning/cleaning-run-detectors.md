Once a detector set has been set up, the next stage is to **run artifact detection** using _st_run_detector_set_. This function runs each of the individual detectors present in the detector set on a dataset, and returns event tables with event start and end times by channel for each detector. 

# Run Artifact Detection

To perform artifact detection, run _st_run_detector_set_ using these steps.

First, have the following variables read (each of these may be named differently):
- _cfg_detector_set_ (configuration of individual detectors and detection criteria)
- _scoring_ (should match _data_)
- _data_ (should match _scoring_)

Next, add the _scoring_ information to _cfg_detector_set_, and call _st_run_detector_set_.

```
cfg_detector_set.scoring=scoring; %add scoring

cfg_artifacts=st_run_detector_set(cfg_detector_set,data); %run detection
```
- the _scoring_ field in _cfg_detector_set_ is required for _st_run_detector_set_ to run. This is because _cfg_detector_set_ may contain instructions to run detection on specific sleep stages only. The _scoring_ field will also be used by downstream functions.
- if a _scoring_ is not available because the data have not yet been scored, a dummy scoring can be created using _st_scoringdummy_ (see [scoring-other](https://github.com/coxroy/sleeptrip/wiki/scoring-other))

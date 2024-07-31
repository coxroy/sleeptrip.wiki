Once a [**detector set**](https://github.com/coxroy/sleeptrip/wiki/cleaning-detector-set) has been set up, the next stage is to **run artifact detection** using _st_run_detector_set_. This function runs each of the individual detectors present in the detector set on a dataset, and returns event tables with event start and end times by channel for each detector. 

# Run Artifact Detection

To perform artifact detection, run _st_run_detector_set_ using these steps.

First, have the following variables read (each of these may be named differently):
- _cfg_detector_set_ (configuration of individual detectors and detection criteria)
- _scoring_ (should match _data_)
- _data_ (should match _scoring_)

Next, add the _scoring_ information to _cfg_detector_set_, and call _st_run_detector_set_.

```
%add scoring to detector set
cfg_detector_set.scoring=scoring;

%run detection and store output in cfg_artifacts
cfg_artifacts=st_run_detector_set(cfg_detector_set,data);
```
- the _scoring_ field in _cfg_detector_set_ is required for _st_run_detector_set_ to run. This is because _cfg_detector_set_ may contain instructions to run detection on specific sleep stages only. The _scoring_ field will also be used by downstream functions.
- if a _scoring_ is not available because the data have not yet been scored, a dummy scoring can be created using _st_scoringdummy_ (see [scoring-other](https://github.com/coxroy/sleeptrip/wiki/scoring-other))
 - _cfg_artifacts_ is a new configuration containing, among many things, the actual artifact information

 # Artifact Detection Output

 The details of _st_run_detector_set_'s output will not be of direct relevance to most users, but a brief overview follows.

 Assuming detection output is stored in `cfg_artifacts`, the top-level structure looks like this:

 ```
cfg_artifacts = 

  struct with fields:

       artifacts: [1×1 struct] %artifact details
    detector_set: [1×1 struct] %the original detector set
            data: [1×1 struct] %data metadata (without data itself)
            elec: [1×1 struct] %elec config
         scoring: [1×1 struct] %scoring
 ```
The _artifacts_ field presently holds a single subfield:

```
cfg_artifacts.artifacts

ans = 

  struct with fields:

    raw_events: [1×1 struct] %raw/continuous artifacts details
```
The _raw_events_ subfield holds further subfields for each of the detectors (here, only two):

```
cfg_artifacts.artifacts.raw_events

ans = 

  struct with fields:

    highamp: [1×1 struct]
    deviant: [1×1 struct]
```

Inspecting the _highamp_ detector:
```
cfg_artifacts.artifacts.raw_events.highamp

ans = 

  struct with fields:

               label: 'highamp'         %detector name
            detector: [1×1 struct]      %detector details
              events: [2484×5 table]    %event table
    detector_runtime: 4.8647            %runtime in seconds
```
Finally, the actual channel-by-channel events found by a particular detector:

```
cfg_artifacts.artifacts.raw_events.highamp.events

ans =

  2484×5 table

       event        channel     start      stop     duration
    ___________    _________    ______    ______    ________

    {'highamp'}    {'E2'   }    679.83    680.03    0.20401 
    {'highamp'}    {'E2'   }    681.25    681.45    0.20401 
    {'highamp'}    {'E2'   }    699.62    699.82    0.20395 
    {'highamp'}    {'E2'   }    706.06     707.2     1.1519 
    {'highamp'}    {'E2'   }    708.48     711.3      2.828 

         :             :          :         :          :    

    {'highamp'}    {'E1001'}     26587     26589     2.3946 
    {'highamp'}    {'E1001'}     26592     26597     4.5274 
    {'highamp'}    {'E1001'}     26599     26601     2.3927 
    {'highamp'}    {'E1001'}     20278     20310     32.297 
    {'highamp'}    {'E1001'}     21480     21482     2.2442 

```
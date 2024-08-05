Once artifacts have undergone [**grid-based processing**](https://github.com/coxroy/sleeptrip/wiki/cleaning-process-artifacts), _st_select_data_ may be used to remove data segments marked for rejection (or equivalently, to select data segments not marked for rejection). This function takes a `cfg` and `data` as inputs. Output is a `data` structure containing either pseudocontinuous or trial-based data depending on settings.

- data may be returned in trial format (i.e., separating each uninterrupted data bout) or pseudocontinuous (i.e., concatenated trials)
- returned trials may be requested to have a minimum duration.
- data selection may be restricted to one or more specific sleep stage(s)
- input `data` should typically be repaired data (using _st_repair_artifacts_), but could also be unrepaired/raw data

# Preliminaries

_st_select_data_ is a general data selection procedure, which can utilize information contained within a `scoring` to select data.

During the call to _st_process_detector_results_ (= grid-based processing), a new `scoring_artifact_level` field was added to  `cfg_artifacts`. This `scoring_artifact_level` is an "upsampled" version of the original `scoring`, such that `scoring_artifact_level` matches the segment length used for artifact procesing (i.e., typically from 30-s epochs to 5-s segments/epochs). In addition, every `scoring` contains an `excluded` field with information on epochs that should be disregarded. For `scoring_artifact_level`, this `excluded` field contains information on segments/epochs marked for rejection.

By making use of `scoring_artifact_level`, _st_select_data_ can be used to select non-rejected data, either from across the entire recording or from specific sleep stages.

# Data Selection

First, it is convenient to isolate `scoring_artifact_level`:

```
scoring_artifact_level=cfg_artifacts.scoring_artifact_level; % as returned by st_process_detector_results
```

## Basics 

Select non-rejected data as follows:
```
cfg=[];
cfg.scoring = scoring_artifact_level;   %assign artifact-level scoring

data_select=st_select_data(cfg, data);  %data selection routine
```

`data_select` contains trial-based data (here 52 trials):
```
data_select = 

  struct with fields:

       fsample: 250
         label: {64×1 cell}
         trial: {1×52 cell}         %trial data
          time: {1×52 cell}         %time vector of each trial (relative to original data)
    sampleinfo: [52×2 double]       %start/end sample of each trial (in original data)
           cfg: [1×1 struct]
```

* each trial generally has a different length
* each trial length is a multiple of the segment length used for grid-based artifact processing

## Minimum Trial Duration

If non-rejected data snippets are very brief (e.g., 5 or 10 s), retaining them for analysis could do more harm than good. By default, returned trials are required to be at least 30 s of length, with shorter trials being dropped. Specify `cfg.minlength` to alter this behavior:

```
cfg.minlength = 120;                    %longer -> returns fewer trials
cfg.minlength = 10;                     %shorter -> returns more trials
```

## Stage-specific Trials

By default, trials are returned irrespective of sleep stage information. To restrict trials to a specific sleep stage, or combination of sleep stages, specify `cfg.stages':

```
cfg.stages = 'N2';                  %select non-rejected data of stage N2
cfg.stages = {'N2', 'N3'};          %select non-rejected data of stage N2 or N3
```

- the label(s) provided to `cfg.stages` should be present in `cfg.scoring`
- by combining `cfg.stages` with `cfg.minlength`, it is possible to select non-rejected data of a minimum duration from (a) specific sleep stage(s)

## Continuous Data

Data may be returned in (pseudo)continuous format, effectively by concatenating all the trials. Specify `cfg.makecontinuous`:
```
cfg.makecontinuous = 'yes';     %default: 'no'
```

By default, the time vector of the returned data structure has been "reset" to start at t=0 and not contain any breaks. This facilitates further processing, since some functions do not handle breaks in the time vector well. However, if needed, it is possible to retain the time values belonging to the original data by specifying `cfg.resettime`:
```
cfg.resettime = 'no';           %default: 'yes
```

- the conversion to continuous data happens *after* trial creation, so instructions provided in `cfg.stages` and `cfg.minlength` are still evaluated
- when requesting continuous format, data will always contain some discontinuties as a result from concatenating trials

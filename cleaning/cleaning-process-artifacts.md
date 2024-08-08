Once [**artifact detection**](https://github.com/coxroy/sleeptrip/wiki/cleaning-run-detectors) has been run, the raw artifacts are further **processed** using _st_process_detector_results_. This function takes `cfg_artifacts` as input, and returns an enriched `cfg_artifacts` as output.

The often long tables of raw event start/stop times across all detectors and channels usually aren't very helpful by themselves - with the important exception of event visualization. To turn raw artifact information into a shape useful for further processing, the function _st_process_detector_results_:

- converts the raw/continuous artifacts to a grid-like representation (channels X segments)
- (optionally) expands artifacts across time and/or space
- labels segments for rejection ("_rejection grid_")
- labels channel-segment pairs for repair ("_repair grid_")
- calculates artifact summary statistics

Different configuration options allow tailoring artifact handling to data properties or analysis goals.

**Tip: use [**data quality plots**](https://github.com/coxroy/sleeptrip/wiki/cleaning-quality-plot) to examine the effect of different settings on proportions of data labeled for repair, rejection, and so on.** 

# Artifact Processing Options

After running _st_run_detector_set_, set one or more new fields in `cfg_artifacts` specifying how the raw artifacts should be processed. Then pass `cfg_artifacts` to _st_process_detector_results_.

The output from this function is an enriched `cfg_artifacts` containing, among other things, the **rejection** and **repair** grids that are used for downstream cleaning, data selection, and visualization.

- the **rejection grid** specifies segments where the proportion of artifactual channels is deemed too high: these segments are marked for rejection (i.e., downstream removal).
- the **repair grid** specifies channel-segment elements for downstream repair (e.g., interpolation). The repair grid _excludes_ segments already labeled in the rejection grid, since segments marked for rejection typically contain too many noisy channels to allow meaningful repair.

## Basics
Partition the data into 5-s segments, and label a segment artifactual if > 25% of channels contain an artifactual sample within that segment from any of the detectors.

```
%set segment length in seconds
cfg_artifacts.segment_length = 5;   %also the default
cfg_artifacts.segmentrejectthresh = 0.25;

%process the events
cfg_artifacts=st_process_detector_results(cfg_artifacts);
```
- If `segmentrejectthresh` is not set, it defaults to Inf, meaning no segment rejection is performed.

By default, a grid element (channel x segment) is set to artifact when it contains > 0 s of raw artifact. Alternatively, specify `minimum_segment_coverage` to control the minimum proportion of raw artifact a grid element should contain before labeling it as artifact.

```
cfg_artifacts.minimum_segment_coverage = 0.5; % > 50% of segment should contain raw artifact
```

By default, all detectors present in `cfg_artifacts` are considered when creating grids. Alternatively, specify 'merge_detectors' to control which detectors to include when creating grids.

```
cfg_artifacts.merge_detectors = {'highamp','lowamp'}; %other detectors present will be ignored
```

## Temporal Artifact Expansion / Bad Channel Detection

When a channel contains artifactual segments for a large proportion of the recording, it may be desirable to label that channel artifactual for the entire recording. The `badchannelthresh` parameter specifies the mimimum required proportion of _unrejected_ segments marked as artifact, in order to set the remaining segments of that channel to artifact.

```
cfg_artifacts.badchannelthresh = 0.25;
```

- If `badchannelthresh` is not set, it defaults to Inf, meaning no temporal artifact expansion is performed.

- only _unrejected_ segments are considered to prevent bad channel detection from being driven by segments already marked for rejection. For example, if the second half of a recording contains heavy noise across all channels (and the corresponding segments have been marked for rejection), it is usually not desirable that a `badchannelthresh` value of 0.5 results in marking the first half of the data as artifactual.

## Spatial Artifact Expansion

**Spatial artifact expansion has only been tested for high-density recordings**

It may occur that a channel is not labeled as artifact for a given segment, while most of its neighboring channels are. In this case, it may be desirable to still label this channel as artifactual. The `channelexpandthresh` parameter specifies the minimum required proportion of neighboring channels marked as artifact, in order to set a (previously unmarked) channel to artifact.

```
cfg_artifacts.channelexpandthresh = 0.75;
```

- If `channelexpandthresh` is not set, it defaults to Inf, meaning no spatial artifact expansion is performed.

- the definition of "neighboring channels" is determined by a FieldTrip neighborhood structure. By default, SleepTrip creates a neighborhood structure from _elec_, such that each channel has at least a minimum number of neighbors (2 or 3 for high-density montages). **Therefore, it is important that channel coordinates in `elec` are correct.** Alternatively, a custom neighborhood structure can be supplied by setting `cfg_artifacts.neighbours`.

# Artifact Processing Output

 The details of _st_process_detector_results_'s output are not of direct relevance to most users, but for completeness an overview follows.

 Assuming detection output is stored in `cfg_artifacts`, the top-level structure looks like this:

 ```
cfg_artifacts = 

  struct with fields:

                   artifacts: [1×1 struct]
                detector_set: [1×1 struct]
                        data: [1×1 struct]
                        elec: [1×1 struct]
                     scoring: [1×1 struct]
              segment_length: 5
         channelexpandthresh: 0.7500
         segmentrejectthresh: 0.2500
            badchannelthresh: 0.2500
             keepeventtables: 'yes'
                  neighbours: [1×64 struct]
    minimum_segment_coverage: 0
             merge_detectors: 'all'
              segment_ignore: [0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 … ]
                     channel: {64×1 cell}
      scoring_artifact_level: [1×1 struct]
 ```

This is essentially the same structure as returned by _st_run_detector_set_ but with several new fields added. Some of these may have been explicitly set by the user; others have been set during the call to _st_process_detector_results_ using default values.

In addition, the `artifacts` subfield contains several new elements:

```
cfg_artifacts.artifacts

ans = 

  struct with fields:

     raw_events: [1×1 struct]
           grid: [1×1 struct] % grids
    grid_events: [1×1 struct] % event tables of grids
        summary: [9×14 table]

```
## Artifact Grids

Details of grid-based processing are contained within the `artifacts.grid` subfield:

```
cfg_artifacts.artifacts.grid

ans = 

  struct with fields:

                     segment_length: 5                      % segment length in seconds
                              label: {'highamp'  'jump'  'deviant'} % detector names
                     segment_number: 5525                   % number of segments
                     channel_number: 64                     % number of channels
              artifact_grid_by_type: [3×64×5525 logical]    % individual grids for each detector
               artifact_grid_merged: [64×5525 logical]      % merger (logical OR) of individual grids (all grids, or those requested by cfg_artifacts.merge_detectors)
     artifact_grid_channel_expanded: [64×5525 logical]      % spatial expansion + artifact_grid_merged
    artifact_grid_channel_expansion: [64×5525 logical]      % spatial expansion only
                        reject_grid: [64×5525 logical]      % rejection grid
                        accept_grid: [64×5525 logical]      % accept grid (= inverse of reject_grid)
     artifact_grid_segment_expanded: [64×5525 logical]      % temporal expansion + artifact_grid_channel_expanded
    artifact_grid_segment_expansion: [64×5525 logical]      % temporal expansion only
                        repair_grid: [64×5525 logical]      % repair grid (= artifact_grid_segment_expanded - reject_grid)
```

Most grid-based artifact information has also been converted to event tables with start/stop times per channel (similar to even tables of raw artifacts). For example:

```
cfg_artifacts.artifacts.grid_events.grid_merged.events

ans =

  3802×5 table

         event          channel     start    stop     duration
    _______________    _________    _____    _____    ________

    {'grid_merged'}    {'E2'   }      675      685      9.996 
    {'grid_merged'}    {'E2'   }      695      700      4.996 
    {'grid_merged'}    {'E2'   }      705      715      9.996 
    {'grid_merged'}    {'E2'   }      735      740      4.996 
    {'grid_merged'}    {'E2'   }     3565     3570      4.996 
    {'grid_merged'}    {'E2'   }     3655     3660      4.996 

           :               :          :        :         :    

    {'grid_merged'}    {'E1001'}    24545    24550      4.996 
    {'grid_merged'}    {'E1001'}    24825    24830      4.996 
    {'grid_merged'}    {'E1001'}    25490    25530     39.996 
    {'grid_merged'}    {'E1001'}    26555    26560      4.996 
    {'grid_merged'}    {'E1001'}    26575    26610     34.996 
    {'grid_merged'}    {'E1001'}    26730    27390        660 
```
These tables are used for visualizing grid-based information in the scorebrowser.

## Artifact Summary Statistics

Descriptive statistics of (grid-based) artifacts are contained within the subfield `artifacts.summary`. This table is used for the data quality plot.
```
cfg_artifacts.artifacts.summary(:,[1 2 5 6]) %showing limited columns

ans =

  9×4 table

                          artifact_data_global_perc    artifact_nonrejected_global_perc    artifact_data_N1_perc    artifact_nonrejected_N1_perc
                          _________________________    ________________________________    _____________________    ____________________________

    highamp                         2.2582                          0.35087                        1.5062                      0.31341          
    jump                            1.9754                          0.19486                        1.9088                      0.33158          
    deviant                         4.0436                           1.3716                        2.4758                       1.8941          
    BASIC                           6.4279                           1.6538                        4.3889                       2.2574          
    spatial expansion             0.099265                         0.018071                      0.077909                    0.0090843          
    temporal expansion                   0                                0                             0                            0          
    ANY                             6.5271                           1.6718                        4.4668                       2.2665          
    REJECT                          6.0995                                0                        4.7091                            0          
    REPAIR                          1.5699                           1.6718                        2.1598                       2.2665       
```
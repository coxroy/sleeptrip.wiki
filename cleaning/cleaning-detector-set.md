The first stage of artifact detection is specifying a so-called **detector set**: a collection of individual detectors each sensitive to different kinds of artifact (e.g., low-frequency noise, high-frequency noise, signal jumps, and so on). SleepTrip offers different ways of creating detector sets, ranging from using a default detector set, to building a set of fully customized detectors.

# Default Detector Set

The simplest approach is to make use of the built-in default detector set, by calling _st_get_default_detector_set_. At present, the default detector set contains nine detectors.

Detector parameters have been set to reasonable values based on extensive visual inspection of both low- and high-density EEG. However, no single set of parameters will be able to accommodate all datasets. **It's recommended to always inspect the results of artifact detection in your own data.**

## Retrieve Default Detector Set

Having a `data` and `elec` variable available, specify a `cfg`:

```
%build a cfg
cfg=[];
cfg.elec=elec;                  %elec required to set up certain detectors
cfg.fsample=data.fsample;       %sample rate of data required to set up certain detectors
cfg.include = 'default_eeg';    %default (may be left out)

%get the default detector set
cfg_detector_set_default=st_get_default_detector_set(cfg);
```

This results in a structure like this:

```
cfg_detector_set_default = 

  struct with fields:

       number: 9
        label: {'highamp'  'lowamp'  'lowfreq'  'highfreq'  'jump'  'flatline'  'deviant'  'similar'  'similar2'}
    detectors: {[1×1 struct]  [1×1 struct]  [1×1 struct]  [1×1 struct]  [1×1 struct]  [1×1 struct]  [1×1 struct]  [1×1 struct]  [1×1 struct]}
         elec: [1×1 struct]
```

It's also possible to specify which of the default detectors you wish to include via `cfg.include`:

```
cfg=[];
cfg.elec=elec;
cfg.fsample=data.fsample; 
cfg.include={'highamp','jump','deviant'}; %cell with names of desired detectors

cfg_detector_set_default_simple=st_get_default_detector_set(cfg)
```

The information provided in `cfg` influences which detectors are returned and some of their details:

* `cfg.fsample` affects the frequency range of the _highfreq_ detector (considering Nyquist frequency). If _fsample_ is too low, the _highfreq_ detector is not returned
* `cfg.elec` affects which channels are considered neighbors for the _deviant_ and _similar_ detectors. If there are fewer than 3 channels, these detectors are not returned (i.e., with only 1 or 2 channels, meaningful comparisons to neigboring channels cannot be performed)

## Individual Detectors

Each detector contains specifications on how to process the data. Inspect a detector of the default detector set:
```
%inspect a particular detector (e.g., lowfreq)...
detector_lowfreq_ind=find(strcmp(cfg_detector_set_default.label,'lowfreq')); %get index
cfg_detector_set_default.detectors{detector_lowfreq_ind}

ans = 

  struct with fields:

    label: 'lowfreq'        %name of detector
       ft: [1×1 struct]     %ft -> FieldTrip processing
       st: [1×1 struct]     %st -> SleepTrip processing
```
The detector's specifcations are contained across the `ft` and/or `st` fields.

### `ft`: instructions for FieldTrip's _ft_preprocessing_

First, the (optional) `ft` field contains instructions that will be passed to FieldTrip's _ft_preprocessing_:
```
cfg_detector_set_default.detectors{detector_lowfreq_ind}.ft

ans = 

  struct with fields:

    bpfilter: 'yes'         %bandpass filter on
      bpfreq: [0.3000 15]   %bandpass filter range
     hilbert: 'abs'         %magnitude of Hilbert transform (amplitude envelope of filtered signal)
      boxcar: 0.2000        %smoothing
```

**In general, the `ft` field is used to transform the data using signal processing options already provided by FieldTrip.**

In the example above, the smoothed envelope of the 0.3-15 Hz band-pass filtered signal is extracted.

All valid options for _ft_preprocessing_ are supported. See [https://github.com/fieldtrip/fieldtrip/blob/release/ft_preprocessing.m](https://github.com/fieldtrip/fieldtrip/blob/release/ft_preprocessing.m) for full details. In practice only a subset of options will be of use for artifact detection. 

Note that:
* the `ft` field is optional: if not provided processing will proceed directly to the `st` field
* the `ft` field, when present, is always evaluated before the `st` field
* _ft_preprocessing_ sets several fields to defaults if not explicitly provided (e.g., filter orders when filtering)

### `st`: instructions for SleepTrip
Second, the (required) `st` field contains instructions that will be evaluated by SleepTrip itself:

```
cfg_detector_set_default.detectors{detector_lowfreq_ind}.st

ans = 

  struct with fields:

                method: 'threshold'
                zscore: 'yes'
    thresholddirection: 'above'
        thresholdvalue: 8
       paddingduration: 3
         mergeduration: 1
```

**The `st` field is used to both (further) transform the data and to specify detection criteria.**

In the example above, the input signal is first z-scored. Then, signal parts exceeding a value of 8 are flagged, extended on either side by 3 s, and merged if gaps between them are below 1 s.

Combined with the transformations already carried out by instructions in the `ft` field, this detector essentially looks for signal parts where the envelope of the 0.3-15 Hz band-pass-filtered signal exceeds a z-score of 8. Because low-frequency artifacts typically begin/end somewhat before/after this threshold is reached, they are padded by 3 s on either side.

Note that:
* SleepTrip sets several fields to defaults if not explicitly provided

Below follows a list of currently available options.

detection method:
* `st.method`: basic detection approach. Either 'threshold' (= compare signal to threshold value(s)) or 'neighbours' (= compare signal to neighbors)

timing parameters:
 * `st.minduration`: minimum duration of event, in seconds (default: 0)
 * `st.maxduration`: maximum duration of event, in seconds (default: inf)
 * `st.paddingduration`: amount of padding/extension on both sides of event, in seconds (default: 0 [=no padding])
 * `st.mergeduration`: interval between events (after padding) within which events are merged, in seconds (default: 0 [=no merging])

When `st.method` is 'threshold':

1. signal processing (evaluated in the following order):
* `st.diff`: 'yes, 'no' (default). Takes signal gradient/derivative (_diff_ function)
* `st.abs`:  'yes, 'no' (default). Takes absolute value of signal (_abs_ function)
* `st.zscore`: 'yes, 'no' (default). Takes z-score of signal (_zscore_ function)

2. threshold evaluation:
* `st.thresholdvalue`: single number or vector of length 2, depending on `st.thresholddirection`
* `st.thresholddirection`: 'above', 'below' or 'between' (e.g., 'above' means that signal above `thresholdvalue` is flagged as potential artifact)

When `st.method` is 'neighbours':
1. general:
* `st.neighbours`: a FieldTrip neighborhood structure indicating channel pairs to consider
* `st.segmentlength`: length of window within which to compare signals (default: 30 s)

2. signal comparison:
* `st.metric`: pairwise operation between signals. 'correlation' (Pearson correlation), 'maxabsdiff' (maximum absolute value of difference wave)

3. threshold evaluation:
* `st.thresholdvalue`: single number
* `st.thresholddirection`: 'above', 'below' (e.g., 'above' means that **channel pairs** with _st.metric_ above `thresholdvalue` are flagged)
* `st.channelthreshold`: proportion of flagged **channel pairs** required to flag **channel** as artifact

As an example, the `st` part of the default 'deviant' detector has fields set as follows:

```
method: 'neighbours'
metric: 'correlation'
elec: [1×1 struct]
neighbours: [1×64 struct]
thresholddirection: 'below'
thresholdvalue: 0.3000
channelthreshold: 0.5000
mergeduration: 60
```

This means:
* for all channel pairs specified by the neighborhood structure and for every 30 s window (the default), calculate the Pearson correlation
* flag channel pairs where the correlation is below 0.3 (=unrealistically low for scalp EEG)
* label channel artifactual when more than 50% of channel pairs it belongs to were flagged (=poorly related to majority of neighboring sensors)
* merge events if gap <60 s (=assume poor signal between detected artifact blocks)

# Custom Detector Sets

## Modifying an existing detector set

Use plain Matlab code to adjust particular settings of an existing detector set, e.g. from the default detector set:

```
%alter the bandpass range of the low-frequency detector
cfg_detector_set_default.detectors{detector_lowfreq_ind}.ft.bpfreq = [0.3 10];
```

## Creating a Custom Detector Set

For full flexibility, a detector set with custom individual detectors can be built from scratch. This could be a detector set optimized for various artifact types unique to a particular dataset, a detector set comprising different variations of the same detector, or any other combination of detectors that is deemed useful.

As a brief example, assume we're interested in detecting high-frequency artifacts but we're unsure of the optimal frequency range. First, build two detectors with different frequency ranges:

```
%---detector 1---
my_detector1=[]; %intialize
my_detector1.label='mydetector1'; %provide a name

%field "ft":
my_detector1.ft.bpfilter='yes'; 
my_detector1.ft.bpfreq=[40 80]; 
my_detector1.ft.hilbert='abs'; 
my_detector1.ft.boxcar = 0.2; %smooth the amplitude envelope using specified window size

%field "st"
my_detector1.st.method='threshold';
my_detector1.st.zscore='yes';
my_detector1.st.thresholddirection='above';
my_detector1.st.thresholdvalue =3;

%---detector 2---
my_detector2=my_detector1; %copy the first detector
my_detector2.label='mydetector2'; %unique name needed
my_detector2.ft.bpfreq=[50 80]; %adjust frequency range
```

Second, combine the individual detectors into a detector set using _st_combine_detectors_ (also required with a single detector):

```
%create detector set
my_detector_set=st_combine_detectors({my_detector1,my_detector2}); %cell array of detectors to combine into set

my_detector_set = 

  struct with fields:

       number: 2
        label: {'mydetector1'  'mydetector2'}
    detectors: {[1×1 struct]  [1×1 struct]}
```

### More Options

Each detector can be set up to run on particular sleep stages only:

```
my_detector.stages={'W','N1'}; %labels should match those present in the corresponding scoring
```

Using some looping it is possible to construct a detector set that performs a parameter sweep across one or multiple detection parameters. Combined with the artifact visualization functionality of the scorebrowser, this can help pinpoint optimal detection criteria for new artifact (or other event) types. 

# SleepTrip data format

SleepTrip/FieldTrip holds EEG and/or other physiological signals in a Matlab structure (often called _data_) with specific properties. _data_ can be continuous or trial-based, but is kept continuous for most sleep analyses.

_data_ typically looks something like this (here, 11 channels of continuous data):
```
 data = 

   struct with fields:

            hdr: [1×1 struct]       %header information from original file
        fsample: 250                %sample rate (in Hz)      
     sampleinfo: [1 9035370]        %first and last sample number
          trial: {[11×9035370 double]} %trials, containing channel x sample data. continuous data contains just 1 trial
           time: {[0 0.0040 0.0080 0.0120 0.0160 0.0200 0.0240 0.0280 0.0320 0.0360 0.0400 0.0440 0.0480 0.0520 0.0560 0.0600 0.0640 0.0680 … ]} %time vectors corresponding to each trial (in seconds)
          label: {11×1 cell}        %channel labels/names
```
Notes:
* _data_ typically does not contain events/markers/annotations. Such information needs to be read in and processed separately.
* _data_ typically does not contain electrode/channel information (including coordinates). 
* _data_ does not accommodate different sample rates for different channels (as sometimes seen in e.g. EDF files)

# Reading data from file

## Various file formats: ft_preprocessing/st_preprocessing
The standard way of reading in raw, continuous data from file is using _ft_preprocessing_, as it accommodates many different file formats, including formats often used for sleep EEG (Brainvision, EDF). There is also the SleepTrip variant _st_preprocessing_, which is identical for present puposes.

In its most basic form, loading data via _ft_preprocessing_ looks something like this:

```
%create a configuration (cfg) variable containing instructions
cfg=[];
cfg.dataset='path_to_file'; %full path to data file, or data header file

%call ft_preprocessing 
data = ft_preprocessing(cfg);
```

While this usually works, it is recommended to specify some additional options to ensure the data is read in correctly.

```
cfg=[];
cfg.dataset='path_to_file';
cfg.continuous = 'yes';         %force continuous
cfg.readbids = 'no';            %do not automatically read BIDS event files (if present)
cfg.channel = 'all';            %read all channels

data = ft_preprocessing(cfg);
```

It is also possible to load specific channels.

```
cfg.channel = {'C3','C4'}; %assumes prior knowledge of channel names
```

Notes:
* the order of channels in cfg.channel is **NOT** respected: requested channels are returned in the relative order in which they appear in the original file. The function _st_reorderdata_ can be used to rearrange data. 
* some data formats do not support quick reading of individual channels, and little or no time is saved by loading fewer channels


For all valid cfg parameters, see [ft_preprocessing.m](https://github.com/coxroy/sleeptrip/blob/master/ft_preprocessing.m). Also see:
* _ft_preprocessing_ tutorial: [https://www.fieldtriptoolbox.org/tutorial/continuous/](https://www.fieldtriptoolbox.org/tutorial/continuous/)
* supported data formats: [https://www.fieldtriptoolbox.org/faq/dataformat/](https://www.fieldtriptoolbox.org/faq/dataformat/)

## EDF format: st_readedf/st_readedf_folder
While _ft_preprocessing_ supports reading EDF files, in some cases this can be very slow. SleepTrip provides an alternative way for reading EDF files based on Matlab's much faster _edfread_ and _edfinfo_ functions (requires Matlab R2020b or later).

In case of a single EDF file (containing one or more channels):
```
data_edf=st_readedf(path_to_edf_file); %load all channels

or

data_edf=st_readedf(path_to_edf_file, {'C3','C4'}); %load particular channels
```

Sometimes each channel is kept in a separate EDF file. Assuming these files are all contained within the same folder:
```
data_edf=st_readedf_folder(path_to_edf_folder); %load all channels

or

data_edf=st_readedf_folder(path_to_edf_folder,{'C3','C4'}); %load particular channels
```

At present, these functions do not import annotations/markers.
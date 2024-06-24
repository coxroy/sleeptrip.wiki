# The SleepTrip *data* structure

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
* _data_ typically does not contain electrode/channel information (including coordinates). This too has to be handled separately. 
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
* the order of channels in cfg.channel is **NOT** always respected: requested channels could be returned in the relative order in which they appear in the original file. The function _st_reorderdata_ can be used to rearrange data. 
* some data formats do not support quick reading of individual channels, and little or no time is saved by loading fewer channels

Further reading:
* _ft_preprocessing_ tutorial: [https://www.fieldtriptoolbox.org/tutorial/continuous/](https://www.fieldtriptoolbox.org/tutorial/continuous/)
* supported data formats: [https://www.fieldtriptoolbox.org/faq/dataformat/](https://www.fieldtriptoolbox.org/faq/dataformat/)

## EDF format: st_readedf/st_readedf_folder
While _ft_preprocessing_ supports reading EDF files, in some cases this can be very slow. SleepTrip provides an alternative way for reading EDF files based on Matlab's much faster _edfread_ and _edfinfo_ functions (requires Matlab R2020b or later).

In case of a single EDF file (containing one or more channels):
```
data_edf=st_readedf(path_to_edf_file); %load all channels
%or
data_edf=st_readedf(path_to_edf_file, {'C3','C4'}); %load particular channels
```

Sometimes each channel is kept in a separate EDF file. Assuming these files are all contained within the same folder:
```
data_edf=st_readedf_folder(path_to_edf_folder); %load all channels
%or
data_edf=st_readedf_folder(path_to_edf_folder,{'C3','C4'}); %load particular channels
```

In case of multiple sample rates, the majority sample rate determines which channels are retained.

At present, these functions do not import annotations/markers.

# Writing data to file

## Brainvision and EDF
The function _st_write_continuous_data_ allows writing a _data_ variable to the Brainvision and EDF formats. (This function is essentially a wrapper around the FieldTrip function _ft_write_data_ with some useful defaults, see next section.)
```
cfg=[];
cfg.filename='path_to_new_file';

st_write_continuous_data(cfg, data);
```

You can specify the format:
```
cfg.format='brainvision_int16'; %default, Brainvision format (triplet of vhdr/)
cfg.format='edf'; %EDF format
```

By default, several other options are selected, which can be turned off:
```
cfg.compress='zip'; %by default, data are zipped after writing of the file in order to save space. However, the zipping procedure can be slow. Set to "no" to prevent zipping.
cfg.posmarker='yes'; %by default, a brief "positivity marker" (rising and falling line) is included at the start of the recording to help determine signal polarity later on. Set to "no" to only write the raw data.
cfg.resamplerereadsafe='no'; %Set to "yes" in order to resample from power-of-two sample rate to nearest "round" sample rate before saving (e.g., 512-> 500, 256 -> 250). Helps prevent timing issues when re-importing data (see "Some file read/write issues")
```

**Note that at present, this function does not accommodate writing events to the output file.**

## Other formats
If you want to write to other file formats, the function _ft_write_data_ accommodates various other formats (e.g., GDF, Neuralynx). However, exporting to other formats has not been tested in the context of sleep EEG.

One possible benefit of this function is that it allows writing events to the output file (provided that you have events in FieldTrip format). 

# Some file read/write issues

* when reading in data from file, the time vector typically starts at t = 0. Note that this is also the case if you're reading in a file that was previously truncated (e.g., read original file -> exclude temporal segments -> write truncated file -> read truncated file). If you have event markers that refer to the original file, they may no longer match your truncated file.

* certain file formats (e.g., Brainvision, possibly others) do not represent sample rates in Hz, but as the intersample interval (in microseconds). This means that power-of-two sample rates (e.g. 512 Hz) have a slightly different de facto sample rate (e.g. 512.0328 Hz) after writing to Brainvision and re-importing into SleepTrip. While this is a small difference, it adds up to ~2 s over the course of an overnight recording. Beware that any event timings (in seconds) based on the true sample rate become gradually more misaligned with the reimported dataset throughout the recording. Possible solutions could be to:
1. resample the data to a round sample rate (e.g., 500 Hz) before saving. The function _st_write_continuous_data_ can do this for you, or use _ft_resampledata_ to do this yourself.
2. manually correct the _data.fsample_ and _data.time_ fields after importing

# Save/load as variable(s)
Instead of reading and writing from file, it's also possible to save _data_ (and any other important variables) into a Matlab .mat file using regular _save_ and _load_ commands.

The main benefit is that all variables are kept exactly as they are, without any potential data loss or alterations due to writing to or reading from specific file formats. One thing to note is that _data_ usually holds numerical values with double precision (64 bit). While this is required for many signal processing functions, storage can usually be done with single (32 bit) precision without noticeable effects. Use the function _ft_struct2single_ to convert all doubles into singles before saving to save space. After loading, call _ft_struct2double_ to turn all singles into doubles again.

The main downside of using .mat files is that they can only be opened in Matlab, and are therefore not very useful for sharing with people using other software.
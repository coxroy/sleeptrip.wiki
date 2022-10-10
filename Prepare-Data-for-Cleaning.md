Before cleaning can commence, a few pieces of information need to be assembled and loaded into Matlab's memory. Specifically, the following are needed:

### _data_ [required]

FieldTrip structure containing continuous data, typically read in using _ft_preprocessing_ (see Fieldtrip tutorial page [https://www.fieldtriptoolbox.org/tutorial/continuous/](https://www.fieldtriptoolbox.org/tutorial/continuous/)).

Some remarks:
* _data_ should have undergone desired preprocessing steps (e.g., channel selection, rereference, filter, and so on) BEFORE artifact detection.
* _data_ should NOT contain multiple trials/epochs, as data cleaning is not compatible with epoched data. (Or to be specific, only _data.trial{1}_ will ever be processed.)
* sample rate _(data.fsample_) significantly affects time required to clean (as well as memory used). If you have very high sample rates (e.g. 500 Hz or above), consider downsampling to 250/256 Hz, which is more than adequate for most sleep EEG purposes.

### _elec_ [required]

FieldTrip structure of channel coordinates, corresponding to data)

### recommended
* scoring (SleepTrip structure of sleep scores, corresponding to data, typically read in using _st_read_scoring_)
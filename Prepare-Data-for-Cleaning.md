Before cleaning can commence, several pieces of information need to be assembled and loaded into Matlab's memory. Specifically, the following variables are needed:

## _data_ [required]

_data_ is a FieldTrip structure containing continuous data, typically read in using _ft_preprocessing_ (see [https://www.fieldtriptoolbox.org/tutorial/continuous/](https://www.fieldtriptoolbox.org/tutorial/continuous/)).

_data_ typically looks something like this (here, 11 channels):

> data = 

>   struct with fields:

>            hdr: [1×1 struct]
>        fsample: 250
>     sampleinfo: [1 9035370]
>           elec: [1×1 struct]
>          trial: {[11×9035370 double]}
>           time: {[0 0.0040 0.0080 0.0120 0.0160 0.0200 0.0240 0.0280 0.0320 0.0360 0.0400 0.0440 0.0480 0.0520 0.0560 0.0600 0.0640 0.0680 … ]}
>          label: {11×1 cell}
>            cfg: [1×1 struct] 


Some remarks:
* _data_ should have undergone desired preprocessing steps (e.g., channel selection, rereference, filter, and so on) BEFORE artifact detection.
* _data_ should NOT contain multiple trials/epochs, as data cleaning is not compatible with epoched data. (Or to be specific, only _data.trial{1}_ will ever be processed.)
* sample rate _(data.fsample_) significantly affects time required to clean (as well as memory used). If you have very high sample rates (e.g. 500 Hz or above), consider downsampling to 250/256 Hz, which is more than adequate for most sleep EEG purposes.

## _elec_ [required]

_elec_ is a FieldTrip structure of channel coordinates, matching the channels in _data_.

_elec_ typically looks something like this:

> elec = 

>   struct with fields:

>      chanpos: [11×3 double]
>     chantype: {11×1 cell}
>     chanunit: {11×1 cell}
>      elecpos: [11×3 double]
>        label: {11×1 cell}
>         type: 'egi256'
>         unit: 'cm'

It is critical that _elec.label_ and _data.label_ are identical (reflecting the same channels). Also note how the first dimension of _elec_'s _chanpos/chantype/chanunit/elecpos/label_ fields (11) matches that of _elec.label_ (and _data.label_).

Generating a proper _elec_ structure may require some steps. While FieldTrip offers functionality to read in channel coordinates from various EEG file formats (see [ft_read_sens](https://github.com/fieldtrip/fieldtrip/blob/master/fileio/ft_read_sens.m)), FieldTrip may not accommodate your specific format, or your EEG file may not contain accurate (or any) channel information. In case you have your coordinates elsewhere (e.g., txt, csv, xls), you'll have to import this information manually. FieldTrip offers no custom import functionality. Next, coordinate systems differ between  Finally, your _elec_ structure may not accurately reflect your _data_ after removal of unnecessary channels, rereferencing, reordering, and so on.

## Matching _elec_ to _data_

In case the channels in _data_ are a subset of the channels contained in _elec_, the function _st_match_elec_to_data_ produces a new _elec_ structure matching the channels in _data_. This only works if ALL channel labels in _data_ can be found in _elec_, otherwise _elec_reduced_ will be empty.

> elec_reduced=st_match_elec_to_data(elec_original,data)

> [data.label elec_reduced.label]

>   15×2 cell array

>     {'E36'  }    {'E36'  }
>     {'E21'  }    {'E21'  }
>     {'E224' }    {'E224' }
>     {'E59'  }    {'E59'  }
>     {'E1001'}    {'E1001'}
>     {'E183' }    {'E183' }
>     {'E87'  }    {'E87'  }
>     {'E101' }    {'E101' }
>     {'E153' }    {'E153' }
>     {'E116' }    {'E116' }
>     {'E150' }    {'E150' }
>     {'E94'  }    {'E94'  }
>     {'E83'  }    {'E83'  }
>     {'E190' }    {'E190' }
>     {'E191' }    {'E191' }

## Verifying channel coordinates

Use the function _st_plot_elec_ to check that an _elec_'s channel information results in correctly drawn topographical plots within FieldTrip/SleepTrip. As mentioned, coordinate systems vary, and columns in _elec.chanpos_ (reflecting X/Y/Z coordinates) may need to be swapped, multiplied by -1, and so on.

> st_plot_elec(elec)

![drawing]<img src="(https://user-images.githubusercontent.com/26691793/194934146-d402d5e3-b762-4816-ae8b-424cfd181bc6.jpg)" alt="drawing" width="200"/>

## _scoring_ [recommended]

_scoring_ is a SleepTrip structure of sleep scores, corresponding to _data_, typically read in using _st_read_scoring_
# The SleepTrip/FieldTrip *elec* structure

SleepTrip/FieldTrip holds electrode coordinates/positions in a Matlab structure typically called `elec`. This information is required by many functions and care should be taken to ensure it is accurate.

`elec` typically looks something like this (though fields present can vary for different data formats):

> elec = 
>
>   struct with fields:
>
>      chanpos: [11×3 double]
>     chantype: {11×1 cell}
>     chanunit: {11×1 cell}
>      elecpos: [11×3 double]
>        label: {11×1 cell}
>         type: 'egi256'
>         unit: 'cm'

Generating a proper `elec` structure can require some steps, but this typically needs to be performed only once per study (at least when using fixed channel coordinates).

## Creating `elec` from an EEG file

FieldTrip's _ft_read_sens_ offers functionality to read in electrode coordinates directly from various EEG file formats. However, this function may not accommodate all input formats, or an EEG file may not contain accurate (or any) channel information.

In case reading from an EEG file using _ft_read_sens_ doesn't work, consider _ft_read_header_, EEGlab functions, or external Matlab plugins.

## Creating `elec` from a custom file

In case electrode coordinates are stoerd in a different format (e.g., txt, csv, xls), custom imprting will be required. The code below offers some inspiration for Cartesian coordinates:

* read the raw file into Matlab using Matlab's _readtable_ or similar. End up with a table like this:

> elecTable =
>
>   257×4 table
>
>       label          X           Y         Z   
>     _________    __________    ______    ______
>
>     {'E1'   }         6.962     5.382    -2.191
>     {'E2'   }         6.484     6.404     -0.14
>     {'E3'   }         5.699     7.208     1.791
>     {'E4'   }         4.811     7.773      3.65
>     {'E5'   }          3.62     7.478     5.509
>
>         :            :           :         :   
>
>     {'E253' }        -7.627     3.248    -4.405
>     {'E254' }        -7.556     2.526     -6.27
>     {'E255' }         -7.38     1.357    -7.849
>     {'E256' }        -6.861    -0.142    -9.149
>     {'E1001'}    5.9291e-16         0     9.683

* convert the table to a rudimentary `elec` variable (ensuring fields and dimensions are organized similarly to `elec` example above):

> elec=struct('chanpos',elecTable{:,{'X','Y','Z'}},'label',{elecTable{:,'label'}})
>
> elec = 
>
>   struct with fields:
>
>     chanpos: [257×3 double]
>       label: {257×1 cell}

Although containing only two fields, this is sufficient for further processing.

## Matching `elec` to `data`

Even when `elec` perfectly reflects  **RAW** `data`, it may no longer do so after removal of unnecessary channels, rereferencing, reordering, and so on. Often, the channels in your final _data_ will be a subset of the channels contained in _elec_.

In this case, the function _st_match_elec_to_data_ can be used to produce a new _elec_ structure matching the channels in _data_. This only works if ALL channel labels in _data_ can be found in _elec_ (no typos allowed), otherwise _elec_reduced_ will be empty.

Build a `cfg`:
> cfg=[];
>
> cfg.data=data;
>
> cfg.elec=elec_original; %provide the original (typically larger) elec struct

Call _st_match_elec_to_data_ to create a new elec struct matching the data:
> elec_reduced=st_match_elec_to_data(cfg);

Compare the labels from data and elec_reduced side by side:
> [data.label elec_reduced.label]
>
>   15×2 cell array
>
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

Use the function _st_plot_elec_ to check that an _elec_'s electrode/channel information yields correctly drawn topographical plots within SleepTrip/FieldTrip. Compare this plot to information from the manufacturer or physical cap. Columns in `elec.chanpos` may need to be swapped, multiplied by -1, and so on, to account for different coordinate conventions.

```
cfg=[];
cfg.elec=elec;

%call st_plot_elec
st_plot_elec(cfg)
```
![layout_257](https://user-images.githubusercontent.com/26691793/194935067-4e9948ba-f109-4cac-a880-3504134567cc.jpg)



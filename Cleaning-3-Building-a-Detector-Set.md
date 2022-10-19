The first stage of running artifact detection is to specify a so-called **detector set**: a collection of individual detectors that each detect a different kind of artifact (for example, low-frequency noise, high-frequency noise, signal jumps, and so on). SleepTrip offers different ways of creating a detector set, ranging from using a default detector set, to building a set of fully customized detectors.

# default detector set

The simplest approach is to make use of the built-in default detector set, by calling _st_get_default_detector_set_. 

Assuming you have _data_ and _elec_ available, first specify a cfg:

> cfg=[];
> cfg.elec=elec;
> cfg.fsample=data.fsample;

Use the cfg to get the default detector set:

> detector_set_default_all=st_get_default_detector_set(cfg);

This results in something like this:

> detector_set_default_all = 
>
>   struct with fields:
>
>        number: 6
>         label: {'absamp'  'lowfreq'  'highfreq'  'jump'  'flatline'  'deviant'}
>     detectors: {[1×1 struct]  [1×1 struct]  [1×1 struct]  [1×1 struct]  [1×1 struct]  [1×1 struct]}
>          elec: [1×1 struct]

cfg.elec influences which individual detectors to include (e.g., with only 2 channels, meaningful comparisons to neigboring channels cannot be performed)
cfg.fsample influences which individual detectors to include (considering Nyquist frequency, etc.)
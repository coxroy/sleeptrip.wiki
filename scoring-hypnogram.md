Hypnograms can be created using the function _st_hypnoplot_. This function uses the _scoring_ structure as an input, and supports many visualization options. Below follows a tour of some of these options: consult _st_hypnoplot_ for all currently available options.

# Basic hypnogram

## Default
```
%example 1: classic hypnogram
cfg=[];
cfg.plottype='classic';
cfg.title='classic';

st_hypnoplot(cfg,scoring);
```

 ![hypno_classic](https://github.com/coxroy/sleeptrip/wiki/data-reading-and-writing/hypno_classic.jpg)
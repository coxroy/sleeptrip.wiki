Hypnograms can be created using the function _st_hypnoplot_. This function uses the _scoring_ structure as an input, and supports many visualization options. Below follows a tour of some of these options: consult _st_hypnoplot_ for all currently available options.

# Basic hypnogram

## Default
```
cfg=[];
cfg.plottype='classic';
cfg.title='classic'; %optional title

st_hypnoplot(cfg,scoring);
```

 [[/scoring/hypno_classic.jpg]]

 ## Change time axis
```
cfg=[];

%alter time axis
cfg.timeunitdisplay='hours'; %show hours instead of minutes
cfg.timeticksdiff=120; %separation between ticks (in minutes, even when "timeunitdisplay" is not in minutes)
cfg.timemin=60*10; %minimum amount of time to plot (in ninutes, convenient to align hypnograms of different durations)

%alter axis labels
cfg.xlabel='time (h)';
cfg.ylabel='stage';

cfg.title='classic_2';

st_hypnoplot(cfg,scoring);
```

 [[/scoring/hypno_classic2.jpg]]
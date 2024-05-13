Hypnograms can be created using the function _st_hypnoplot_. This function uses the _scoring_ structure as an input, and supports many visualization options, including adding events (see final example).

Below follows a tour of some of these options: consult _st_hypnoplot_ for all currently available options.

# Classic hypnograms

## Basic
```
cfg=[];
cfg.plottype='classic'; %default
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
[[/scoring/hypno_classic_2.jpg]]

## Change time axis again and remove unknown/excluded
```
cfg=[];

%alter time axis
cfg.timeunitdisplay='time'; %use clock time, as taken from scoring.startdatetime
cfg.timeticksdiff=30;

%remove unnecessary parts
cfg.plotunknown='no'; %remove "unknown"
cfg.plotexcluded='no'; %remove "excluded epochs"

cfg.title='classic_3';

fh=st_hypnoplot(cfg,scoring);
```
[[/scoring/hypno_classic_3.jpg]]

## Remove sleep opportunity markers
```
cfg=[];

cfg.plotsleeponset  = 'yes';%default
cfg.plotsleepoffset = 'yes';%default
cfg.plotsleepopon    = 'no';
cfg.plotsleepopoff    = 'no';

cfg.plotunknown='no'; %remove "unknown"
cfg.plotexcluded='no'; %remove "excluded epochs"

cfg.title='classic_4';

st_hypnoplot(cfg,scoring);
```
[[/scoring/hypno_classic_4.jpg]]

## Adjust sleep onset definition
When plotting a sleep onset marker, this information is taken from a call to the function _st_sleeponset_, using default values. The sleep onset definition can be changed to e.g. the first occurrence of N3. See _st_sleeponset_ for possible options.
```
cfg=[];

cfg.sleeponsetdef='N3'; %set to N3
cfg.plotsleeponset  = 'yes';
cfg.plotsleepoffset = 'yes';
cfg.plotsleepopon    = 'no';
cfg.plotsleepopoff    = 'no';

cfg.plotunknown='no'; %remove "unknown"
cfg.plotexcluded='no'; %remove "excluded epochs"

cfg.title='classic_5';

st_hypnoplot(cfg,scoring);
```
[[/scoring/hypno_classic_5.jpg]]


# Colorbar hypnograms
```
cfg=[];
cfg.plottype='colorbar';

%remove unnecessary parts
cfg.plotlegend='no'; %remove legend for this plottype
cfg.plotunknown='no'; %remove "unknown"
cfg.plotexcluded='no'; %remove "excluded epochs"

cfg.title='colorbar';

st_hypnoplot(cfg,scoring);
 ```
 [[/scoring/hypno_colorbar.jpg]]

# Colorblocks hypnograms

## Basic
```
cfg=[];
cfg.plottype='colorblocks';

cfg.plotlegend='no'; %remove legend
cfg.plotunknown='no'; %remove "unknown"
cfg.plotexcluded='no'; %remove "excluded epochs"

cfg.title='colorblocks';

st_hypnoplot(cfg,scoring);
```
[[/scoring/hypno_colorblocks.jpg]]

## Adjust colors and connect blocks
Different color schemes are available.
```
cfg=[];
cfg.plottype='colorblocks';

cfg.colorscheme='restless';
cfg.colorblocksconnect='yes';

cfg.plotlegend='no'; %remove legend
cfg.plotunknown='no'; %remove "unknown"
cfg.plotexcluded='no'; %remove "excluded epochs"

cfg.title='colorblocks_2';

st_hypnoplot(cfg,scoring);
```
[[/scoring/hypno_colorblocks_2.jpg]]

## Add custom events
With a bit of work, custom events can also be displayed. Here, arousal information (which here happens to be contained in _scoring.arousals_) is added on top of the hypnogram.

Note that here we only have a **single event class** (arousals): it's also possible to plot **multiple event classes** (e.g., arousals and stimulus markers) by creating multiple rows in the relevant event fields.
```
cfg=[];

cfg.plottype='colorblocks';
cfg.colorscheme='restless';
cfg.colorblocksconnect='yes';
cfg.plotlegend='no'; %remove legend
cfg.plotunknown='no'; %remove "unknown"
cfg.plotexcluded='no'; %remove "excluded epochs"

%set up basic event structure
cfg.eventtimes = {scoring.arousals.start'}; %start times in seconds
cfg.eventdurations = {scoring.arousals.duration'}; %optionally, their duration
cfg.eventlabels = {'arousals'}; %a label

%some customizations
cfg.eventcolors = [1 0 1]; %color (RGB values)
cfg.eventheight = [0.5]; %height of the bars
cfg.eventalign = {'center'}; %alignment
cfg.offset_event_y = [0]; %y offset

cfg.title='colorblocks_arousals';

st_hypnoplot(cfg,scoring);
```
[[/scoring/hypno_colorblocks_arousals.jpg]]

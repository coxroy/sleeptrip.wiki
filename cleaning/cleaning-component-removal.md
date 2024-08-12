After performing [**ICA decomposition**](https://github.com/coxroy/sleeptrip/wiki/cleaning-ICA), components reflecting artifacts need to be identified and removed. SleepTrip does not contain dedicated functions for component inspection or removal. Rather, these functions are available via various FieldTrip functions.

Consult FieldTrip's tutorial page for further background: [https://www.fieldtriptoolbox.org/tutorial/ica_artifact_cleaning](https://www.fieldtriptoolbox.org/tutorial/ica_artifact_cleaning)

# Component Inspection

Use FieldTrip's _ft_databrowser_ to inspect timecourses and topographies of components. Consult that function for all available options.

```
cfg = [];
cfg.elec=elec;
cfg.viewmode = 'component';
cfg.compscale = 'local';        %scale each component independently
cfg.continuous = 'yes';
cfg.blocksize = 30;             %window/epoch size. set to e.g. 60 or 300 for faster scrolling
cfg.ylim =[-5 5];               %y range
cfg.channel = comp.label;       %names of components to display. here we plot all components at once. set to e.g. comp.label(1:20) for better visibility of topographies

ft_databrowser(cfg,comp);
```

- use the "segment" and adjacent arrow buttons to select time windows and scroll horizontally through the recording
- use the "component" and adjacent arrow buttons to select components and scroll vertically through components

Another helpful function for showing component topographies is FieldTrip's _ft_topoplotIC_.

**Tip: to simultaneously inspect component and channel time courses, open both a _databrowser_ and _scorebrowser_.**

# Component Removal

Once components for removal have been selected, use FieldTrip's _ft_rejectcomponent_ to subtract these components from the data:

```
%set up a vector with indices of components to remove
removeCompInds=[3 6 7 8 10 12 13 42];

%set up cfg
cfg=[];
cfg.component=removeCompInds;

%remove the components
data_comps_removed=ft_rejectcomponent(cfg, comp);

```
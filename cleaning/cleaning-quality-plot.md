Once artifacts have undergone [**grid-based processing**](https://github.com/coxroy/sleeptrip/wiki/cleaning-process-artifacts), a **data quality plot** can be generated using _st_plot_data_quality_. This function takes `cfg_artifacts` as input, and generates a Matlab figure.

A data quality plot visualizes the most important aspects of grid-based artifact processing, including summary statistics, various overlaid grids, a topography, and a hypnogram. This information can be helpful to provide an immediate impression of data integrity without scrolling through an entire recording.

[[/cleaning/artifacts_data_quality.jpg]]

Various options are availabe to customize what is being plot, and a figure title can be added.

# Plot Style

The plot style can be set by specifying `cfg_artifacts.style`.

## Full

The standard plot style ("full") is created as follows.

```
cfg_artifacts.style = 'full';           %default (may be left out)
cfg_artifacts.title = 'My Title';       %optional figure title

st_plot_data_quality(cfg_artifacts);
```

This generates a figure that overlays information fom various grids:
- gray: basic artifacts (= merger of all individual artifact grids)
- red: rejected segments
- magenta: spatial expansion
- gold: temporal expansion (= bad channels)

[[/cleaning/artifacts_data_quality_full.jpg]]

## Basic

Display basic artifacts only (excluding rejected segments, spatial/temporal expansion).

```
cfg_artifacts.style = 'basic';  
```
[[/cleaning/artifacts_data_quality_basic.jpg]]

## Individual Detectors

Display artifacts from an individual detector by providing its name.

```
cfg_artifacts.style = 'highamp';
```
[[/cleaning/artifacts_data_quality_highamp.jpg]]


```
cfg_artifacts.style = 'lowamp';
```
[[/cleaning/artifacts_data_quality_lowamp.jpg]]

# Saving

Sleeptrip does not offer direct functionality for saving the quality plot, but Matlab has several builtin options for saving figures. In newer Matlab versions (R2020a or later), _exportgraphics_ works well.

```
fh=st_plot_data_quality(cfg_artifacts);     %fh: figure handle

exportgraphics(fh,'test.jpg');              %see Matlab documentation for supported file formats etc.
```


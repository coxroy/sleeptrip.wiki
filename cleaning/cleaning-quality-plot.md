Once artifacts have undergone [**grid-based processing**](https://github.com/coxroy/sleeptrip/wiki/cleaning-process-artifacts), a **data quality plot** can be generated using _st_plot_data_quality_. This function takes `cfg_artifacts` as input, and generates a Matlab figure.

A data quality plot visualizes the most important aspects of grid-based artifact processing, including summary statistics, various overlaid grids, a topography, and a hypnogram. This information can be helpful to provide an immediate impression of data integrity without scrolling through an entire recording.

[[/cleaning/artifacts_data_quality.jpg]]

Various options are availabe to customize what is being plot. 
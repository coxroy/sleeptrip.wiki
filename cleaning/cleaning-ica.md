Independent Component Analysis (ICA) can be performed using _st_run_ica_. This function takes `cfg` and `data` as inputs. Outputs are `comp` (FieldTrip component structure) and `comp_probs` (IClabel-derived probability table of component identities).

- _st_run_ica_ only performs the **decomposition** into components: it does not **remove** any components (artifactual or otherwise). See [**component removal**](https://github.com/coxroy/sleeptrip/wiki/cleaning-component-removal)

- when including ICA in the cleaning pipeline, it is recommended to perform ICA-based cleaning first, i.e. **before** regular artifact detection and data repair. The rationale behind this is:
1. segment-wise data repair alters the data rank of each segment, making the data less suitable for subsequent ICA (which assumes stable statistical properties and data rank)
2. by reducing the presence of certain artifacts (e.g., ocular), data repair makes it less likely that such artifacts will end up in separable component(s) during subsequent ICA

There exists a large body of work on the theory, maths, and practice of ICA. Consult some of these external resources to get started (and beware the typical focus on wake/task-based EEG):
- [FieldTrip ICA tutorial](https://www.fieldtriptoolbox.org/tutorial/ica_artifact_cleaning/)
- [EEGLAB ICA introduction](https://eeglab.org/tutorials/06_RejectArtifacts/RunICA.html)
- [EEGLAB ICA background](https://eeglab.org/tutorials/ConceptsGuide/ICA_background.html)

[[/cleaning/artifacts_ICA.jpg]]

# Default ICA Decomposition

Ensure the following variables are available:
- `data` (typically raw/uncleaned, continuous)
- `elec` (matching `data`)
- `scoring` (matching `data`)

Default ICA decomposition:
- preclean `data` to avoid supplying overly noisy signal to the ICA algorithm
- perform ICA decomposition using _runica_ on the complete data (= all sleep stages)
- run IClabel plugin to classify retuned components

```
cfg=[];
cfg.elec = elec;
cfg.scoring = scoring;

[comp, comp_probs] = st_run_ica(cfg,data);           %perform ICA decomposition
```
# Restrict ICA to Requested Sleep Stages

By default, ICA decomposition is performed on the entire recording, which can be very time-consuming. Specify `cfg.stages_ica_train` to restrict ICA decomposition to particular sleep stages:

```
cfg.stages_ica_train = {'W','N1','R'};      %train ICA algorithm on specified stages (default: all available stages in scoring.label)
```

Here, ICA is run on the sleep stages most likely to contain artifact (i.e., W, N1, R). Later, selected artifactual components may be subtracted from the entire recording, often with qualitative improvements even for stages not part of the training data (i.e., N2, N3). 

# ICA Precleaning

To prevent ICA from allocating valuable components to extremely noisy data segments or channels, by default the data supplied to the ICA algorithm undergoes some precleaning itself. This is done by running a simplified version of the artifact detection and data repair functions, with the goal of removing/repairing the very "worst" data segments/channels. The precleaning option can be turned off by specifying `cfg.preclean`:

```
cfg.preclean = 'no';        %default: 'yes'
```

When performing ICA precleaning, it operates as follows:

- perform artifact detection using default artifact detectors "highamp" and "deviant" (see [detector set](https://github.com/coxroy/sleeptrip/wiki/cleaning-detector-set)), restricted to the sleep stages supplied in `cfg.stages_ica_train`

- data segments where > 50% of channels are artifactual are marked for rejection (restricted to `cfg.stages_ica_train`)

- channels artifactual for > 10% of data belonging to `cfg.stages_ica_train` are marked for repair and interpolated across the entire recording (i.e., not segment-wise)

- uninterrupted data bouts belonging to `cfg.stages_ica_train` and with a minumum length of 30 s are selected and concatenated into pseudocontinuous form for ICA decomposition

Depending on data properties, the default detectors may not be adequate. It is therefore possible to provide a custom detector set for use in ICA precleaning. Specify `cfg.detector_set` to do so:

```
cfg.detector_set = myCustomDetectorSetICA;
```
For instructions on how to create a custom detector set, see [detector set](https://github.com/coxroy/sleeptrip/wiki/cleaning-detector-set) page.

# Runica

Actual ICA is performed using the _runica_ function, which is identical to the one used by e.g. FieldTrip and EEGLAB.

Since _runica_ allows setting various options, these have been made available to _st_run_ica_ via `cfg.runica_opts`. Perhaps the most useful option is to limit the number of returned components by performing PCA (Principal Component Analysis), as it may not be practical to visually inspect e.g. 200 components.

Note: the PCA option is automatically invoked when the data are not full rank (i.e., incomplete linear independence between channels), which is typically the case when channels have been interpolated during ICA precleaning.

Examples:

```
cfg.runica_opts = {'pca',64};               %prior to ICA, run PCA and retain 64 Principal Components (and ultimately 64 ICs) 

cfg.runica_opts = {'pca',32,'extended',1};  %run "extended" form of ICA on 32 PCs 
```

Consult _runica_ for all available options.

# IClabel

By default, the IClabel plugin for EEGLAB is run on the returned components (Pion-Tonachini et al., 2019). This provides probabilities of a component belonging to each of seven classes (brain, muscle, eye, heart, line noise, channel noise, other).

IClabel provides classification information by comparing components to templates, which in turn are based on human annotation of many thousands of components. Importantly, however, IClabel’s templates are trained exclusively on wake data, and classification of sleep EEG components is therefore far from perfect. Nonetheless, labeling of ocular and cardiac components often appears quite reasonable and may assist manual selection of components to remove.

Specify `cfg.iclabel` to turn off this option:

```
cfg.iclabel = 'no';     %default: 'yes'
```
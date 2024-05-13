# The SleepTrip *scoring* structure

SleepTrip represents sleep scores and associated information in a Matlab structure with specific properties, often called _scoring_. At its most basic, _scoring_ holds a sequence of stage labels (e.g., 'W' 'W' 'N1' 'N2'...) along with the epoch size used for scoring. However, many additional pieces of information can be part of the _scoring_, such as:
* start/end of the sleep opportunity (also called "lights out period")
* excluded epochs
* scored arousals

A _scoring_ ultimately comes from manual or automated scoring of an EEG recording - either done within or outside of SleepTrip. However, many functions do not require access to the original EEG data. For example, routines for creating hypnograms and calculating sleep architecture require only a _scoring_ as input.

In contrast, various data processing functions require (or optionally use) a corresponding _scoring_. For example, _st_scorebrowser_ uses _scoring_ to display sleep stages (and possibly arousals) alongside EEG signals, and various artifact-related functions also rely on _scoring_ information.

Note that a _scoring_ holds only one sequence of stage labels: if a recording was scored by several scorers, these would be represented by multiple _scorings_.

_scoring_ can vary in the fields present, but may look something like this:
```
scoring = 

  struct with fields:

         epochs: {1×901 cell}
       excluded: [0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 … ]
          label: {6×1 cell}
            cfg: [1×1 struct]
    epochlength: 30
     dataoffset: 0
       standard: 'aasm'
       arousals: [57×5 table]
      sleepopon: 0
     sleepopoff: 27017
     startdatetime: 2017-10-30 23:28:58.000
```

basic fields
* scoring.epochs contains a sequence of stage labels
* scoring.excluded contains a logical vector of epochs (same length as scoring.epochs) to be ignored by certain downstream functions (usually all zeroes = don't exclude anything)
* scoring.label contains all valid stage labels for the current scoring standard. Here (and typical): `{'?'}    {'N1'}    {'N2'}    {'N3'}    {'R'}    {'W'}`. Note the special `{'?'}` for an unknown stage.
* scoring.standard: the scoring standard, which should generally be "aasm"
* scoring.epochlength: length of epoch (scoring window), in seconds
* scoring.dataoffset: time, in seconds, that a scoring leads or lags a corresponding _data_ variable (usually 0).

optional fields
* scoring.startdatetime: timestamp of scoring start, as datetime format
* scoring.sleepopon / scoring.sleepopoff: onset / offset of sleep opportunity relative to start of the scoring, in seconds. here, "sleep opportunity" refers to what is traditionally called the "lights out period".
* scoring.arousals: a table containing event information of individual arousals (typically created when reading from a known file format)

[deprecated fields]
* scoring.lightson / scoring.lightsoff: similar to sleepopon / sleepopoff. Having these fields present may confuse SleepTrip, and it is recommended to remove them.

# Creating a *scoring* from file

Raw scoring information can be read in using _st_read_scoring_. This function accommodates both various known file formats (e.g., somnomedics, zmax, sleep cure solutions) and custom formats. It can also be used to load a previously saved _scoring_ structure (=SleepTrip format). Regardless, always inspect the resulting _scoring_ for completeness (e.g., correct number of epochs, presence of _sleepopon_ and _sleepopoff_ fields).

## Known formats
Consult _st_read_scoring_ for presently recognized scoring file formats. Note that different file formats may contain different kinds of information: while all should contain a sequence of stage labels, the availability of other pieces of information (e.g., sleep opportunity markers, scoring start date/time, arousals) can vary widely and may or may not be automatically imported.

The basic routine for importing a known scoring format is:
```
cfg = [];
cfg.scoringfile      = 'path_to_scoring_file';
cfg.scoringformat    = 'sleep_cure_solutions_xml'; %a known scoring format
cfg.epochlength     = 30; %also the default if not provided
cfg.to = 'aasm'; %the scoring standard the imported scoring should have (typically "aasm")

scoring = st_read_scoring(cfg);
```

## Custom file format
Custom table-like formats (e.g., txt, csv, tsv) and xml formats may be read in as follows.

First, specify a _scoremap_ indicating the mapping from the original to the new (typically aasm) stage labels:
```
scoremap = [];
scoremap.labelold  = {'wake', 'nrem1',  'nrem2',  'nrem3',  'rem'}; %stage labels used in original file
scoremap.labelnew  = {'W', 'N1', 'N2', 'N3', 'R'};
scoremap.unknown   = '?'; %also specify the label for "unknown"
```

Next, set up a _cfg_ that includes the _scoremap_ and several other attributes of the to-be-read file:
```
cfg = [];
cfg.standard = 'custom'; %the "old" standard
cfg.to='aasm'; %the "new" standard
cfg.scoremap=scoremap;
cfg.scoringfile = 'path_to_scoring_file';
cfg.datatype='columns'; %use "columns" for table-like format, or "xml"
cfg.skiplines = 1; %header lines to be skipped
cfg.columnnum = 3; %column number containing sleep stage labels

scoring = st_read_scoring(cfg,scoring_raw);
```

## Adding/updating _scoring_ fields
Depending on how a _scoring_ was imported, it may lack important fields.

It is recommended to always provide values for the fields _sleepopon_ and _sleepopoff_. Without these, various sleep architecture variables can not be determined (e.g., sleep onset latency).

In case sleep opportunity information is available from another source, it can be manually added to the _scoring_:
```
scoring.sleepopon=mySleepOpOn;
scoring.sleepopoff=mySleepOpOff;
```

If no information on the sleep opportunity is available, consider setting these fields to the start/end of the scoring (i.e., treat the entire scoring as the sleep opportunity):
```
scoring.sleepopon=0;
scoring.sleepopoff=length(scoring.epochs)*scoring.epochlength;
```
Outdated or otherwise unwanted fields (e.g., _lightson_ and _lightsoff_) may be removed as follows:
```
scoring=rmfield(scoring,'lightson'); %removes a field
scoring=rmfield(scoring,'lightsoff'); 
```

# Saving / writing a *scoring* to file

Use _st_write_scoring_ to save a _scoring_.

To store in SleepTrip format (save _scoring_ into a .mat file):
```
cfg=[];
cfg.filename='path_to_new_scoring_file'
cfg.datatype='sleeptrip'; %also default

st_write_scoring(cfg, scoring)
```
It's also possible to export the _scoring_ into a tabular format (txt, csv, tsv). Note that **only sleep stage information will be exported**, not any information contained in the other _scoring_ fields (e.g., sleep opportunity information, arousals).
```
cfg=[];
cfg.filename='path_to_new_scoring_file'
cfg.datatype='numbersincolumns';
cfg.columndelimimter =...
cfg.fileencoding =...
...

st_write_scoring(cfg, scoring)
```

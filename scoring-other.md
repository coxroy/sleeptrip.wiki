# Other _scoring_ utilities

Various other functions are available to manipulate or analyze scoring information. Some of these are listed below. Consult these functions for information on their useage.

## Reading/writing
_st_read_scoring_: import scoring information from various known or custom file formats into a SleepTrip _scoring_ structure

_st_write_scoring_: export a SleepTrip _scoring_ structure to a text file

## Manipulation
_st_scoringdummy_: create a "dummy" _scoring_ of specified length with fake scores. convenient for testing purposes, e.g. when a function requires both _data_ and _scoring_ structures but the data hasn't been scored yet

_st_cutscoring_: cuts a scoring into overlapping or non overlaping pieces of a specific length relative to sleep onset or other references, or just cuts out one specific part

_st_scoring_change_epochlength_: changes the epoch length (e.g. 30 s) to a desired epoch length with interpolation/extrapolation of epochs

## Analysis
_st_scoringcomp_ compares several _scorings_ of the same recording against each other using several measures of accuracy (agreement, Fleiss's/Cohen's kappa),constructs a "consensus" scoring, and provides contingency tables/confusion matrices between scoring pairs
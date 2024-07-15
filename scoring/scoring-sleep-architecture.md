Several functions extract features of sleep architecture from a _scoring_:

* _st_scoringdescriptives_ is the primary function for calculating a large number of sleep architecture variables, such a total sleep time, sleep efficiency, time and percentage of time spent in individual sleep stages, arousal indices (if arousals are present in the _scoring_)
* _st_sleeponset_ (also called by _st_scoringdescriptives_) determines the sleep onset according to a user-specified definition


# st_scoringdescriptives
_st_scoringdescriptives_ aims to provide a comprehensive account of sleep architecture variables. At present, over 200 variables are returned.

Note that different sleep variables encountered in the literature (e.g., time in bed, sleep onset latency) can be ambiguous as to their precise calculation. SleepTrip provides both different variants of many sleep variables, and offers several configuration options for more control.

## Default
The default way of getting sleep architecture variables is as follows:
 ```
cfg=[]; %empty cfg -> use defaults
result=st_scoringdescriptives(cfg,scoring);
 ```
This returns a structure:
```
result = 

  struct with fields:

      ori: 'st_scoringdescriptives'
     type: 'descriptive'
      cfg: [1×1 struct]
    table: [1×214 table]
```
Sleep architecture information is contained inside the table. Below, an overview of the different variables and their interpretation is given. 

```
table2struct(result.table) %for easier viewing

ans = 

  struct with fields:

    #basics
                                                      scoringfile: 'some_file_name' %original file from which the scoring is derived
                                                         standard: 'aasm' %scoring standard
                                           sleep_onset_definition: 'N1_XR' %sleep onset definition used: see st_sleeponset
                                             epoch_length_seconds: 30 %epoch length
                                                  data_offset_min: 0 %offset between scoring and data

    #global variables
                                             scoring_duration_min: 516.5000 %duration of the scoring (="total recording time" or "time in bed")
                                  sleep_opportunity_on_to_off_min: 506.3667 %duration of sleep opportunity (if markers present, = "time in bed")
                                        lightsoff_to_lightson_min: NaN %duration of lights off period (if markers present, deprecated -> use sleep_opportunity_on_to_off_min)
                                  total_sleep_period_duration_min: 503 %duration of sleep period (sleep onset to sleep offset, depends on sleep onset definition)
                         total_sleep_duration_in_sleep_period_min: 479.5000 %duration of sleep in sleep period ("total sleep time")
         sleep_eff_total_sleep_dur_in_sleep_prd_perc_of_sleep_prd: 95.3280 %percentage of sleep period spent asleep (sleep efficiency, EXCLUDING wake before sleep onset) 
      sleep_eff_total_sleep_dur_in_sleep_prd_perc_of_sleep_opport: 94.6942 %percentage of sleep opportunity spent asleep (sleep efficiency, INCLUDING wake before sleep onset)
                                            
    %latencies
                                            sleep_onset_delay_min: 2.8833 %time from start of sleep opportunity to sleep onset ( ="sleep onset latency", depends on sleep onset definition)
                                                     N1_delay_min: 0 %time from sleep onset to first occurrence of N1 (depends on sleep onset definition)
                                                     N2_delay_min: 1.5000 
                                                    SWS_delay_min: 16.5000 %N3 (or S3/S4 for R&K)
                                                     S4_delay_min: NaN %R&K only
                                                      R_delay_min: 161
                                           
    %time spent in stage, during sleep period
                                           N1_of_sleep_period_min: 24.5000 
                                           N2_of_sleep_period_min: 321 
                                           N3_of_sleep_period_min: 62 
                                           S4_of_sleep_period_min: 0 %(R&K only)
                                            R_of_sleep_period_min: 72
                       Wake_after_sleep_onset_of_sleep_period_min: 23.5000 % ="wake after sleep onset" (excluding potential post-sleep-period W)
                                Movement_Time_of_sleep_period_min: 0 %(R&K only)
                                     Artifact_of_sleep_period_min: 0 %for artifact (deprecated)
                                      Unknown_of_sleep_period_min: 0 %for stage ?/unknown
                                          SWS_of_sleep_period_min: 62 %S3/S4 (R&K only)
                                   NR_with_N1_of_sleep_period_min: 407.5000 %N1+N2+N3 (or S1+S2+S3+S4 for R&K)
                                NR_without_N1_of_sleep_period_min: 383 %N2+N3 (or S2+S3+S4 for R&K)

    %time spent in stage during scoring (irrespective of sleep period/sleep opportunity)
                                               N1_all_scoring_min: 24.5000
                                               N2_all_scoring_min: 321
                                               N3_all_scoring_min: 62
                                               S4_all_scoring_min: 0
                                                R_all_scoring_min: 72
                                             Wake_all_scoring_min: 37
                                    Movement_Time_all_scoring_min: 0
                                         Artifact_all_scoring_min: 0
                                          Unknown_all_scoring_min: 0
                                              SWS_all_scoring_min: 62
                                       NR_with_N1_all_scoring_min: 407.5000
                                    NR_without_N1_all_scoring_min: 383
                                          
    %percentage of sleep period spent in stage (=contribution of sleep/wake stages to sleep period)
                                          N1_perc_of_sleep_period: 4.8708
                                          N2_perc_of_sleep_period: 63.8171
                                          N3_perc_of_sleep_period: 12.3260
                                          S4_perc_of_sleep_period: 0
                                           R_perc_of_sleep_period: 14.3141
                      Wake_after_sleep_onset_perc_of_sleep_period: 4.6720
                               Movement_Time_perc_of_sleep_period: 0
                                    Artifact_perc_of_sleep_period: 0
                                     Unknown_perc_of_sleep_period: 0
                                         SWS_perc_of_sleep_period: 12.3260
                                  NR_with_N1_perc_of_sleep_period: 81.0139
                               NR_without_N1_perc_of_sleep_period: 76.1431

    %percentage of "sleep in sleep period" spent in stage (=contribution of sleep stages to total sleep time)
                                N1_perc_of_slp_prd_sleep_duration: 5.1095
                                N2_perc_of_slp_prd_sleep_duration: 66.9447
                                N3_perc_of_slp_prd_sleep_duration: 12.9301
                                S4_perc_of_slp_prd_sleep_duration: 0
                                 R_perc_of_slp_prd_sleep_duration: 15.0156
            Wake_after_sleep_onset_perc_of_slp_prd_sleep_duration: 4.9009
                     Movement_Time_perc_of_slp_prd_sleep_duration: 0
                          Artifact_perc_of_slp_prd_sleep_duration: 0
                           Unknown_perc_of_slp_prd_sleep_duration: 0
                               SWS_perc_of_slp_prd_sleep_duration: 12.9301
                        NR_with_N1_perc_of_slp_prd_sleep_duration: 84.9844
                     NR_without_N1_perc_of_slp_prd_sleep_duration: 79.8749
                                          
    #in case epochs have been flagged for exclusion in scoring.excluded
                                          N1_without_excluded_min: 24.5000
                                          N2_without_excluded_min: 321
                                          N3_without_excluded_min: 62
                                          S4_without_excluded_min: 0
                                           R_without_excluded_min: 72
                      Wake_after_sleep_onset_without_excluded_min: 23.5000
                               Movement_Time_without_excluded_min: 0
                                    Artifact_without_excluded_min: 0
                                     Unknown_without_excluded_min: 0
                                         SWS_without_excluded_min: 62
                                  NR_with_N1_without_excluded_min: 407.5000
                               NR_without_N1_without_excluded_min: 383
                         N1_without_excluded_perc_of_sleep_period: 4.8708
                         N2_without_excluded_perc_of_sleep_period: 63.8171
                         N3_without_excluded_perc_of_sleep_period: 12.3260
                         S4_without_excluded_perc_of_sleep_period: 0
                          R_without_excluded_perc_of_sleep_period: 14.3141
     Wake_after_sleep_onset_without_excluded_perc_of_sleep_period: 4.6720
              Movement_Time_without_excluded_perc_of_sleep_period: 0
                   Artifact_without_excluded_perc_of_sleep_period: 0
                    Unknown_without_excluded_perc_of_sleep_period: 0
                        SWS_without_excluded_perc_of_sleep_period: 12.3260
                 NR_with_N1_without_excluded_perc_of_sleep_period: 81.0139
              NR_without_N1_without_excluded_perc_of_sleep_period: 76.1431
               N1_without_excluded_perc_of_slp_prd_sleep_duration: 5.1095
               N2_without_excluded_perc_of_slp_prd_sleep_duration: 66.9447
               N3_without_excluded_perc_of_slp_prd_sleep_duration: 12.9301
               S4_without_excluded_perc_of_slp_prd_sleep_duration: 0
                R_without_excluded_perc_of_slp_prd_sleep_duration: 15.0156
      Wake_after_SO_without_excluded_perc_of_slp_prd_slp_duration: 4.9009
    Movement_Time_without_excluded_perc_of_slp_prd_sleep_duration: 0
         Artifact_without_excluded_perc_of_slp_prd_sleep_duration: 0
          Unknown_without_excluded_perc_of_slp_prd_sleep_duration: 0
              SWS_without_excluded_perc_of_slp_prd_sleep_duration: 12.9301
       NR_with_N1_without_excluded_perc_of_slp_prd_sleep_duration: 84.9844
    NR_without_N1_without_excluded_perc_of_slp_prd_sleep_duration: 79.8749
                                        
    %time spent in stage before sleep onset
                                        N1_before_sleep_onset_min: 0
                                        N2_before_sleep_onset_min: 0
                                        N3_before_sleep_onset_min: 0
                                        S4_before_sleep_onset_min: 0
                                         R_before_sleep_onset_min: 0
                                      Wake_before_sleep_onset_min: 13
                             Movement_Time_before_sleep_onset_min: 0
                                  Artifact_before_sleep_onset_min: 0
                                   Unknown_before_sleep_onset_min: 0
                                       SWS_before_sleep_onset_min: 0
                             NR_before_sleep_onset_without_N1_min: 0
                          
    %WASO-related
                          longest_WASO_period_of_sleep_period_min: 10
                longest_WASO_period_after_latency_after_SlpOn_min: 300
                     
    %---marker information---
    %markers indicating whether sleep period is allowed to exceed sleep opportunity
                     allowed_sleep_onset_before_sleep_opportunity: 0
                     allowed_sleep_offset_after_sleep_opportunity: 0

    %marker presence in scoring
                                      sleep_opportunity_on_exists: 1
                                     sleep_opportunity_off_exists: 1
                                                lights_off_exists: 0
                                                 lights_on_exists: 0
                                         
    %marker values in scoring
                                         sleep_opportunity_on_min: 10.1167
                                        sleep_opportunity_off_min: 516.4833
                                                   lights_off_min: NaN
                                                    lights_on_min: 516
                         
    %latencies to sleep period start/end, relative to scoring start
                         sleep_onset_time_after_scoring_start_min: 13
                        sleep_offset_time_after_scoring_start_min: 516
                               
    %number of uninterrupted bouts during sleep period
                               N1_number_of_bouts_in_sleep_period: 23
                               N2_number_of_bouts_in_sleep_period: 24
                               N3_number_of_bouts_in_sleep_period: 5
                               S4_number_of_bouts_in_sleep_period: 0
                              REM_number_of_bouts_in_sleep_period: 7
                             Wake_number_of_bouts_in_sleep_period: 16
                     MovementTime_number_of_bouts_in_sleep_period: 0
                         Artifact_number_of_bouts_in_sleep_period: 0
                          Unknown_number_of_bouts_in_sleep_period: 0
                              SWS_number_of_bouts_in_sleep_period: 5
                         NRwithN1_number_of_bouts_in_sleep_period: 23
                               NR_number_of_bouts_in_sleep_period: 19
                                     sleep_period_number_of_bouts: 17
                                 non_sleep_period_number_of_bouts: 16
              WakeAndMovementTime_number_of_bouts_in_sleep_period: 16
                                
    #stage transitions
                                stage_transitions_in_sleep_period: 74
                stage_transitions_density_per_min_in_sleep_period: 0.1471
                                                  
    #---arousals (if present in scoring)--
    #numbers
                                                  arousals_number: 69
                                  arousals_number_in_sleep_period: 69
                               arousals_number_N1_in_sleep_period: 15
                               arousals_number_N2_in_sleep_period: 31
                               arousals_number_N3_in_sleep_period: 2
                               arousals_number_S4_in_sleep_period: NaN
                                arousals_number_R_in_sleep_period: 12
                             arousals_number_WASO_in_sleep_period: 9
                             
    #densities (per min)
                            arousals_density_per_min_sleep_period: 0.1372
                   arousals_density_per_min_sleep_in_sleep_period: 0.1439
                      arousals_density_per_min_N1_in_sleep_period: 0.6122
                      arousals_density_per_min_N2_in_sleep_period: 0.0966
                      arousals_density_per_min_N3_in_sleep_period: 0.0323
                      arousals_density_per_min_S4_in_sleep_period: NaN
                       arousals_density_per_min_R_in_sleep_period: 0.1667
                    arousals_density_per_min_WASO_in_sleep_period: 0.3830
                
    #interruptions (per min) - experimental
                interrupts_W_MT_overall_durations_min_in_NR_epsds: 21.5000
                   interrupts_W_MT_mean_durations_min_in_NR_epsds: 1.5357
                               interrupts_W_MT_number_in_NR_epsds: 14
                      interrupts_W_MT_density_per_min_in_NR_epsds: 0.0326
                 interrupts_W_MT_overall_durations_min_in_R_epsds: 2
                    interrupts_W_MT_mean_durations_min_in_R_epsds: 1
                                interrupts_W_MT_number_in_R_epsds: 2
                       interrupts_W_MT_density_per_min_in_R_epsds: 0.0270
             interrupts_W_MT_overall_durations_min_in_ascNR_epsds: 15.5000
                interrupts_W_MT_mean_durations_min_in_ascNR_epsds: 2.2143
                            interrupts_W_MT_number_in_ascNR_epsds: 7
                   interrupts_W_MT_density_per_min_in_ascNR_epsds: 0.0556
             interrupts_W_MT_N1_overall_durations_min_in_NR_epsds: 43
                interrupts_W_MT_N1_mean_durations_min_in_NR_epsds: 2.1500
                            interrupts_W_MT_N1_number_in_NR_epsds: 20
                   interrupts_W_MT_N1_density_per_min_in_NR_epsds: 0.0466
          interrupts_W_MT_N1_overall_durations_min_in_ascNR_epsds: 27
             interrupts_W_MT_N1_mean_durations_min_in_ascNR_epsds: 2.7000
                         interrupts_W_MT_N1_number_in_ascNR_epsds: 10
                interrupts_W_MT_N1_density_per_min_in_ascNR_epsds: 0.0794
              interrupts_W_MT_NR_overall_durations_min_in_R_epsds: 5.5000
                 interrupts_W_MT_NR_mean_durations_min_in_R_epsds: 2.7500
                             interrupts_W_MT_NR_number_in_R_epsds: 2
                    interrupts_W_MT_NR_density_per_min_in_R_epsds: 0.0270
          interrupts_W_MT_arsls_overall_durations_min_in_NR_epsds: 28.3893
             interrupts_W_MT_arsls_mean_durations_min_in_NR_epsds: 0.4654
                         interrupts_W_MT_arsls_number_in_NR_epsds: 61
                interrupts_W_MT_arsls_density_per_min_in_NR_epsds: 0.1422
           interrupts_W_MT_arsls_overall_durations_min_in_R_epsds: 3.8934
              interrupts_W_MT_arsls_mean_durations_min_in_R_epsds: 0.2596
                          interrupts_W_MT_arsls_number_in_R_epsds: 15
                 interrupts_W_MT_arsls_density_per_min_in_R_epsds: 0.2027
       interrupts_W_MT_arsls_overall_durations_min_in_ascNR_epsds: 18.9962
          interrupts_W_MT_arsls_mean_durations_min_in_ascNR_epsds: 0.6128
                      interrupts_W_MT_arsls_number_in_ascNR_epsds: 31
             interrupts_W_MT_arsls_density_per_min_in_ascNR_epsds: 0.2460
       interrupts_W_MT_N1_arsls_overall_durations_min_in_NR_epsds: 47.7595
          interrupts_W_MT_N1_arsls_mean_durations_min_in_NR_epsds: 0.9011
                      interrupts_W_MT_N1_arsls_number_in_NR_epsds: 53
             interrupts_W_MT_N1_arsls_density_per_min_in_NR_epsds: 0.1235
    interrupts_W_MT_N1_arsls_overall_durations_min_in_ascNR_epsds: 29.1936
       interrupts_W_MT_N1_arsls_mean_durations_min_in_ascNR_epsds: 1.1677
                   interrupts_W_MT_N1_arsls_number_in_ascNR_epsds: 25
          interrupts_W_MT_N1_arsls_density_per_min_in_ascNR_epsds: 0.1984
        interrupts_W_MT_NR_arsls_overall_durations_min_in_R_epsds: 7.2610
           interrupts_W_MT_NR_arsls_mean_durations_min_in_R_epsds: 0.5186
                       interrupts_W_MT_NR_arsls_number_in_R_epsds: 14
              interrupts_W_MT_NR_arsls_density_per_min_in_R_epsds: 0.1892
                    REM_fragmentation_density_per_hour_in_R_epsds: 11.3514
                              
    %cycle information
                              cycle_overall_duration_min_NR_epsds: 429
                               cycle_overall_duration_min_R_epsds: 74
                           cycle_overall_duration_min_ascNR_epsds: 126
                                                      cycle_label: 'non-separated'
                                                   cycle_complete: NaN
```

## Customization options and other considerations

### Include sleep opportunity markers
Several of the returned variables rely on the presence of the sleep opportunity markers (_scoring.sleepopon_ and _scoring.sleepopoff_). Without them, certain variables (e.g., _sleep_onset_delay_min_) cannot be meanigfully calculated and will return NaN:

```
scoring_tmp=scoring;
scoring_tmp.sleepopon=NaN; %or if empty

cfg=[];
result=st_scoringdescriptives(cfg,scoring_tmp);
result.table.sleep_onset_delay_min

ans =

   NaN
```

Consider providing default values if no other source of information is present, e.g.:

```
scoring.sleepopon=0;
scoring.sleepopoff=length(scoring.epochs)*scoring.epochlength;
```

### Rounding sleep opportunity markers
By default, certain variables based on (continuous) sleep opportunity markers (e.g., _sleep_onset_delay_min_) will return continuous values:

```
cfg=[];
result=st_scoringdescriptives(cfg,scoring);
result.table.sleep_onset_delay_min

ans =

    2.8833
```
However, since many other variables are constrained by the epoch size, it may be desirable to "round" sleep opportunity markers to the epoch size:

```
cfg=[];
cfg.fixindicatorstoepochlength='snap'; %move to start or end of epoch, whichever is closest
result=st_scoringdescriptives(cfg,scoring);
result.table.sleep_onset_delay_min

ans =

     3
```

### Handling sleep before/after the sleep period
Usually, all epochs scored as sleep fall inside the sleep opportunity window. Or in other words, the entire sleep period falls within the sleep opportunity window.

However, in some cases sleep may have been scored **before** the start of the sleep opportunity (as defined in _scoring.sleepopon_). Similarly, sleep may have been scored **after** the end of the sleep opportunity (as defined in _scoring.sleepopoff_). By default, Sleeptrip ignores sleep outside the sleep opportunity window for the calculation of most variables. However, it's possible to include these parts of sleep if so desired:
```
cfg.allowsleeponsetbeforesleepopon='yes'; %default: 'no'
cfg.allowsleepaftersleepopoff ='yes'; %default: 'no'
```

Another option is to adjust the sleep opportunity markers themselves.

### Handling sleep opportunity markers before/after the scoring
Usually, the sleep opportunity window falls inside the scoring, with both _scoring.sleepopon_ and _scoring.sleepopoff_ being positive numbers that don't exceed the length of the scoring (i.e., smaller than `length(scoring.epochs)*scoring.epochlength`).

However, in some cases the sleep opportunity markers may fall outside the scoring, for example when a recording was started too late or ended prematurely. By default, SleepTrip attempts to handle this situation, essentially assuming that missing epochs should be scored as W. If this is not desired, use the following to constrain sleep opportunity markers to the scoring:
```
allowsleepopoonbeforescoring='no'; %default: yes
allowsleepopoffafterscoring='no; %default: yes
```

Another option is to adjust the sleep opportunity markers themselves.

### Defining sleep onset
How sleep onset is defined plays a major role in the calculation of many sleep architecture variables. _st_scoringdescriptives_ allows changing this definition:
```
cfg.sleeponsetdef = 'XR'; %any non-wake stage
```
See _st_sleeponset_ below.

# st_sleeponset

_st_sleeponset_ finds both the sleep onset and sleep offset epoch numbers and stage labels that define the sleep period. The sleep onset can be found according to different definitions. This function is called internally be several other functions (including _st_scoringdescriptives_)

```
cfg=[];
cfg.sleeponsetdef='N1_XR'; %default: starting with first N1 directly followed by either N2, N3, (S4), or R, otherwise with first N2 or N3 or (S4) or R

[onsetnumber, lastscoredsleepstagenumber, onsetepoch, lastscoredsleepstage]=st_sleeponset(cfg,scoring)

onsetnumber =

    27

lastscoredsleepstagenumber =

        1032

onsetepoch =

    'N1'

lastscoredsleepstage =

    'N2'
```

Other useful options:
```
cfg.sleeponsetdef='XR'; %any sleep (=AASM definition)
cfg.sleeponsetdef='R'; %first REM
```
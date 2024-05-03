# Download
At present, there are two main versions (or forks) of SleepTrip in existence:
- the primary version developed and maintained by Frederik D Weber [Github](https://github.com/Frederik-D-Weber/sleeptrip)
- a version with added functionality, including automated artifact detection [Github](https://github.com/coxroy/sleeptrip)

Follow the links above to the version of your choice, and go to the green `<> Code` button for cloning/downloading options.

# Install
Do NOT add SleepTrip and all its subfolders to the Matlab path, as this may cause conflicts with Matlab's builtin code and/or other toolboxes (particularly eeglab). See this FieldTrip page for more information: [https://www.fieldtriptoolbox.org/faq/should_i_add_fieldtrip_with_all_subdirectories_to_my_matlab_path/](https://www.fieldtriptoolbox.org/faq/should_i_add_fieldtrip_with_all_subdirectories_to_my_matlab_path/).

Instead, add only the top-level folder to the Matlab path, followed by a call to the function `st_defaults`:
```
addpath(myPathToSleepTrip);
st_defaults; %initialization function that sets up SleepTrip
```

Tip: place this code in `startup.m` to ensure it's executed every time you start Matlab.
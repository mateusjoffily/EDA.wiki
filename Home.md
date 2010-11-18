#EDA Toolbox
______________________________________________________________________________________________________________________________

EDA is a [Matlab][] toolbox distributed under the free [GNU GPL][] license for [Electrodermal Activity][] (EDA) processing and analysis. The EDA Toolbox allows users to import data from commercial acquisition systems ([Biopac][] and [BrainProducts][]), preprocess, analyze and generated outputs of descriptive statistics using Matlab batch scripts (e.g. [eda_script.m][]) or through its own graphical user interface ([eda_gui.m][]).

Currently, the EDA Toolbox automatically detects Electrodermal Responses (EDRs) in the EDA signal and classify them according to Bucsein's<sup>[1][]</sup> terminology. The program measures several parameters from the detected EDRs: amplitude, rise time and slope. If a Matlab file (\*.mat) with the experimental conditions (i.e. names, onsets and durations) is provided, the program will also measure the EDR's latency, magnitude and the Electrodermal Level (EDL) for each event, grouping them according to the conditions.

The following sections consist of the most up-to-date documentation about EDA Toolbox:

* [Getting Started][] *(under construction)*
    * [Data File Conversion][]
    * [Low-pass Filtering][]
    * [Downsampling][] (*optional*)
    * [Automatic Detection of Electrodermal Responses (EDR)][]
    * [Visual Inspection and Manual Removal of Spurious Responses][] 
    * [Descriptive Statistics][]
* [Download and Installation][]
* [Compatibility and Requirements][]
* [Development History][]
* [References][]

**Note**: This document is published as a [wiki][] so that it can be edited by everyone. Please feel free to edit it for any improvements you feel are needed. I can always revert the changes, if I think it is necessary.

## <a name="getting_started" />Getting Started</a>

EDA Toolbox functions can be called from Matlab command line or directly from the EDA Toolbox Graphical User Interface (GUI). A batch script example with all the steps involved in a standard analysis is available in [eda_script.m][]. If you choose to use the GUI, you need to run 

`>> eda_gui` 

from the Matlab command line. This will open the EDA Toolbox GUI and all the functions are directly available from the interface. In certain cases, the command line option will allow for a more flexible control of the functions arguments.

The preprocessing and analysis of EDA signal involve some standard procedures that are described below:

### <a name="data_file_conversion" />Data File Conversion</a>

EDA data must be available in the Matlab workspace or in a Matlab \*.mat file

```matlab
 data  % m-by-n matrix of EDA data (m channels by n samples)
 fs    % EDA sampling rate (Hz)
```

If you already have your EDA data stored in a matrix named `data` and the sampling rate in a variable named `fs`, you skip to the next section [Low-pass Filtering][].

* Using the command line:

   EDA Toolbox offers two functions for file conversion: [acq2mat.m][] and [vhdmr2mat.m][]. The first one converts files from Biopac Acknowledge format (\*.acq) to Matlab format (\*.mat). The second one converts from Brain Products Vision Recorder format (\*.vhdmr) () to Matlab format (*.mat). To use these functions, type

   `>> [data fs] = acq2mat;`

   or 

   `>> [data fs] = vhdr2mat;`

   in the Matlab command line. A dialog box for the user to select a \*.acq or \*.vhdmr input file, respectively, will be displayed. The acquired data matrix, `data`, and its acquisition sampling rate, `fs`, will be returned as outputs. The returned variables will be used as inputs for the next preprocessing step. For more information on how to use them, type

   `>> help acq2mat` 

   or 

   `>> help vhdmr2mat` 

* Using the GUI:

   From the menu in the top of the GUI window, select **File > Import from File > Data**. In this case, \*.acq, \*.vhdmr or \*.mat input files can be selected. If a \*.mat file is chosen, it must contain a data matrix named `data` and a sampling rate scalar named `fs`.

### <a name="low_pass_filtering" />Low-pass Filtering</a>

The next step in the preprocessing of the EDA signal is to low-pass filter it. By default, EDA Toolbox will use a 5th-order low-pass Butterworth filter with cutoff frequency at 1Hz. These parameters can be changed both from the command line or the GUI.

* Using the command line:

   The function for filtering the EDA signal is [eda_filt.m][]. First, select which channel (i.e. row) from the data matrix should be filtered

  `>> nChan = 1;`

   Next, call the `eda_filt` function with the default filtering parameter

   `>> [eda filt] = eda_filt(data(nChan,:), fs, 'default');`

   If other filter configuration is desired, a `filt` structure array can be entered as input argument instead of the string 'default'. The filtered EDA signal, `eda`, and the filter parameters used, `filt`, are returned as outputs. For more information about [eda_filt.m][] and its arguments, type

   `>> help eda_filt` 

* Using the GUI:

   From the menu in the top of the GUI window, select **Data> EDA > Filter**.

### <a name="downsampling" />Downsampling</a> (*optional*)

Sometimes, the EDA signal might have been acquired with very high sampling rate (e.g. > 1000Hz). In these cases, the user may desire to downsample the original signal in order to save disk space and improve processing time. Usually, downsampling must be performed only after low-pass filtering the signal, and care must be taken for maintaining the [Shannon-Nyquist sampling theorem criterion][] (i.e. the sampling rate must be greater than twice the bandwith of the signal).

* Using the command line:

   The function for downsampling the EDA signal is [eda_downsample.m][]. The new sampling rate requested, which must be lowyer than the original, is entered as the third input argument to the function (e.g. 100 Hz < fs, but any other value could be used)

   `>> [eda fs] = eda_downsample(eda, fs, 100);`

   The new downsampled EDA signal, `eda`, and the new sampling rate, `fs`, are returned as outputs. In this example, the returned values will overwrite the initial `eda` and `fs` values. We decided for this procedure to keep using the same variable names in every processing step and to avoid vreating new variables. If the ratio between the original sampling rate (fs) and the requested sampling rate (e.g. 100 Hz) isnot an integer, the new sampling rate will be slightly different from the requested one. For more information on how to use [eda_downsample.m][], type

   `>> help eda_downsample` 

* Using the GUI:

   From the menu in the top of the GUI window, select **Data> EDA > Downsample**.
 
### <a name="automatic_edr_detection" />Automatic Detection of Electrodermal Responses (EDR)</a>

The next step is to automatically detect the Electrodermal Responses (EDR) in the EDA signal. First, the program calculate the approximate first time-derivative of the filtered EDA signal, using a difference function. The onset (valley) and peak of the EDRs are automatically detected when the first derivative changes sign. Onsets are identified by a negative to positive zero crossing, while peaks are identified by a positive to negative zero crossing. The EDR amplitude is calculated as the difference between the EDA signal amplitude at peak and onset times. The rise time is the interval between the onset and the peak time of the EDR. The slope is the rate of change of EDR amplitude, and it is calculated as the ratio between the EDR amplitude and its rise time. 

* Using the command line:

   The function for automatic detection of EDRs is [eda_edr.m][]. In Matlab command line, type

   `>> edr = eda_edr(eda, fs);`

   A structure array with threshold values for EDR detection can be passed as a third input argument to the function. By default, the following values are used as threshold

```matlab
   thresh_def.amp.min      = 0.02;  % EDR amplitude minimum value
   thresh_def.amp.max      = Inf;   % EDR amplitude maximum value
   thresh_def.slope.min    = 0.0;   % EDR slope minimum value
   thresh_def.slope.max    = Inf;   % EDR slope maximum value
   thresh_def.risetime.min = 0;     % EDR risetime minimum value
   thresh_def.risetime.max = Inf;   % EDR risetime maximum value
   thresh_def.overlap      = false; % Detect EDRs overlapping
```

Only EDRs within these threshold levels are detected by the program. Overlapping EDRs means that, if an accelerating deflection is found between a valley-peak pair, it will be assumed to be two overlapping EDRs and they will be treated separately by the program. Otherwise, the program will treat it as a single EDR. The `edr` output structure array contains the following information: EDR peaks index in the ´eda´ vector (iPeaks), EDR valleys index in ´eda´ vector (iValleys), EDR detection threshold used (thresh) and EDR type (type), which can be one of the following:

1. single response (never detected)
2. response overlaps preceding response during recovery time
3. response overlaps preceding response during rise time
4. response manually detected by the user (see section [Visual Inspection and Manual Removal of Spurious Responses][])

For more information on how to use [eda_edr.m][], type

`>> help eda_edr` 

* Using the GUI:

   From the menu in the top of the GUI window, select **Data> EDR > Automatic Detection**.

### <a name="visual_inspection" />Visual Inspection and Manual Removal of Spurious Responses</a>

Next, it is necessary to display the filtered EDA signal to monitor the quality of the recorded signal (actually, this should have been done just after the [Data File Conversion][]) and inspect the detected EDRs in order to remove any spurious response that might has been detected. For this purpose, the EDA graphical user interface (GUI) should be used. It offers a friendly interface for visualization of the EDA signal, detected EDRs, Electrodermal Level (EDL) and experimental conditions.

Each EDR is identified in the plot by a pair of valley (blue dot) and peak (red dot) in the plot. Clicking with the mouse over the plot allows for different operations to be performed. A left-click with he mouse over the EDA plot allows the manual addition or removal of an EDR. A right-click over a detected EDR will display a dialog box with a summary of the EDR parameters.

If a Matlab file (\*.mat) with the experimental conditions (i.e. names, onsets and durations) is provided, the program will also measure the EDR's latency and magnitude and the EDL for each event. The conditions file must include the three cell arrays (each 1-by-n) named `names`, `onsets` and `durations`

```matlab
   names=cell(1,5);       % contains the name of each conditions
   onsets=cell(1,5);      % contains the onsets of every event for each conditions
   durations=cell(1,5);   % contains the duration of every event for each conditions. 
                          % The duration vectors can contain a single entry if the 
                          % durations are identical for all events. 

    % required details of the second condition 
    % (the same should be repeated for the every conditions)
    names{2}='cond2';      
    onsets{2}=[10 40 70 100 130];
    durations{2}=[0 0 0 0 0];
```

Conditions file can be imported to the GUI, using the menu **File > Import from File > Conditions**. Conditions are displayed as shaded areas behind the EDA signal. The shaded area related to each event of a condition may correspond to the EDR onset latency window or  to the full duration of the event itself. To switch between these two display modes, use the menu **Data > Conditions > Shade > ...**. Right-clicking with the mouse on top of the conditions' shaded area will open a context menu that allows switch between conditions.

* Using the command line:

    *Not possible*

* Using the GUI:

   The EDA GUI function is [eda_gui.m][]. In Matlab command line, type

   `>> eda_gui(eda, fs);`

   If `eda` and `fs` variables are already in the Matlab workspace. Otherwise, type simply

   `>> eda_gui;`

    The variables `eda` and `fs` can be imported from a file using the menu **File > Import from File > Data**

    After removing any spurious response, the user needs to save the changed data to a file, **File > Export to File > Data**, or to export the updated variables (`eda`, `filt`, `edr`, `conds`) to the Matlab workspace, **File > Export to MATLAB workspace> ...**

    For more information on how to use [eda_gui.m][], type

   `>> help eda_gui` 
   
### <a name="descriptive_statistics" />Descriptive Statistics</a>

After EDR detection and removal of spurious responses, tables of results can be generated in text format. Two types of tables are possible: one that includes only a list of the detected EDRs and its parameters (valley time, tpeak time, amplitude, rise time, slope and EDR type); and another that the requires the conditions file and generates results grouped by events. In the second case, information regarding 'condition name', 'EDRs onset', 'duration of the event', 'latency window for the event', 'index of the detected EDRs', 'number of detected EDR', 'minimum EDR aplitude', 'maximum EDR amplitude', 'mean EDR amplitude' and 'EDL' are listed for each event defined in the conditions file.

* Using the command line:

   The function for generating tables of results in text format is [eda_save_text.m][]. To generate a table listing only the EDRs detected and their parameters

   `>> eda_save_text('results_edr.txt', eda, fs, edr);` 

   To generate a table of results related to events defined in the conditions file, first load the conditions with the [eda_conditions.m][] function

   `>> conds = eda_conditions(eda, fs, 'conditions_file.mat', edr);`

   and next call the function [eda_save_text.m][] passing the `conds` as input argument

   `>> eda_save_text('results_edr.txt', eda, fs, edr, conds);` 

    For more information on how to use [eda_save_text.m][], type

   `>> help eda_save_text` 
   
* Using the GUI:

   From the menu in the top of the GUI window, select **File> Export to File... > Results...**.

## <a name="download_installation" />Download and Installation</a>

The last version of EDA Toolbox can be downloaded from [[https://github.com/mateusjoffily/EDA]]. 

To install EDA Toolbox, extract the content of the downloaded *.zip file to a folder and add this folder to your Matlab search path. In Matlab, use the **File > Set Path** dialog box or the command line 

`>> addpath('EDAfullpath')`.

## <a name="compatibility_requirements" />Compatibility and Requirements</a>

EDA Toolbox has been developed on Matlab 7.5 (R2007b) under Windows XP operating system. It requires Matlab Signal Processing toolbox to be installed.

## <a name="development_history" />Development History</a>
EDA Toolbox has been developed by Mateus Joffily during various stages with financial support from Federal University of Rio de Janeiro (UFRJ, Brazil), National Council of Scientific and Technological Development (CNPq, Brazil), Cognitive Neuroscience Centre (CNC, France), National Center for Scientific Research (CNRS, France) and Center for Mind/Brain Sciences (CIMeC, Italy).

For further information, comments, suggestions or bug report contact <mateusjoffily@gmail.com>.

## <a name="references" />References</a>
1. <a name="ref_bucsein1992" /></a>Boucsein, W. (1992). Electrodermal Activity. New York: Plenum Press, p.136.

[Matlab]:                                      http://en.wikipedia.org/wiki/MATLAB
[GNU GPL]:                                 http://en.wikipedia.org/wiki/GPL
[Electrodermal Activity]:                http://en.wikipedia.org/wiki/Skin_conductance
[Biopac]:                                      http://www.biopac.com/index.asp
[BrainProducts]:                            http://www.brainproducts.com/index.php
[eda_downsample.m]:                    https://github.com/mateusjoffily/EDA/blob/master/eda_downsample.m
[eda_conditions.m]:                        https://github.com/mateusjoffily/EDA/blob/master/eda_conditions.m
[eda_edl.m]:                                 https://github.com/mateusjoffily/EDA/blob/master/eda_edl.m
[eda_edr.m]:                                 https://github.com/mateusjoffily/EDA/blob/master/eda_edr.m
[eda_gui.m]:                                  https://github.com/mateusjoffily/EDA/blob/master/eda_gui.m
[eda_filt.m]:                                  https://github.com/mateusjoffily/EDA/blob/master/eda_filt.m
[eda_save_text.m]:                        https://github.com/mateusjoffily/EDA/blob/master/eda_save_text.m
[eda_script.m]:                              https://github.com/mateusjoffily/EDA/blob/master/eda_script.m
[acq2mat.m]:                                 https://github.com/mateusjoffily/EDA/blob/master/acq2mat.m
[vhdmr2mat.m]:                              https://github.com/mateusjoffily/EDA/blob/master/vhdmr2mat.m
[Getting Started]:                            https://github.com/mateusjoffily/EDA/wiki/Home#getting_started
[Data File Conversion]:                    https://github.com/mateusjoffily/EDA/wiki/Home#data_file_conversion
[Low-pass Filtering]:                                                                   https://github.com/mateusjoffily/EDA/wiki/Home#low_pass_filtering
[Downsampling]:                                                                        https://github.com/mateusjoffily/EDA/wiki/Home#downsampling
[Automatic Detection of Electrodermal Responses (EDR)]:             https://github.com/mateusjoffily/EDA/wiki/Home#automatic_edr_detection
[Visual Inspection and Manual Removal of Spurious Responses]:     https://github.com/mateusjoffily/EDA/wiki/Home#visual_inspection
[Descriptive Statistics]:                                                    https://github.com/mateusjoffily/EDA/wiki/Home#descriptive_statistics
[Download and Installation]:             https://github.com/mateusjoffily/EDA/wiki/Home#download_installation
[Compatibility and Requirements]:    https://github.com/mateusjoffily/EDA/wiki/Home#compatibility_requirements
[Development History]:                    https://github.com/mateusjoffily/EDA/wiki/Home#development_history
[References]:                                  https://github.com/mateusjoffily/EDA/wiki/Home#references
[wiki]:                                             http://en.wikipedia.org/wiki/Wiki
[Shannon-Nyquist sampling theorem criterion]: http://en.wikipedia.org/wiki/Nyquist%E2%80%93Shannon_sampling_theorem

[1]:                                                https://github.com/mateusjoffily/EDA/wiki/Home#ref_bucsein1992
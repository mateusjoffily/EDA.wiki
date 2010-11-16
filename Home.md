#EDA Toolbox
______________________________________________________________________________________________________________________________

EDA is a [[Matlab|http://en.wikipedia.org/wiki/MATLAB]] toolbox distributed under the free [[GNU GPL|http://en.wikipedia.org/wiki/GPL]] license for [[Electrodermal Activity|http://en.wikipedia.org/wiki/Skin_conductance]] (EDA) preprocessing and analysis. The EDA Toolbox allows users to import data from standard acquisition system manufacturers ([[Biopac|http://www.biopac.com/index.asp]] and [[BrainProducts|http://www.brainproducts.com/index.php]]), preprocess, analyze and generated outputs of descriptive statistics using Matlab batch scripts (e.g. [[eda_script.m|https://github.com/mateusjoffily/EDA/blob/master/eda_script.m]]) or its own graphical user interface ([[eda_gui|https://github.com/mateusjoffily/EDA/blob/master/eda_gui.m]]).

Currently, the EDA Toolbox automatically detects Electrodermal Responses (EDRs) in the EDA signal and classify them according to Bucsein (1992, p.136) terminology. The program extracts several parameters from the detected EDRs: amplitude, rise time and slope. If a Matlab file (\*.mat) with the definition of the experimental conditions (i.e. names, onsets and durations) is also provided, the program measures the EDR's latency and magnitude and the Electrodermal Level (EDL) of each event grouped by conditions.

The following sections consist of the most up-to-date documentation about EDA Toolbox:

* Getting Started *(under construction)*
    * Data File Conversion
    * Low-pass Filtering
    * Downsampling (*optional*)
    * Automatic detection of Electrodermal Responses (EDR)
    * Automatic measurement of Electrodermal Level (EDL) (*optional*)
    * Visual inspection and manual removal of spurious responses 
    * Descriptive statistics output
* Download and Installation
* Compatibility and Requirements
* Development History
* References

## Getting started

EDA Toolbox functions can be called from Matlab command line or directly from the EDA Toolbox Graphical User Interface (GUI). A batch script example with all the steps involved in a standard EDA data analysis is available in [[eda_script.m|https://github.com/mateusjoffily/EDA/blob/master/eda_script.m]]. If you chose to use the GUI, run `eda_gui` from the Matlab command line. This will open the EDA Toolbox GUI and all the functions are directly available from the interface. In certain cases, the command line option will allow for a more flexible definition of the functions arguments. The preprocessing and analysis of EDA signal involve some standard procedures that are described below.

### Data File Conversion
First, input data file should be converted from the native acquisition system file format to Matlab. The final Matlab file (\*.mat) must contain, at least, two variables named:

**data** - m-by-n matrix of EDA data (m channels by n samples)<br>
**fs**     - EDA sampling rate (Hz)

These variables will be the input for most EDA Toolbox functions. Although, **data** matrix may contain more than one row (i.e. acquisition channels), the program will process only one row per time. 

How to:

* using the command line:
    * EDA Toolbox offers two scripts for this purpose. One to convert files from Biopac Acknowledge format (\*.acq) ([[acq2mat.m|https://github.com/mateusjoffily/EDA/blob/master/acq2mat.m]]) and another to convert from Brain Products Vision Recorder format (\*.vhdmr) ([[vhdmr2mat.m|https://github.com/mateusjoffily/EDA/blob/master/vhdmr2mat.m]]). In Matlab, type `help acq2mat` or `help vhdmr2mat` for more information on how to use these functions.

* using the GUI:
    * From the menu in the top of the GUI window, select File > Import from File > Data.

## Download and Installation

The last version of EDA Toolbox can be downloaded from [[https://github.com/mateusjoffily/EDA]]. 

To install EDA Toolbox, extract the content of the downloaded *.zip file to a folder and add this folder to your Matlab search path. In Matlab, use the Set Path dialog box in the FIle menu or the command line `addpath('EDAfullpath')`.

## Compatibility and Requirements

EDA Toolbox has been developed on Matlab 7.5 (R2007b) under Windows XP operating system. It requires Matlab Signal Processing toolbox to be installed.

## Development History
EDA Toolbox has been developed by Mateus Joffily during various stages with financial support from Federal University of Rio de Janeiro (UFRJ, Brazil), National Council of Scientific and Technological Development (CNPq, Brazil), Cognitive Neuroscience Centre (CNC, France), National Center for Scientific Research (CNRS, France) and Center for Mind/Brain Sciences (CIMeC, Italy).

For further information, comments, suggestions, bug report or developing collaboration contact mateusjoffily@gmail.com.

## References
1. Boucsein, W. (1992). Electrodermal Activity. New York: Plenum Press. 460 pages, ISBN-10: 0306442140, ISBN-13: 978-0306442148.
#EDA Toolbox
______________________________________________________________________________________________________________________________

EDA is a [[Matlab|http://en.wikipedia.org/wiki/MATLAB]] toolbox distributed under the free [[GNU GPL|http://en.wikipedia.org/wiki/GPL]] license for [[Electrodermal Activity|http://en.wikipedia.org/wiki/Skin_conductance]] (EDA) preprocessing and analysis. The EDA Toolbox allows users to import data from standard acquisition system manufacturers ([[Biopac|http://www.biopac.com/index.asp]] and [[BrainProducts|http://www.brainproducts.com/index.php]]), preprocess, analyze and generated outputs of descriptive statistics using Matlab batch scripts (e.g. [[eda_script.m|https://github.com/mateusjoffily/EDA/blob/master/eda_script.m]]) or through its own graphical user interface ([[eda_gui.m|https://github.com/mateusjoffily/EDA/blob/master/eda_gui.m]]).

The following sections consists of the most up-to-date documentation about EDA Toolbox.

* Getting Started *(under construction)*
* Download and Installation
* Compatibility and requirements
* Development history

## Getting started

To start using the toolbox, run the script [[eda_script|https://github.com/mateusjoffily/EDA/blob/master/eda_script.m]] from [[Matlab|http://en.wikipedia.org/wiki/MATLAB]]. For a description of file formats and input parameters, read the inline comments in [[eda_script.m|https://github.com/mateusjoffily/EDA/blob/master/eda_script.m]] or use the functions help.

## Download and Installation

The last version of EDA Toolbox can be downloaded from [[https://github.com/mateusjoffily/EDA]]. 

To install EDA Toolbox, extract the content of the downloaded *.zip file to a folder and add this folder to your Matlab search path. In Matlab, use the Set Path dialog box in the FIle menu or the command line `addpath('EDAfullpath')`.

## Compatibility and Requirements

EDA Toolbox has been developed on Matlab 7.5 (R2007b) under Windows XP operating system. It requires Matlab Signal Processing toolbox to be installed.

## Development history
EDA Toolbox has been developed by Mateus Joffily during various stages with financial support from Federal University of Rio de Janeiro (UFRJ, Brazil), National Council of Scientific and Technological Development (CNPq, Brazil), Cognitive Neuroscience Centre (CNC, France), National Center for Scientific Research (CNRS, France) and Center for Mind/Brain Sciences (CIMeC, Italy).

For further information, comments, suggestions, bug report and developing collaboration contact [[mateusjoffily@gmail.com|mailto:mateusjoffily@gmail.com]].